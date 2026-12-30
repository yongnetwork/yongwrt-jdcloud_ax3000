![Yongwrt for JDCloud AX3000](https://www.getpicion.com/wp-content/uploads/2026/12/image-9.png)

# Yongwrt for JDCloud AX3000 (RE-OS-03U / RE-CS-03)

[简体中文](README.md) | [繁體中文](README.zh-TW.md) | **English**

Yongwrt firmware source for the JDCloud AX3000 (Nezha RE-OS-03U / Houyi RE-CS-03, IPQ5018), based on the [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) openwrt-25.12 branch (upstream commit `3a0f609352e0`). The original ImmortalWrt readme is in [README-ImmortalWrt.md](README-ImmortalWrt.md).

This repository holds the firmware source only. It does not include U-Boot or the partition table.

**Firmware downloads: <https://github.com/yongnetwork/yongwrt-jdcloud_ax3000/releases/latest>**

**Flashing guide (Chinese): <https://www.getpicion.com/archives/5056>**

## Read this first

- **Only for units with the AP-MP03.5-C2 board and 64 GB of eMMC.** Some Nezha units have an AP-MP03.3-C2 board with different port wiring and Wi-Fi data: **do not flash those**. Go by the board, not by the model on the case. Run `cat /proc/device-tree/model` over SSH on the stock system and only continue if it shows `AP-MP03.5-C2`.
- There is only a **big-partition build** (`jdcloud_ax3000-ubootmod`): the system partition grows from the stock 60 MiB to 1912 MiB. Flash the custom U-Boot and the big partition table from the guide first. **It cannot be flashed on the stock partition table.**
- Tested on **one Nezha (RE-OS-03U)**. The Houyi (RE-CS-03) uses the same board but has not been tested.
- There is a normal build and an NSS build, see below.
- Back up every partition before flashing. ART is unique to each unit and cannot be recovered if lost.
- The backup U-Boot partition on this device is empty. If power fails while U-Boot is being written, you have to open the case to recover.

| Item | Spec |
| --- | --- |
| SoC | Qualcomm IPQ5018, 2x Cortex-A53, 1.0 GHz |
| RAM / flash | 512 MiB / 64 GB eMMC |
| Switch | Qualcomm QCA8337 |
| Wi-Fi | IPQ5018 2.4 GHz + QCN6122 5 GHz (ath11k) |
| Ports | WAN + LAN1-3, all gigabit |

## Changes

- **Device support**: new device tree `ipq5018-jdcloud-ax3000-ubootmod.dts` and image `jdcloud_ax3000-ubootmod`, covering the eMMC, the three-colour status LED, the reset button and the joylink button (used as WPS).
- **Partitions**: the kernel lives in a 12 MiB `0:HLOS`, the system in a 1912 MiB `rootfs` with about 1.8 GB free for packages. The `storage` partition (about 55 GB) stays where it is and is mounted at `/mnt/mmcblk0p20` on boot.
- **Wi-Fi**: new `ipq-wifi-jdcloud_ax3000` board data taken from the stock files; calibration data is read from ART.
- **MAC addresses**: WAN and LAN use the factory addresses from ART, same as stock.
- **Upgrades**: `sysupgrade` writes both partitions directly and can keep settings.
- **Preinstalled**: the Argon theme (default), the [iStore](https://github.com/istoreos/istore) app store (`package/istore/`, commit `326d21c5a924`, unmodified), `lsblk` and `xz-utils`. Package feeds use the Peking University mirror.
- **Default hostname**: Yongwrt.
- **Kernel module feed**: the `CONFIG_KMODS_REPO` option points the image's kmods feed at a self-hosted repository, see below.

The tree also carries the same author's changes for other qualcommax devices. They share kernel patches with this one, so they are kept.

## Normal and NSS builds

The NSS build hands wired forwarding and both Wi-Fi bands to the NSS network processor inside the IPQ5018. Its source is in the [`nss` branch](https://github.com/yongnetwork/yongwrt-jdcloud_ax3000/tree/nss), based on fabio's [NSS port](https://github.com/yongnetwork/yongwrt-xiaomi_ax3000v1v2/pull/1) for the Xiaomi AX3000.

| Item | Normal | NSS |
| --- | --- | --- |
| Forwarding | CPU + kernel flow offload | NSS 12.5 + ECM |
| Total RAM visible to the system | 431 MB | 423 MB |
| Image names | `*-ubootmod-squashfs-*` | `*-ubootmod-nss-squashfs-*` |
| Good for | lines around 300 Mbps, everyday use | fast lines, many Wi-Fi clients, spare CPU |

Notes on the NSS build:

- It turns flow offload off and accelerates through ECM. Do not keep settings when switching between the normal and NSS builds.
- Bridges with VLAN filtering are not supported. Use the normal build if you need VLANs.
- PPPoE has not been tested.
- Its kernel modules are a separate set from the normal build's; the image is already configured for them.

## Tested

Flashed and tested on 2026-12-29 and 30 on one unit with the AP-MP03.5-C2 board. Both builds passed:

- flashing from the custom U-Boot web page, booting from eMMC, internet over WAN, both radios up
- upgrading from the running system: NSS to NSS keeping settings, NSS to normal without settings
- installing Lucky and DiskMan from iStore, opening their pages, still there after a reboot; installing kernel modules online
- going back to the stock system and stock partition table

Test setup: China Mobile 300/50 Mbps broadband. Wired is a PC downloading through the router's NAT. Wi-Fi is a Nothing Phone 3a exchanging data with a wired PC on the LAN, 5 GHz at 80 MHz and 2.4 GHz at 20 MHz, with similar signal strength for both builds, average of 3 runs.

| Mbps | Normal | NSS |
| --- | --- | --- |
| Wired download | 351 | 361 |
| Router CPU during wired download | 47% | 2% |
| 5 GHz down / up | 310 / 400 | 678 / 662 |
| 2.4 GHz down / up | 80 / 81 | 166 / 124 |

The wired numbers are limited by the broadband line, not by the router. This table and the runs below were measured before Argon and iStore were added; the kernel has not changed since, and the wired download measured 352 / 351 afterwards.

Continuous runs: 15 minutes for the normal build and 30 minutes for NSS, each with 10 minutes at full load, no errors or reboots. **Not tested**: running for days, PPPoE, and a Houyi unit.

## About iStore

- Open it from the "iStore" menu once the router is online. Apps come from iStore's own servers and are not maintained here; their dependencies come from the ImmortalWrt feeds. The store and most apps are in Chinese.
- iStore creates a device ID from the MD5 of a port's MAC address and stores it in `/etc/.app_store.id`; its web page can read it.
- After installing Aria2, the store's "open" button leads to a missing page. Use NAS → Aria2 in the menu instead.
- For apps that need a lot of space (downloads, Docker), put their data under `/mnt/mmcblk0p20`.
- Apps you installed have to be reinstalled after a system upgrade.

## Building

You need a Linux build host with the same dependencies ImmortalWrt requires.

Normal build:

```sh
git clone https://github.com/yongnetwork/yongwrt-jdcloud_ax3000.git
cd yongwrt-jdcloud_ax3000
./scripts/feeds update -a
./scripts/feeds install -a
cp jdcloud_ax3000.diffconfig .config
make defconfig
make download -j8
make -j$(nproc) IGNORE_ERRORS="n m"
```

NSS build:

```sh
git clone -b nss https://github.com/yongnetwork/yongwrt-jdcloud_ax3000.git yongwrt-jdcloud_ax3000-nss
cd yongwrt-jdcloud_ax3000-nss
bash scripts/build-ra80v2-nss.sh
```

The NSS script rewrites `feeds.conf` and `.config`, applies the NSS patches and builds.

Images end up in `bin/targets/qualcommax/ipq50xx/`:

- `*-initramfs-uImage.itb`: boot from RAM
- `*-squashfs-factory.bin`: first install from the custom U-Boot web page
- `*-squashfs-sysupgrade.bin`: upgrade from a running system

About the build config:

- It turns on `CONFIG_ALL_KMODS`, which builds every kernel module and takes a long time. Drop that line if you only want the images.
- A few optional modules fail to build, which is why `IGNORE_ERRORS` is needed.
- `CONFIG_KMODS_REPO` points at the author's kernel module feed. Only images with the exact same kernel vermagic can install modules from it (`f0ff71b4…` for the normal build, `936e3872…` for NSS). Your own build will usually have a different vermagic: remove that line or point it at your own feed. The publishing script is [scripts/publish-kmods.sh](scripts/publish-kmods.sh).

Feed revisions used for the build:

| feed | commit |
| --- | --- |
| packages | `84bd86384928` |
| luci | `d6167ea0645c` |
| routing | `cc66db23430a` |
| telephony | `2618106d5846` |
| nss_packages (NSS build only) | `0d970dbf0185` |

## Defaults

- Web admin at `192.168.1.1`, user `root`, no password
- Hostname `Yongwrt`
- Wi-Fi is on and has **no password**, set one right after flashing

## License

GPL-2.0, as OpenWrt / ImmortalWrt, see [COPYING](COPYING). iStore comes from [istoreos/istore](https://github.com/istoreos/istore); its license is in [package/istore/LICENSE](package/istore/LICENSE).
