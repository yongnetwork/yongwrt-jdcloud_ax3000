![Yongwrt for Redmi AX3000 (RA81)](https://www.getpicion.com/wp-content/uploads/2026/12/image-9.png)

# Yongwrt for Redmi AX3000 (RA81)

**简体中文** | [繁體中文](README.zh-TW.md) | [English](README.en.md)

红米 AX3000(RA81,IPQ5018)的 Yongwrt 固件源码，基于 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) openwrt-25.12 分支(上游提交 `3a0f609352e0`)。原 ImmortalWrt 说明见 [README-ImmortalWrt.md](README-ImmortalWrt.md)。

本仓库只有固件源码，不含 U-Boot。

**固件下载:<https://github.com/yongnetwork/yongwrt-redmi_ax3000_ra81/releases/latest>**

**刷机教程:<https://www.getpicion.com/archives/5106>**

## 先看这里

- 固件只有**大分区版**(`xiaomi_redmi-ax3000-ubootmod`):系统分区从原厂的 36 MiB 扩到 117.5 MiB。刷之前要先按教程刷入定制 U-Boot 和大分区表，**原厂分区表上不能刷**。
- 只在**一台 M81 主板**(ESMT F50D1G41LB 闪存)上实测过。M79 主板没有实机测过。
- 有普通版和 NSS 版两种，区别见下文。
- 刷机前请先备份全部分区。恢复原厂没有在测试机上实测。

| 项目 | 参数 |
| --- | --- |
| SoC | Qualcomm IPQ5018,2 核 Cortex-A53,1.0 GHz |
| 内存 / 闪存 | 256 MiB / 128 MiB NAND |
| 交换芯片 | Qualcomm QCA8337 |
| 无线 | IPQ5018 2.4 GHz + QCN6122 5 GHz(ath11k) |
| 网口 | WAN + LAN1-3,全千兆 |

## 改动

- **设备支持**:RA81(M81 主板)和小米 AX3000 V1 是同一块板，设备树 `ipq5018-redmi-ax3000-ubootmod.dts` 直接引用 V1 的，只改分区和无线校准名。镜像定义 `xiaomi_redmi-ax3000-ubootmod`(117.5 MiB rootfs,单个 UBI)。
- **无线**:新增 `ipq-wifi-xiaomi_redmi-ax3000` 板级数据，取自原厂文件;校准数据从 ART 读取。
- **MAC 地址**:LAN 和 WAN 都用 ART 里的出厂地址，但**和原厂对调**。宽带绑定了 MAC 的要留意。
- **升级**:`sysupgrade` 把单个 UBI 原地写入大分区;`fw_printenv` / `fw_setenv` 可用。
- **闪存**:OOB 只有 64 字节的闪存自动改用 4-bit ECC。
- **256 MiB 内存**:ath11k 数据通路的环形缓冲区改小;默认开启 zram 交换。
- **FullCone NAT**:防火墙重载时不再清掉其他模块注册的连接跟踪通知。补丁来自 fabio([#1](https://github.com/yongnetwork/yongwrt-xiaomi_ax3000v1v2/pull/1))。
- **默认主机名**:Yongwrt。
- **内核模块源**:`CONFIG_KMODS_REPO` 选项让镜像里的 kmods 源指向自建仓库，见下文。

源码树里还有同一作者其他 qualcommax 机型的改动。它们和 RA81 共用内核补丁，所以一起保留。

## 普通版和 NSS 版

NSS 版把有线转发和两个频段的无线都交给 IPQ5018 自带的 NSS 网络处理器。源码在 [`nss` 分支](https://github.com/yongnetwork/yongwrt-redmi_ax3000_ra81/tree/nss),基于 fabio 给小米 AX3000 做的 [NSS 移植](https://github.com/yongnetwork/yongwrt-xiaomi_ax3000v1v2/pull/1)。

| 项目 | 普通版 | NSS 版 |
| --- | --- | --- |
| 转发 | CPU + 内核流量卸载 | NSS 12.5 + ECM |
| 开机后可用内存 | 约 49 MB | 约 33 MB |
| 固件文件名 | `*-ubootmod-squashfs-*` | `*-ubootmod-nss-squashfs-*` |
| 适合 | 求稳、插件装得多 | 宽带快、无线设备多、想要 CPU 余量 |

NSS 版注意：

- 它会自动关掉流量卸载，改由 ECM 加速。保留配置刷回普通版后流量卸载仍是关的，需要的话在「网络 → 防火墙」里重新打开。
- 不支持开了 VLAN 过滤的网桥，需要 VLAN 请用普通版。
- PPPoE 拨号没有实测。
- kmod 和普通版不通用，是单独一套，固件里已经配好。

## 实测

2026-12-25 至 26 日刷进闪存实测。

- **普通版**:四个网口千兆、双频无线、`fw_printenv`、保留配置的 `sysupgrade`、在线软件源都正常，连续运行约 10 小时没有崩溃。测 2.4 GHz 时手机断开过两次，原因未确认。
- **NSS 版**:有线和双频无线都接入 NSS,重启、防火墙重载正常，没有崩溃。**还没有长时间运行**。

测速条件：中国移动 300M/50M 宽带;有线是电脑经路由器 NAT 下载;无线是 Nothing Phone 3a 和有线电脑在局域网互传，5 GHz 80 MHz、2.4 GHz 20 MHz,各 3 次取平均。

| Mbps | 普通版 | NSS 版 |
| --- | --- | --- |
| 有线下载(2 次) | 298 / 359 | 356 / 360 |
| 有线下载时路由器 CPU | 大多 23-54% | 1-3% |
| 5 GHz 下载 / 上传 | 193 / 202 | 433 / 541 |
| 2.4 GHz 下载 / 上传 | 104 / 50 | 129 / 70 |

**无线速度不能直接比较**:测 NSS 版时手机信号明显更强。可靠的区别是 CPU 占用。

## 编译

需要 Linux 编译环境，依赖和 ImmortalWrt 官方要求相同。

普通版:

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

NSS 版:

```sh
git clone -b nss https://github.com/yongnetwork/yongwrt-redmi_ax3000_ra81.git yongwrt-redmi_ax3000_ra81-nss
cd yongwrt-redmi_ax3000_ra81-nss
bash scripts/build-ra80v2-nss.sh
```

NSS 脚本会改写 `feeds.conf` 和 `.config`,打上 NSS 补丁后编译。

产物在 `bin/targets/qualcommax/ipq50xx/`:

- `*-initramfs-uImage.itb`:内存启动用
- `*-squashfs-factory.ubi`:在定制 U-Boot 网页里首次刷入用
- `*-squashfs-sysupgrade.bin`:在系统里升级用

关于编译配置:

- 开了 `CONFIG_ALL_KMODS`,会把全部内核模块都编出来，耗时很长。只想要固件镜像的话，删掉这一行。
- 有几个可选模块编译不过，所以要加 `IGNORE_ERRORS=m` 跳过。
- `CONFIG_KMODS_REPO` 指向作者发布的内核模块源。只有内核 vermagic 完全一致的固件才能装那里的模块(普通版 `f0ff71b4…`,NSS 版 `936e3872…`)。自己编的固件 vermagic 一般不同，请删掉这一行，或者改成你自己的源。发布脚本是 [scripts/publish-kmods.sh](scripts/publish-kmods.sh)。

当时编译用的 feeds 版本:

| feed | 提交 |
| --- | --- |
| packages | `84bd86384928` |
| luci | `d6167ea0645c` |
| routing | `cc66db23430a` |
| telephony | `2618106d5846` |

## 默认设置

- 管理地址 `192.168.1.1`,用户 `root`,无密码
- 主机名 `Yongwrt`
- Wi-Fi 默认没有密码，刷完请先设置

## 许可

和 OpenWrt / ImmortalWrt 一样，以 GPL-2.0 发布，见 [COPYING](COPYING)。
