# Harbiu for elish

This tree contains the source for the Xiaomi Pad 5 Pro 11-inch Wi-Fi
(elish) kernel build `4.19.325-cip136-st20-harbiu-1126 #10`. The build
was tested with the NODE54 HyperOS `OS4.0.4.7.XLZCNXM` port. The two
Harbiu changes expose the physical RAM tier through `/proc/mv` and
support both SoundTrigger LSM parameter layouts in the native and
32-bit compatibility paths.

The original source checkout was shallow. The initial commit preserves
the source tree at local compatibility commit
`c142c5cd906ac4668692629d4a35a35e4c4e5431`. Its upstream sources are
[LineageOS 24.0](https://github.com/LineageOS/android_kernel_xiaomi_sm8250/commit/6b34d24765327d746074c8e53b5ad0d24a51acc7)
and [Android 17 Aptusitu](https://github.com/Kamilek655/android_kernel_xiaomi_sm8250_kamilek655/commit/e1eaf6379deee670d45d041d0ebe4e53995c69f9).

## Build

Use ZyC Clang/LLD 16.0.6 (LLVM commit `7cbf1a2591520c2491aa35339f227775f4d3adf6`)
and put its tools and the AArch64 and ARM cross toolchains on `PATH`.
The checked-in configuration is the saved build-directory configuration
for #10. In the MIUI elish build, the kernel embeds the stock elish
configuration for IKCONFIG via kernel/Makefile. Use the checked-in
harbiu_1126_defconfig when building this branch.
From the source root, run with Bash.

```bash
out="$PWD/out-harbiu"
mkdir -p "$out"
cp arch/arm64/configs/harbiu_1126_defconfig "$out/.config"
export LOCALVERSION=
args=(
  ARCH=arm64 SUBARCH=arm64 "O=$out" CC=clang HOSTCC=clang
  CLANG_TRIPLE=aarch64-linux-gnu- CROSS_COMPILE=aarch64-linux-gnu-
  CROSS_COMPILE_ARM32=arm-linux-gnueabi- CROSS_COMPILE_COMPAT=arm-linux-gnueabi-
  LD=ld.lld AR=llvm-ar NM=llvm-nm OBJCOPY=llvm-objcopy OBJDUMP=llvm-objdump
  STRIP=llvm-strip
)
make "${args[@]}" olddefconfig
make "${args[@]}" -j"$(nproc)" Image modules
```

The tested kernel came from `arch/arm64/boot/Image` in the build output.
The boot image also needs the matching ROM's ramdisk and boot chain.
