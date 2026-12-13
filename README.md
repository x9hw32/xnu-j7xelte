# XNU (`xnu-12377.121.6`) on Samsung Galaxy J7 2016 (`SM-J710F` / `j7xelte`)

Port of [HakiOS](https://github.com/oosexgang/hakios-xnu-kernel) (`xnu-12377.121.6`) booting on a real **Samsung Galaxy J7 2016 (`SM-J710F`, Exynos 7870, 8x Cortex-A53 ARMv8.0)** via EDK2 UEFI (`Mu-j7xelte.img`) to userspace `/sbin/launchd` (`pid 1`) and interactive console shell (`#`).

## What works
- EDK2 UEFI (`Mu-j7xelte.img`) -> HakiOS `BOOTAA64.EFI` (`loader.efi`) loading `\EFI\hakios\payload` from ESP (`PAYLOAD_BASE=0x90000000`)
- ARMv8.0 Cortex-A53 compatibility (`XNU_CPU_FLAGS=""`, no LSE atomics / no PAN / no Edge AMP scheduler)
- 4 KB pages (`ARM_PGSHIFT = 12`, `MMFR0=1122` `TGran16=0`)
- GICv2 distributor + CPU interface fallback in `osfmk/arm64/gic_v3_irq.c` (`GICD=0x104E1000`, `GICC=0x104E2000`)
- `MiniIOMobileFramebuffer` on `decon_fb` (`720x1280` at `0x67000000`) with `serial=0` framebuffer console
- APFS ramdisk (`root.img`) mounted as `md0` -> `/sbin/launchd` shell (`#`)

## Contents
- `dts/samsung-j7xelte/` — HakiOS device tree (`board.dts`, `soc.dtsi`)
- `patches/hakios-boot-j7xelte.patch` — UEFI loader patches (ESP file loading, chunked FatDxe read, GICv2/ARMv8.0 register guards, `CNTFRQ` fallback)
- `patches/xnu-12377-j7xelte.patch` — XNU kernel patches (GICv2 support in `gic_v3_irq.c`, ARMv8.0 guards in `BCM2837.h`, `vcattach` fix)
- `prebuilt/BOOTAA64.EFI` — Ready-to-boot HakiOS UEFI loader
- **Releases (`v0.1`)**: `Mu-j7xelte.img`, `payload`, `mach.development.bcm2837`, `root.img`

## Quick Run (Prebuilt)
1. Create a 200 MB FAT32 `ESP` partition on the device (or SD card) and copy:
   - `BOOTAA64.EFI` -> `/EFI/BOOT/BOOTAA64.EFI`
   - `payload` -> `/EFI/hakios/payload`
2. Flash `Mu-j7xelte.img` to the `BOOT` partition (`mmcblk0p10`).
3. Reboot — XNU boots to the `/sbin/launchd` shell (`#`) on the display.

## Notes
- Exynos 7870 Cortex-A53 has no hardware 16 KB MMU pages (`TGran16=0`), so proprietary iOS `SpringBoard` / `dyld_shared_cache` is not supported; this runs open-source XNU 12377 with 4 KB pages.
- Tested with `cpus=1` (`psci_smp` multi-core and touch/button drivers are left as next steps).
