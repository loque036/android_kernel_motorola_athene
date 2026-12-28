# Linux 3.10 kernel for the Moto G4 (athene), LineageOS 24

This branch (`lineage-24.0`) is the kernel of the unofficial LineageOS 24 (Android 17) builds and
the TWRP recovery for the **Motorola Moto G4 (athene)**, made with
[athene-port-kit](https://github.com/loque036/athene-port-kit).

It is a fork of [Moto-G4-Plus-CAF/android_kernel_motorola_athene](https://github.com/Moto-G4-Plus-CAF/android_kernel_motorola_athene)
(`main`, Linux 3.10.108) with about 1,700 commits on top:

- **Backports** that Android 17 needs from the kernel: eBPF and the `bpf()` syscall, cgroup v2
  pieces, kernfs, cpusets, memcg, binder with security contexts, FunctionFS AIO (adb), mostly from
  acroreiser's `lineage-21.0` kernel and from upstream Linux. Each keeps its original author.
- **`local:` commits**: our own fixes, for example `renameat2`, the kernfs write fix, FUSE
  direct-I/O from ion mappings, eMMC command queueing off, the Opalum speaker driver's config
  requests, and the flash LED torch-current change. The port kit's `kernel/local-patches/` has the
  same commits as patch files.
- **The release configs** in `athene/`.

## Builds

| Build | Commit | Config |
|---|---|---|
| LineageOS 24.0 release (2026-12-26) | tag `los-24.0-release` (`67280c20d1c`) | `athene/los24-release.config` |
| TWRP build 6 | tag `twrp-build6` (`23c4b3f0826`) | `athene/twrp-build5.config` (same config as build 5) |
| TWRP build 5 | tag `twrp-build5` (`690c0a2f8f0`) | `athene/twrp-build5.config` (on this branch) |

Until 2026-12-28 `los-24.0-release` pointed to `1ce22041e9c`, the kernel of an earlier build. That
kernel can freeze while connected to a PC (USB FunctionFS use after free, fixed in `67280c20d1c`).
If you fetched the tag before, run `git fetch --tags --force`.

The configs are the exact `.config` files of the shipped kernels; they came from
`arch/arm64/configs/athene_defconfig` plus the fragment `arch/arm64/configs/athene_local.config`.
The shipped kernels also contain them (`CONFIG_IKCONFIG`; `scripts/extract-ikconfig` reads it from `Image.gz`).

## Building

GCC 4.9 (AOSP `prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9`); LineageOS 24 builds
kernels with clang only, so the ROM uses this kernel as a prebuilt.

```
export ARCH=arm64 CROSS_COMPILE=<aarch64-linux-android-4.9>/bin/aarch64-linux-android-
mkdir -p ../kout && cp athene/los24-release.config ../kout/.config
make O=../kout oldconfig && make O=../kout -j8
```

The result is `../kout/arch/arm64/boot/Image.gz`. The QCDT `dt.img` is made from the board's
`.dtb` files with `dtbToolCM --force-v3 --motorola 1`.

The commits were made by an AI (Claude, by Anthropic, working through Claude Code), tested on the
phone by [@loque036](https://github.com/loque036). License: GPL-2.0, see `COPYING`.
