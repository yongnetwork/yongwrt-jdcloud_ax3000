![Yongwrt for JDCloud AX3000](https://www.getpicion.com/wp-content/uploads/2026/12/image-9.png)

# Yongwrt for JDCloud AX3000 (RE-OS-03U / RE-CS-03)

**简体中文** | [繁體中文](README.zh-TW.md) | [English](README.en.md)

京东云无线宝 AX3000(哪吒 RE-OS-03U / 后羿 RE-CS-03,IPQ5018)的 Yongwrt 固件源码，基于 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) openwrt-25.12 分支(上游提交 `3a0f609352e0`)。原 ImmortalWrt 说明见 [README-ImmortalWrt.md](README-ImmortalWrt.md)。

本仓库只有固件源码，不含 U-Boot 和分区表。

**固件下载:<https://github.com/yongnetwork/yongwrt-jdcloud_ax3000/releases/latest>**

**刷机教程:<https://www.getpicion.com/archives/5056>**

## 先看这里

- **只适合 AP-MP03.5-C2 主板、64 GB eMMC 的机器。** 另有一种哪吒是 AP-MP03.3-C2 主板，网口接法和无线参数都不同，**不能刷**。以主板为准，外壳型号不算数。在原厂系统的 SSH 里运行 `cat /proc/device-tree/model`,显示 `AP-MP03.5-C2` 才能刷。
- 固件只有**大分区版**(`jdcloud_ax3000-ubootmod`):系统分区从原厂的 60 MiB 扩到 1912 MiB。刷之前要先按教程刷入定制 U-Boot 和大分区表，**原厂分区表上不能刷**。
- 只在**一台哪吒(RE-OS-03U)**上实测过。后羿(RE-CS-03)用的是同一块主板，没有真机测过。
- 有普通版和 NSS 版两种，区别见下文。
- 刷机前请先备份全部分区。ART 分区每台机器独有，丢了无法找回。
- 这款机器的备用 U-Boot 分区是空的，写 U-Boot 时断电只能拆机救。

| 项目 | 参数 |
| --- | --- |
| SoC | Qualcomm IPQ5018,2 核 Cortex-A53,1.0 GHz |
| 内存 / 闪存 | 512 MiB / 64 GB eMMC |
| 交换芯片 | Qualcomm QCA8337 |
| 无线 | IPQ5018 2.4 GHz + QCN6122 5 GHz(ath11k) |
| 网口 | WAN + LAN1-3,全千兆 |

## 改动

- **设备支持**:新增设备树 `ipq5018-jdcloud-ax3000-ubootmod.dts` 和镜像定义 `jdcloud_ax3000-ubootmod`。包含 eMMC、三色状态灯、reset 键和 joylink 键(作 WPS 键)。
- **分区**:内核在 12 MiB 的 `0:HLOS`,系统在 1912 MiB 的 `rootfs`,装插件的空间约 1.8 GB。约 55 GB 的 `storage` 分区位置不变，开机自动挂载到 `/mnt/mmcblk0p20`。
- **无线**:新增 `ipq-wifi-jdcloud_ax3000` 板级数据，取自原厂文件;校准数据从 ART 读取。
- **MAC 地址**:WAN 和 LAN 都用 ART 里的出厂地址，和原厂一致。
- **升级**:`sysupgrade` 直接写入两个分区，支持保留配置。
- **预装**:Argon 主题(默认)、[iStore](https://github.com/istoreos/istore) 应用商店(`package/istore/`,提交 `326d21c5a924`,没有改动)、`lsblk`、`xz-utils`。软件源用北大镜像。
- **默认主机名**:Yongwrt。
- **内核模块源**:`CONFIG_KMODS_REPO` 选项让镜像里的 kmods 源指向自建仓库，见下文。

源码树里还有同一作者其他 qualcommax 机型的改动。它们和这款机器共用内核补丁，所以一起保留。

## 普通版和 NSS 版

NSS 版把有线转发和两个频段的无线都交给 IPQ5018 自带的 NSS 网络处理器。源码在 [`nss` 分支](https://github.com/yongnetwork/yongwrt-jdcloud_ax3000/tree/nss),基于 fabio 给小米 AX3000 做的 [NSS 移植](https://github.com/yongnetwork/yongwrt-xiaomi_ax3000v1v2/pull/1)。

| 项目 | 普通版 | NSS 版 |
| --- | --- | --- |
| 转发 | CPU + 内核流量卸载 | NSS 12.5 + ECM |
| 系统可用的总内存 | 431 MB | 423 MB |
| 固件文件名 | `*-ubootmod-squashfs-*` | `*-ubootmod-nss-squashfs-*` |
| 适合 | 300M 左右的宽带、日常上网 | 宽带快、无线设备多、想要 CPU 余量 |

NSS 版注意：

- 它会自动关掉流量卸载，改由 ECM 加速。普通版和 NSS 版互换时，建议不保留配置。
- 不支持开了 VLAN 过滤的网桥，需要 VLAN 请用普通版。
- PPPoE 拨号没有实测。
- kmod 和普通版不通用，是单独一套，固件里已经配好。

## 实测

2026-12-29 至 30 日在一台 AP-MP03.5-C2 主板的机器上刷进闪存实测，两版都通过：

- 在定制 U-Boot 网页刷入，从闪存启动，WAN 上网，双频无线发射
- 系统内升级:NSS 版保留配置升级，NSS 版换普通版(不保留配置)
- 从 iStore 安装 Lucky 和 DiskMan,页面能打开，重启后还在;在线安装 kmod
- 恢复原厂系统和原厂分区表

测速条件：中国移动 300M/50M 宽带;有线是电脑经路由器 NAT 下载;无线是 Nothing Phone 3a 和有线电脑在局域网互传，5 GHz 80 MHz、2.4 GHz 20 MHz,两版测试时信号强度接近，各 3 次取平均。

| Mbps | 普通版 | NSS 版 |
| --- | --- | --- |
| 有线下载 | 351 | 361 |
| 有线下载时路由器 CPU | 47% | 2% |
| 5 GHz 下载 / 上传 | 310 / 400 | 678 / 662 |
| 2.4 GHz 下载 / 上传 | 80 / 81 | 166 / 124 |

有线速度受宽带限制，不是路由器的上限。上表和下面的连续运行，测的是加入 Argon 和 iStore 之前的版本;加入后内核没有变，有线下载复测为 352 / 351。

连续运行：普通版 15 分钟、NSS 版 30 分钟，其中各满载 10 分钟，没有报错和重启。**没有测过**几天以上的长时间运行、PPPoE 拨号和后羿真机。

## 关于 iStore

- 菜单「iStore」,要先联网。应用来自 iStore 自己的服务器，不由本仓库维护;依赖的软件包来自 ImmortalWrt 源。
- iStore 会用网口 MAC 地址的 MD5 生成设备标识，存在 `/etc/.app_store.id`,它的网页可以读取。
- 装完 Aria2 点「打开」会提示找不到页面，请从左侧菜单「NAS」→「Aria2」进入。
- 下载、Docker 这类占空间的应用，数据目录请设到 `/mnt/mmcblk0p20`。
- 系统内升级后，自己装的应用要重装。

## 编译

需要 Linux 编译环境，依赖和 ImmortalWrt 官方要求相同。

普通版:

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

NSS 版:

```sh
git clone -b nss https://github.com/yongnetwork/yongwrt-jdcloud_ax3000.git yongwrt-jdcloud_ax3000-nss
cd yongwrt-jdcloud_ax3000-nss
bash scripts/build-ra80v2-nss.sh
```

NSS 脚本会改写 `feeds.conf` 和 `.config`,打上 NSS 补丁后编译。

产物在 `bin/targets/qualcommax/ipq50xx/`:

- `*-initramfs-uImage.itb`:内存启动用
- `*-squashfs-factory.bin`:在定制 U-Boot 网页里首次刷入用
- `*-squashfs-sysupgrade.bin`:在系统里升级用

关于编译配置:

- 开了 `CONFIG_ALL_KMODS`,会把全部内核模块都编出来，耗时很长。只想要固件镜像的话，删掉这一行。
- 有几个可选模块编译不过，所以要加 `IGNORE_ERRORS` 跳过。
- `CONFIG_KMODS_REPO` 指向作者发布的内核模块源。只有内核 vermagic 完全一致的固件才能装那里的模块(普通版 `f0ff71b4…`,NSS 版 `936e3872…`)。自己编的固件 vermagic 一般不同，请删掉这一行，或者改成你自己的源。发布脚本是 [scripts/publish-kmods.sh](scripts/publish-kmods.sh)。

当时编译用的 feeds 版本:

| feed | 提交 |
| --- | --- |
| packages | `84bd86384928` |
| luci | `d6167ea0645c` |
| routing | `cc66db23430a` |
| telephony | `2618106d5846` |
| nss_packages(只有 NSS 版) | `0d970dbf0185` |

## 默认设置

- 管理地址 `192.168.1.1`,用户 `root`,无密码
- 主机名 `Yongwrt`
- Wi-Fi 默认开启，**没有密码**,刷完请马上设置

## 许可

和 OpenWrt / ImmortalWrt 一样，以 GPL-2.0 发布，见 [COPYING](COPYING)。iStore 来自 [istoreos/istore](https://github.com/istoreos/istore),许可见 [package/istore/LICENSE](package/istore/LICENSE)。
