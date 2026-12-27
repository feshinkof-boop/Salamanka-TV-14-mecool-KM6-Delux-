# MECOOL KM6 Deluxe Rev. 1 · Android 14 RAM/NBD device tree

For [issue #14](https://github.com/feshinkof-boop/Salamanka-TV-14-mecool-KM6-Delux-/issues/14), this is the standalone board tree used with the Stage 52 physical boot on SC2 / AH212. The board has 4 GB of RAM. This particular test tree describes only the first 2 GiB. It selects USB peripheral mode for the NBD transport and sets the DWC2 gadget RX FIFO to 536 words. Later watchdog and wireless changes are deliberately absent.

## Compare offline

The DTS is self-contained. No DTSI or C preprocessing is needed. From this directory with the device tree compiler installed, run

```sh
dtc -I dts -O dtb -o rebuilt.dtb km6-6.18-full-usb-device.dts
sha256sum rebuilt.dtb dtb-km6-full-2g-usb-device.dtb
cmp rebuilt.dtb dtb-km6-full-2g-usb-device.dtb
```

The supplied DTB was reconstructed from the historical DTS. Its 21,254 bytes match the SHA-256 logged during bring-up. If a compiler emits a different layout, compare both trees with `dtc -s -I dtb -O dts`. This snapshot is for offline comparison. It is not a flashable image or a recovery procedure.

| Artifact | SHA-256 |
| --- | --- |
| DTS | `efd010c9268441e8edabceb1faa81aa00dd0a582db1a94b9f7c9bff40aa9d840` |
| DTB | `8be133e54023785a8e3c22ae54b35a7ae4163fc195a949c37485b4caab4048df` |
| Image-6.18.55-salamanka-selinux (reference only) | `3c675126986101e6c6e389b9e30e996fd626fed8aa78c1041e6d5b7cb7686db8` |

## Kernel and source provenance

The working pair combines the Stage 34 ARM64 Linux **6.18.55** kernel and the Stage 43 DTB. Local research commits are listed here to identify the inputs. They belong to the development repository.

- Stage 34 config — `6fd95b0461e42e0486aef2da85ed5894661b26d6`
- Stage 43 DTS — `9391b94eb1d25fb88b2b32c844982cfd040aede9` (Git blob `a12bb113a6c281c50a8d0eef78a2711856048832`)

The DTS header documents the Devmfc board tree ancestry and the conversion to a single SC2 clock provider. The kernel used a local SC2/S4 forward port. The [earlier SC2 work](https://github.com/hkallweit/linux-amlogic-sc2/tree/3730dc06ac5eb6282995ca8f82636b106429a796) is a 5.18-rc2 reference, not the running kernel.

The large Stage 2 patch contains the Meson display and SC2 changes, including reference DTSI files. The three smaller patches cover the clock table, thermal sensor bindings and a SanDisk USB quirk. These are the archived patches available for comparison. The original kernel source directory has no tracked Git revision in the research history. The exact patch subset and application order have not been verified by rebuilding the kernel. Do not assume all four are required on a different tree.

The standalone DTS retains its GPL-2.0+ OR MIT notice. Keep the original file headers and license notices when reusing the kernel changes.
