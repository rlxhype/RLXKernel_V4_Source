# RLXKernel_V4

Custom kernel source for the **Samsung Galaxy A10 (SM-A105F / a10)**,
Exynos 7885. Linux **4.4.302** tree rebuilt as a standalone source.

The UTS release is presented as `5.10.239-RLXKernel_V4`
(applied in `init/main.c`); the real version stays 4.4.302.

## What's inside

- Base: Samsung Exynos7885 tree (R15-Next line), with the RLX change set
  applied on top as one source:
  - **KernelSU-Next** `v3.4.0-legacy` built in (`drivers/kernelsu` ->
    `KernelSU-Next/kernel`), manual hooks kept from the base tree.
  - **BPF backports**: `kernel/bpf` (verifier, maps, helpers, BTF, cgroup BPF),
    XDP (`net/core/xdp.c`, `include/net/xdp.h`), BPF sk storage,
    socket/sockops/tc BPF support in `net/core/filter.c`,
    `net/sched/cls_bpf.c` / `act_bpf.c`.
  - **SDFAT** with `time_offset=%d` mount option support
    (required by Android 12+ vold on this device).
  - **CPU tuning** (DTS `eureka_max-freq` / `eureka_min-freq`):
    big cluster max **2496000 kHz**, min 520000 kHz;
    little cluster max 2002000 kHz, min 546000 kHz.
  - RLX spoof + `arch/arm64/configs/rlx_a10_defconfig`.

## Build

```bash
export ARCH=arm64
make O=out ARCH=arm64 ANDROID_MAJOR_VERSION=r rlx_a10_defconfig
make -j"$(nproc)" O=out ARCH=arm64 ANDROID_MAJOR_VERSION=r \
  CC=clang LD=ld.lld AR=llvm-ar NM=llvm-nm \
  OBJDUMP=llvm-objdump STRIP=llvm-strip \
  CLANG_TRIPLE=aarch64-linux-gnu- \
  CROSS_COMPILE=aarch64-linux-gnu- \
  CROSS_COMPILE_ARM32=arm-linux-gnueabi-
```

Kernel image: `out/arch/arm64/boot/Image`
(flash-ready builds are packaged as AnyKernel3: Image + dtb.img + dtbo.img).

## Notes

- BPF test-run (`BPF_PROG_TEST_RUN`) and the IPv6 BPF bind helper return
  `-EOPNOTSUPP` on this base; normal socket/XDP/cgroup BPF paths work.
- Licensed under GPL-2.0.
