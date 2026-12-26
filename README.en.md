![Yongwrt for Redmi AX3000 (RA81)](https://www.getpicion.com/wp-content/uploads/2026/12/image-9.png)

# Yongwrt for Redmi AX3000 (RA81)

[简体中文](README.md) | [繁體中文](README.zh-TW.md) | **English**

Yongwrt firmware source for the Redmi AX3000 (RA81, IPQ5018), based on the [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) openwrt-25.12 branch (upstream commit `3a0f609352e0`). The original ImmortalWrt readme is in [README-ImmortalWrt.md](README-ImmortalWrt.md).

This repository holds the firmware source only. It does not include U-Boot.

**Firmware downloads: <https://github.com/yongnetwork/yongwrt-redmi_ax3000_ra81/releases/latest>**

**Flashing guide (Chinese): <https://www.getpicion.com/archives/5106>**

## Read this first

- There is only a **big-partition build** (`xiaomi_redmi-ax3000-ubootmod`): the system partition grows from the stock 36 MiB to 117.5 MiB. Flash the custom U-Boot and the big partition table from the guide first. **It cannot be flashed on the stock partition table.**
- Tested on **one unit with the M81 board** (ESMT F50D1G41LB flash). The M79 board has not been tested.
- There is a normal build and an NSS build, see below.
- Back up every partition before flashing. Going back to stock was not tested on the test unit.

| Item | Spec |
| --- | --- |
| SoC | Qualcomm IPQ5018, 2x Cortex-A53, 1.0 GHz |
| RAM / flash | 256 MiB / 128 MiB NAND |
| Switch | Qualcomm QCA8337 |
| Wi-Fi | IPQ5018 2.4 GHz + QCN6122 5 GHz (ath11k) |
| Ports | WAN + LAN1-3, all gigabit |

## Changes

- **Device support**: the RA81 (M81 board) is the same board as the Xiaomi AX3000 V1, so `ipq5018-redmi-ax3000-ubootmod.dts` includes the V1 device tree and only changes the partitions and the Wi-Fi calibration name. The image is `xiaomi_redmi-ax3000-ubootmod` (117.5 MiB rootfs, one UBI).
- **Wi-Fi**: new `ipq-wifi-xiaomi_redmi-ax3000` board data taken from the stock files; calibration data is read from ART.
- **MAC addresses**: LAN and WAN use the factory addresses from ART, but **swapped compared with stock**. Keep this in mind if your ISP binds the line to a MAC.
- **Upgrades**: `sysupgrade` writes the single UBI in place; `fw_printenv` / `fw_setenv` work.
- **Flash**: chips with only 64 bytes of OOB fall back to 4-bit ECC.
- **256 MiB of RAM**: smaller ath11k datapath rings; zram swap on by default.
- **FullCone NAT**: a firewall reload no longer drops conntrack notifiers registered by other modules. Patch by fabio ([#1](https://github.com/yongnetwork/yongwrt-xiaomi_ax3000v1v2/pull/1)).
- **Default hostname**: Yongwrt.
- **Kernel module feed**: the `CONFIG_KMODS_REPO` option points the image's kmods feed at a self-hosted repository, see below.

The tree also carries the same author's changes for other qualcommax devices. They share kernel patches with the RA81, so they are kept.

## Normal and NSS builds

The NSS build hands wired forwarding and both Wi-Fi bands to the NSS network processor inside the IPQ5018. Its source is in the [`nss` branch](https://github.com/yongnetwork/yongwrt-redmi_ax3000_ra81/tree/nss), based on fabio's [NSS port](https://github.com/yongnetwork/yongwrt-xiaomi_ax3000v1v2/pull/1) for the Xiaomi AX3000.

| Item | Normal | NSS |
| --- | --- | --- |
| Forwarding | CPU + kernel flow offload | NSS 12.5 + ECM |
| Free RAM after boot | about 49 MB | about 33 MB |
| Image names | `*-ubootmod-squashfs-*` | `*-ubootmod-nss-squashfs-*` |
| Good for | stability, many add-ons | fast lines, many Wi-Fi clients, spare CPU |

Notes on the NSS build:

- It turns flow offload off and accelerates through ECM. If you go back to the normal build and keep settings, flow offload stays off; turn it back on under Network → Firewall if you want it.
- Bridges with VLAN filtering are not supported. Use the normal build if you need VLANs.
- PPPoE has not been tested.
- Its kernel modules are a separate set from the normal build's; the image is already configured for them.

## Tested

Flashed and tested on 2026-12-25 and 26.

- **Normal build**: four gigabit ports, both radios, `fw_printenv`, a `sysupgrade` that keeps settings and the online package feeds all work; about 10 hours of uptime without a crash. The phone dropped off 2.4 GHz twice during testing, cause unknown.
- **NSS build**: wired and both radios run through NSS; reboot and firewall reload work, no crashes. **It has not had a long run yet.**

Test setup: China Mobile 300/50 Mbps broadband. Wired is a PC downloading through the router's NAT. Wi-Fi is a Nothing Phone 3a exchanging data with a wired PC on the LAN, 5 GHz at 80 MHz and 2.4 GHz at 20 MHz, average of 3 runs.

| Mbps | Normal | NSS |
| --- | --- | --- |
| Wired download (2 runs) | 298 / 359 | 356 / 360 |
| Router CPU during wired download | mostly 23-54% | 1-3% |
| 5 GHz down / up | 193 / 202 | 433 / 541 |
| 2.4 GHz down / up | 104 / 50 | 129 / 70 |

**The Wi-Fi numbers are not directly comparable**: the phone had a much stronger signal during the NSS run. The reliable difference is the CPU load.

## Building

You need a Linux build host with the same dependencies ImmortalWrt requires.

Normal build:

```sh
git clone https://github.com/yongnetwork/yongwrt-redmi_ax3000_ra81.git
cd yongwrt-redmi_ax3000_ra81
./scripts/feeds update -a
./scripts/feeds install -a
cp redmi_ax3000_ra81.diffconfig .config
make defconfig
make download -j8
make -j$(nproc) IGNORE_ERRORS=m
```

NSS build:

```sh
git clone -b nss https://github.com/yongnetwork/yongwrt-redmi_ax3000_ra81.git yongwrt-redmi_ax3000_ra81-nss
cd yongwrt-redmi_ax3000_ra81-nss
bash scripts/build-ra80v2-nss.sh
```

The NSS script rewrites `feeds.conf` and `.config`, applies the NSS patches and builds.

Images end up in `bin/targets/qualcommax/ipq50xx/`:

- `*-initramfs-uImage.itb`: boot from RAM
- `*-squashfs-factory.ubi`: first install from the custom U-Boot web page
- `*-squashfs-sysupgrade.bin`: upgrade from a running system

About the build config:

- It turns on `CONFIG_ALL_KMODS`, which builds every kernel module and takes a long time. Drop that line if you only want the images.
- A few optional modules fail to build, which is why `IGNORE_ERRORS=m` is needed.
- `CONFIG_KMODS_REPO` points at the author's kernel module feed. Only images with the exact same kernel vermagic can install modules from it (`f0ff71b4…` for the normal build, `936e3872…` for NSS). Your own build will usually have a different vermagic: remove that line or point it at your own feed. The publishing script is [scripts/publish-kmods.sh](scripts/publish-kmods.sh).

Feed revisions used for the build:

| feed | commit |
| --- | --- |
| packages | `84bd86384928` |
| luci | `d6167ea0645c` |
| routing | `cc66db23430a` |
| telephony | `2618106d5846` |

## Defaults

- Web admin at `192.168.1.1`, user `root`, no password
- Hostname `Yongwrt`
- Wi-Fi has no password, set one after flashing

## License

GPL-2.0, as OpenWrt / ImmortalWrt, see [COPYING](COPYING).
