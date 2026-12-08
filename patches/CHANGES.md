# 相对上游的改动清单

上游基线：`AK-Papon/android_kernel_samsung_sm8450`，分支 `5.10.209`。

## 1. 集成 SukiSU Nova（新增目录）

- `drivers/kernelsu/` ← 来自 `SukiSU-Nova/SukiSU-Nova` 的 `kernel/`；其中 `include/uapi` 在原仓库是指向 `../../uapi` 的符号链接，复制后会变成断链，这里已替换为实体目录。
- `drivers/Makefile` 追加：

```diff
+obj-$(CONFIG_KSU) += kernelsu/
```

- `drivers/Kconfig` 在 `endmenu` 前插入：

```diff
+source "drivers/kernelsu/Kconfig"
```

- `.config` 启用：

```
CONFIG_KSU=y
CONFIG_KSU_MANUAL_SU=y
```

## 2. `drivers/kernelsu/runtime/ksud_integration.c` —— 修 page fault 硬复位

`ksu_ksud_init()` 里的两个直接 syscall 表改写会在 `ro_after_init` 保护生效后执行，
写只读页导致 fault，被看门狗硬复位（现象：卡第一屏后自动重启，日志末尾是
`KernelSU: patch syscall 63, ...`，ABL 侧为 `PM: Reset by PSHOLD`）。

```diff
 void __init ksu_ksud_init()
 {
     int ret;
 
-    ksu_syscall_table_hook(__NR_read, ksu_sys_read, &orig_sys_read);
-    ksu_syscall_table_hook(__NR_fstat, ksu_sys_fstat, &orig_sys_fstat);
+    /* 本机 Samsung 内核在 ro_after_init 之后写 sys_call_table 会 page fault，
+     * 关闭 rc 注入用的表改写；LSM/setuid hook 仍正常提供 root。 */
+    pr_info("ksud: skip syscall table hooking (patched build)\n");
 
     ret = register_kprobe(&input_event_kp);
```

副作用：SukiSU 的 module `.rc` 注入失效（模块列表/Magic Mount 本身仍可用）。

## 3. `crypto/fips140.h` + `scripts/crypto/IntegrityRoutine.py` —— KDP/FIPS 表容量

```diff
-#define FIPS_CRYPTO_ADDRS_SIZE (4096)
+#define FIPS_CRYPTO_ADDRS_SIZE (16384)
```

```diff
-        if len(addrs_for_hmac) < 4096:
+        if len(addrs_for_hmac) < 16384:
```

不改成对会报 `ERROR: size of address HMAC gaps exceeds allocated memory in kernel cryptomodule: 7496`
并中止链接。

## 4. `scripts/Kbuild.include` —— filechk 的 rm trap

```diff
-	trap "rm -f $(dot-target).tmp" EXIT;
+	trap ":" EXIT;
```

仅在有“批量删除拦截”的沙箱环境中需要；否则 `make` 在生成
`include/config/kernel.release` 时必然报 `错误 1`。

## 5. `.config`

见 `config/s22u_defconfig`，与参考内核（`5.10.236-TP_KERNEL`，实测可启动）的差异见
`config/diff_vs_reference.txt`。要点：

```
# CONFIG_TRIM_UNUSED_KSYMS is not set     ← 否则 qcom_glink 等 7 个模块加载失败，TEE 死
CONFIG_SHADOW_CALL_STACK=y               ← vendor 模块带 SCS，缺了必崩
CONFIG_CFI_CLANG=y                       ← 同上
CONFIG_LTO_CLANG_FULL=y
CONFIG_LOCALVERSION="-android12-9-gki-29544585-abS9080ZHS9EYC1"
# CONFIG_LOCALVERSION_AUTO is not set     ← 否则 vermagic 会拼上 -g<sha>-dirty
CONFIG_KSU=y
```
