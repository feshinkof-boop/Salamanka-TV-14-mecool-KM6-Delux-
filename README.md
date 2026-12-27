# Salamanka TV 14

Android TV 14 for the **MECOOL KM6 Deluxe Rev. 1** (4/64 GB, Amlogic S905X4 / SC2-AH212).

The S905X4 is a 64-bit SoC, but the original KM6 Android environment was 32-bit. I started Salamanka to see how far the hardware can be taken with a native ARM64 Android 14 userspace and a newer Linux kernel, without turning it into a box that can no longer play video or use its original remote.

**Maintainer:** [@feshinkof-boop](https://github.com/feshinkof-boop)  
**Development target:** genuine ARM64-only AOSP, not a modified slimBOX image.  
**Release status:** **no installable firmware**.

## Latest state — 27 December 2026

The KM6 has already booted **native ARM64 Android 14 on real hardware**. In the earlier test, the box booted from RAM and loaded system images over the network from a development PC (NBD). Android reached `sys.boot_completed=1` with `zygote64`, `system_server`, SystemUI and Leanback HOME. That run also exposed a launcher rendering crash.

The goal now is to reproduce the graphical boot reliably and capture two measurements during the same boot. **The latest attempt stopped before Android 14 started.** The box returned to stock Android 11 during the recovery rehearsal, but the recovery log omitted the kernel version needed to verify that return. The script has been corrected. A successful rerun is still pending.

The local release checklist now covers checks 151–160. Three remain open: reproducing the physical test launch, verifying the Codec2 component lifecycle and building a reproducible release package. There is no firmware image to install yet.

[December test results and release checklist](docs/STATUS.md) · [Bring-up history](docs/BRINGUP.md) · [eMMC notes](docs/EMMC.md) · [Graphics notes](docs/GRAPHICS.md)

## The work

The port started with an audit of the bootloader, partition layout and device trees. That led to AOSP product builds, Linux 6.18.55 bring-up, Android `init` and framework debugging, Panfrost/DRM integration, and finally physical Android test boots over NBD. The current problems are specific, reproducible failures rather than a missing Android build.

Stage 56 was the November checkpoint. The [dated lab record](docs/BRINGUP.md) and [test notes](docs/TESTING.md) preserve that earlier work.

## What is here

This repository contains technical notes, older sanitized board investigations, community/security references, and a [read-only ROM inventory tool](tools/rom_audit.py) with synthetic tests.

**The active AOSP checkout, modified kernel, device/HAL sources, build images and full on-device logs have not yet been mirrored here.** Those remain on the local development machine. This repository is not currently a reproducible build or a firmware download.

Technical notes:
- [System design](docs/ARCHITECTURE.md) · [Build](docs/BUILD.md) · [Hardware matrix](docs/HARDWARE.md)
- [Recovery](docs/RECOVERY.md) · [Roadmap](docs/ROADMAP.md) · [Release checks](docs/RELEASE-CRITERIA.md)
- [XCPE supply-chain research](security/XCPE-VIDEOSTRONG.md) · [4PDA findings](research/4PDA-COMMUNITY.md)

[Русский статус](docs/STATUS-RU.md) · [Open issues](https://github.com/feshinkof-boop/Salamanka-TV-14-mecool-KM6-Delux-/issues)

## Help and support

Testing advice and patches are welcome, especially for SC2 MMC initialization, Android graphics, Amlogic audio/VPU, V01 voice input and safe recovery. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before sharing logs or binaries.

[Support the project](SUPPORT.md) (English / Русский / 中文). Support is voluntary and does not promise a release.

This is an independent project, not affiliated with MECOOL, Amlogic or slimBOXtv.
