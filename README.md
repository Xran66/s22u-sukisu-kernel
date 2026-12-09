# S22U (SM-S9080) 内核 + SukiSU Nova

在三星 Galaxy S22 Ultra（`SM-S9080` / `b0qzhx` / SM8450 `taro`）上，编译 **与固件完全同版本** 的内核，并内置 **SukiSU Nova**（原 SukiSU Ultra）。

* 固件：`S9080ZHS9EYC1`（Android 14 / One UI 6）
* 内核：`5.10.209-android12-9-gki-29544585-abS9080ZHS9EYC1`
* KMI：`android12-5.10`
* 源码基线：`AK-Papon/android_kernel_samsung_sm8450` 的 `5.10.209` 分支（ACK + 三星定制）
* 工具链：AOSP `clang-r416183b`（clang 12.0.5，与原厂内核编译字符串一致）

## 结果

```
uname -r    5.10.209-android12-9-gki-29544585-abS9080ZHS9EYC1
su -c id    uid=0(root) gid=0(root) context=u:r:ksu:s0
```

SukiSU Nova 管理器显示“工作中”，模块 Magic Mount 可用。

## 关键结论（这些坑不踩一遍基本不可能成功）

### 1. 必须在正确的工具链前提下生成配置

第一次 `make gki_defconfig` **必须**带 `CROSS_COMPILE=aarch64-linux-gnu-`：

```bash
make ARCH=arm64 LLVM=1 LLVM_IAS=1 CROSS_COMPILE=aarch64-linux-gnu- O=out gki_defconfig
```

否则 clang 按 x86 目标编译，所有 `cc-option` 能力探测失败 →
`HAS_LTO_CLANG` / `CFI_CLANG` / `SHADOW_CALL_STACK` 全部被关，内核变成“调试版”
（`KASAN_GENERIC` 真插桩），而且结果会被缓存进 `.config`。

其中 **`SHADOW_CALL_STACK` 是致命的**：`vendor_dlkm` 里所有模块（`msm_drm`、`sec_battery`…）
都是带 SCS 编译的，函数入口执行 `str x30, [x18], #8`。内核不开 SCS 时 x18 是野指针，
第一个被调用的 vendor 模块（显示驱动）一执行就崩 → 卡第一屏、无任何内核日志。

### 2. 缺 UFS / DRM 驱动不是问题（重要误导）

启动内核是纯 GKI，`CONFIG_SCSI_UFS_QCOM` / `CONFIG_DRM_MSM` / `CONFIG_MMC_SDHCI_MSM`
**都应该是 not set**，这些驱动由 `vendor_dlkm` 以模块形式加载
（运行中 `lsmod` 能看到 `msm_drm`、`phy_qcom_ufs_qmp_v4_lahaina`）。
可对照参考内核的 `/proc/config.gz` 验证，不要往 boot 内核里塞这些驱动。

### 3. `CONFIG_TRIM_UNUSED_KSYMS` 会打死 TEE

默认配置开着符号裁剪，白名单 `gki/abi_symbollist.raw` 里没有
`rpmsg_register_device_override`，于是：

```
qcom_glink: Unknown symbol rpmsg_register_device_override (err -2)
modprobe: Failed to insmod '/vendor/lib/modules/qcom_glink.ko'
```

连带 `qcom_smd.ko`、`cnss_*.ko` 等 7 个模块加载失败 → GLINK/TEE 传输层废掉 →
`ssgtzd` 的 `smcinvoke` 无限超时、`sec_nvm` 五个线程死循环重试 →
**卡第二屏**（system_server 已起，但安全服务等不到响应）。

本仓库的 `.config` 里 `# CONFIG_TRIM_UNUSED_KSYMS is not set`。

### 4. SukiSU 在 `ro_after_init` 之后改写 syscall 表 → page fault → 看门狗硬复位

`drivers/kernelsu/runtime/ksud_integration.c` 的 `ksu_ksud_init()` 为了注入 module rc，
直接改写 `sys_call_table[__NR_read]` / `[__NR_fstat]`：

```c
ksu_syscall_table_hook(__NR_read,  ksu_sys_read,  &orig_sys_read);
ksu_syscall_table_hook(__NR_fstat, ksu_sys_fstat, &orig_sys_fstat);
```

这段代码在 `2.38s` 才执行，此时内核只读页保护已生效（`0.54s` 装 dispatcher
到空闲槽 42 时还没保护，所以能成功）→ 写只读页 → fault → `PM: Reset by PSHOLD` 硬复位。

**本仓库的修复**：注释掉这两个调用（rc 注入功能失效，`su`/root 走 LSM + setuid hook，
不受影响）。见 `runtime/ksud_integration.c`。

### 5. KDP/FIPS 完整性工具有硬上限

`scripts/crypto/IntegrityRoutine.py` 写死 `len(addrs_for_hmac) < 4096`，
内核符号一多就报：

```
ERROR: size of address HMAC gaps exceeds allocated memory in kernel cryptomodule: 7496
```

**修复**：`crypto/fips140.h` 的 `FIPS_CRYPTO_ADDRS_SIZE` 与脚本里的 4096 一起改大（本仓库用 16384）。

### 6. `filechk` 的 `rm` trap（有删除拦截的环境专用）

```make
trap "rm -f $(dot-target).tmp" EXIT;
```

在有删除拦截的环境里会让 `make` 每次退出都失败（`include/config/kernel.release` 错误 1）。
本仓库把它改成 `trap ":" EXIT;`（`scripts/Kbuild.include`），普通环境无需改动。

### 7. 读日志的正确姿势（否则会误判“内核 0.72 秒就死了”）

TWRP 下 `/proc/last_kmsg` 的内核日志有**两种格式**，`samsung,kernel_log_buf`
驱动接管后格式会切换：

```
<6>[    0.512677][    T1] 标准 printk 格式      ← 只到 ~0.72s
[    2.381200] [7:  init:  1] 驱动接管后的格式   ← 真正的后期日志在这里
```

只 grep 第一种格式会得出完全错误的结论。

## 编译

```bash
export PATH=<clang-r416183b>/bin:/usr/bin:/bin:/usr/sbin:/sbin:$PATH
cp config/s22u_defconfig out/.config     # 或直接 make defconfig 后按 config/diff_vs_reference.txt 对齐

make ARCH=arm64 LLVM=1 LLVM_IAS=1 CROSS_COMPILE=aarch64-linux-gnu- \
     O=out -j$(nproc) Image
```

LTO 全量链接是单线程的，14G 内存会吃满，建议加 swap。
产物：`out/arch/arm64/boot/Image`

## 打包 / 刷入

```bash
# 原厂 ramdisk（从 Magisk 修补过的 boot 里还原：magiskboot cpio ramdisk.cpio restore）
magiskboot unpack boot_stock.img
cp out/arch/arm64/boot/Image kernel
magiskboot repack boot_stock.img boot_new.img

# TWRP 里
dd if=/tmp/boot_new.img of=/dev/block/by-name/boot bs=4194304 conv=fsync
sync
```

> 三星 S22U **没有 `init_boot` 分区**，ramdisk 就在 `boot.img` 里，patch 目标就是 boot。
> 若用 AnyKernel3 包刷入会保留 Magisk 的 `magiskinit`，导致 `su` 的 context 是
> `u:r:magisk:s0`、KSU 抢不到权限；必须用原厂 ramdisk 手工 repack。

## 目录

```
drivers/kernelsu/                SukiSU Nova 内核侧（含本地修复）
config/s22u_defconfig            最终 .config
config/diff_vs_reference.txt     与参考内核配置的全部差异
patches/                         改动清单
```

## 云构建（GitHub Actions + ccache）

`.github/workflows/build.yml` 会在以下情况自动构建：推送改动到 `drivers/kernelsu/**`、`config/**`、`arch/**`、`scripts/**`、`boot/**` 或工作流本身；也可在 Actions 页面手动 `Run workflow`。

缓存策略（参考 `Xran66/Build_Lenovo_sm8750`）：

| 缓存 | key | 内容 |
|---|---|---|
| 工具链 | `toolchain-clang-r416183b-v1` | `.toolchain/`（clang 12.0.5，约 1.4G） |
| 编译产物 | `ccache-s22u-<run_id>`（restore-keys `ccache-s22u-`） | `~/.ccache_s22u`，上限 5G，开启压缩与 sloppiness |

所以**第一次**构建约 25~35 分钟（含下载工具链），之后命中缓存可压到 10 分钟以内。

产物（两个 artifact）：

| artifact | 内容 | 用途 |
|---|---|---|
| `boot-s22u-sukisu` | `boot-s22u-sukisu.img`（96M）、`.img.md5`、`boot-s22u-sukisu.tar.md5` | **直接刷机** |
| `Image-s22u-sukisu` | 裸内核 `Image`（约 41M） | 自行打包 / 调试 |

`boot.img` 由 CI 自动合成（与原机已验证镜像逐字节一致）：

```bash
xz -dc boot/boot_stock.img.xz > boot_stock.img   # 原厂 S9080ZHS9EYC1 boot 分区
magiskboot unpack boot_stock.img                 # 取 header + 原厂 ramdisk
cp out/arch/arm64/boot/Image kernel              # 换成新内核
magiskboot repack boot_stock.img boot-s22u-sukisu.img
```

刷写方式：

* **Odin**：`AP` 槽选 `boot-s22u-sukisu.tar.md5`（已追加 md5 校验）
* **TWRP / root shell**：

```bash
dd if=boot-s22u-sukisu.img of=/dev/block/by-name/boot bs=4194304 conv=fsync
```

repack 时会打印 `unexpected ASN.1 DER tag ... VBMETA`，属正常现象——原厂 AVB 签名残留在镜像尾部，
本机 `vbmeta` 已 disable，不影响启动。

### 可选功能（手动 Run workflow 时勾选）

| 输入 | CONFIG | 集成方式 |
|---|---|---|
| `kpm` | `CONFIG_KPM=y` | SukiSU KPM 内核补丁模块，驱动 Makefile 原生支持（5.10+ 才编译） |
| `susfs` | `CONFIG_KSU_SUSFS=y` | 自动拉取 susfs4ksu `gki-android12-5.10` 补丁并集成：`patch --fuzz=5` 应用 28 个 diff（三星定制树与原版 GKI 有行偏移，git apply 会失败），拷贝 `fs/susfs.c`、`include/linux/susfs{,_def}.h` |
| `nomount` | `CONFIG_NOMOUNT=y` | 运行 maxsteeel/nomount 的 `kernel/setup.sh`（fs/nomount + fs/Makefile + fs/Kconfig），配合其 Metamodule 使用，模块挂载改为 VFS 注入 |

要点：

* 未勾选任何功能 → 产物名 `boot-s22u-sukisu-base`；勾选后追加 `-kpm` / `-susfs` / `-nomount` 后缀，避免混淆。
* SUSFS 启用后 SukiSU 的钩子后端自动切换为 **susfs inline hooks**（susfs4ksu 补丁打进 `fs/exec.c`、`fs/namei.c`、`kernel/sys.c` 等源码的静态调用点），不再走自身的 kprobes / syscall table / branch-link 钩子。这是编译期静态代码，不会触发 KDP。
* `build_dev` 分支已随 SukiSU-Ultra 改名 SukiSU-Nova 而消失（现有分支：`main` / `dev` / `builtin` / `builtin-new`）；本仓库内置的 `builtin-new` 驱动原生含 `CONFIG_KSU_SUSFS` 条件编译，因此 SUSFS 只需内核侧补丁 + CONFIG，无需切换驱动分支。
* SUSFS/NoMount 的组合需实机验证（root 状态、模块挂载、Banking app），理论无 KDP 风险。

### 仓库里的 boot/ 目录

| 文件 | 说明 |
|---|---|
| `boot/boot_stock.img.xz` | 原厂 `S9080ZHS9EYC1` boot 分区（96M，xz 后 15M），提供 header 与原厂 ramdisk |
| `boot/magiskboot` | 静态链接 x86_64 magiskboot（取自 Magisk v28.1），CI 内做 unpack/repack |

## 钩子后端的选择（关键）

SukiSU 的 `builtin-new` 分支把钩子做成了显式选项，这台设备必须这么选：

```
CONFIG_KSU=y
CONFIG_KSU_LSM_SECURITY_HOOKS=y          # security_add_hooks，改 .data 钩子链表
# CONFIG_KSU_TAMPER_SYSCALL_TABLE is not set   # 改 sys_call_table → KDP 会拦
# CONFIG_KSU_HACK_ARM64_BRANCH_LINK is not set # 改内核代码段 → KDP 会拦
# CONFIG_KSU_SUSFS is not set                  # 需要 susfs4ksu 内核补丁
```

原因见上文 KDP 那节：三星把内核页表托管给 EL2 的微 hypervisor，运行期任何改页表/改 text 的动作都会触发 `KDP Call failed` 硬复位。

## 为什么换成 KernelSU-Next（而不是 SukiSU）

实测结论：**这台设备上 SukiSU 无法工作，与配置无关，是架构冲突。**

三星 KDP/RKP 跑在 EL2 微 hypervisor 里，用 ARM64 Stage-2 页表把内核 `.text` / `.rodata` /
`sys_call_table` / 页表页 / `.kdp_ro` 设为**硬件级只读**。EL1 即使把 Stage-1 改成可写，
EL2 依然拦截 —— 表现为「没有 oops、直接看门狗复位」。

| 方案 | 是否写只读内存 | 本机结果 |
|---|---|---|
| SukiSU（原始版） | 改 `sys_call_table[read]` | 2.38s 挂 |
| SukiSU `builtin-new` | 改 selinux LSM hook 槽位（`patch_ro_slot`→`vmap` 可写别名） | 3.58s 挂 |
| **KernelSU-Next** | **一处都不写**，只用 `security_add_hooks` + `register_kprobe` | ✅ 可用（TP 内核实证） |

关键实证：TP 内核 `UH=y / RKP=y / KDP=y / DEFEX=y / FIVE=y / PROCA=y` **全开**，
KernelSU-Next 照样 `su` 正常。所以**不需要关 KDP**。

若将来确实要关（为了 SukiSU 的隐藏功能），正确做法是源码级 `# CONFIG_UH is not set`
（级联关掉 RKP/KDP，`.uh_ro`/`.kdp_ro` 段与 `init_cred_kdp` 一并消失），
**不能只关 KDP** —— 半关闭会让 `init_task.cred` 仍指向只读段里的 `init_cred_kdp`，
变成 `TZBSP_ERR_FATAL_NON_SECURE_WDT` 看门狗复位。参考 fei-ke/samsung-lkm-boot-patcher 的 TECH.md。

### KSU 版本号

`drivers/kernelsu/Makefile` 已把 `KSU_VERSION` 固定为 **12490**：上游在没有 `.git` 时会回退
到 11998，而管理器 v1.0.5 要求 >= 12430，会提示「内核过旧」。12490 与已验证可用的 TP 内核一致。
