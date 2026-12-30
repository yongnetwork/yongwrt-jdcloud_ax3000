![Yongwrt for JDCloud AX3000](https://www.getpicion.com/wp-content/uploads/2026/12/image-9.png)

# Yongwrt for JDCloud AX3000 (RE-OS-03U / RE-CS-03)

[简体中文](README.md) | **繁體中文** | [English](README.en.md)

京東雲無線寶 AX3000(哪吒 RE-OS-03U / 后羿 RE-CS-03,IPQ5018)的 Yongwrt 韌體原始碼，基於 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) openwrt-25.12 分支(上游提交 `3a0f609352e0`)。原 ImmortalWrt 說明見 [README-ImmortalWrt.md](README-ImmortalWrt.md)。

本倉庫只有韌體原始碼，不含 U-Boot 和分區表。

**韌體下載:<https://github.com/yongnetwork/yongwrt-jdcloud_ax3000/releases/latest>**

**刷機教學(簡體中文):<https://www.getpicion.com/archives/5056>**

## 先看這裡

- **只適合 AP-MP03.5-C2 主機板、64 GB eMMC 的機器。** 另有一種哪吒是 AP-MP03.3-C2 主機板，網口接法和無線參數都不同，**不能刷**。以主機板為準，外殼型號不算數。在原廠系統的 SSH 裡執行 `cat /proc/device-tree/model`,顯示 `AP-MP03.5-C2` 才能刷。
- 韌體只有**大分區版**(`jdcloud_ax3000-ubootmod`):系統分區從原廠的 60 MiB 擴到 1912 MiB。刷之前要先依教學刷入客製 U-Boot 和大分區表，**原廠分區表上不能刷**。
- 只在**一台哪吒(RE-OS-03U)**上實測過。后羿(RE-CS-03)用的是同一塊主機板，沒有實機測過。
- 有普通版和 NSS 版兩種，差別見下文。
- 刷機前請先備份全部分區。ART 分區每台機器獨有，丟了無法找回。
- 這款機器的備用 U-Boot 分區是空的，寫 U-Boot 時斷電只能拆機救。

| 項目 | 規格 |
| --- | --- |
| SoC | Qualcomm IPQ5018,2 核 Cortex-A53,1.0 GHz |
| 記憶體 / 快閃記憶體 | 512 MiB / 64 GB eMMC |
| 交換晶片 | Qualcomm QCA8337 |
| 無線 | IPQ5018 2.4 GHz + QCN6122 5 GHz(ath11k) |
| 網口 | WAN + LAN1-3,全 Gigabit |

## 改動

- **裝置支援**:新增裝置樹 `ipq5018-jdcloud-ax3000-ubootmod.dts` 和映像定義 `jdcloud_ax3000-ubootmod`。包含 eMMC、三色狀態燈、reset 鍵和 joylink 鍵(作 WPS 鍵)。
- **分區**:核心在 12 MiB 的 `0:HLOS`,系統在 1912 MiB 的 `rootfs`,裝外掛的空間約 1.8 GB。約 55 GB 的 `storage` 分區位置不變，開機自動掛載到 `/mnt/mmcblk0p20`。
- **無線**:新增 `ipq-wifi-jdcloud_ax3000` 板級資料，取自原廠檔案;校準資料從 ART 讀取。
- **MAC 位址**:WAN 和 LAN 都用 ART 裡的出廠位址，和原廠一致。
- **升級**:`sysupgrade` 直接寫入兩個分區，支援保留設定。
- **預裝**:Argon 主題(預設)、[iStore](https://github.com/istoreos/istore) 應用商店(`package/istore/`,提交 `326d21c5a924`,沒有改動)、`lsblk`、`xz-utils`。軟體來源用北大鏡像。
- **預設主機名**:Yongwrt。
- **核心模組來源**:`CONFIG_KMODS_REPO` 選項讓映像裡的 kmods 來源指向自建倉庫，見下文。

原始碼樹裡還有同一作者其他 qualcommax 機型的改動。它們和這款機器共用核心修補，所以一起保留。

## 普通版和 NSS 版

NSS 版把有線轉發和兩個頻段的無線都交給 IPQ5018 內建的 NSS 網路處理器。原始碼在 [`nss` 分支](https://github.com/yongnetwork/yongwrt-jdcloud_ax3000/tree/nss),基於 fabio 為小米 AX3000 做的 [NSS 移植](https://github.com/yongnetwork/yongwrt-xiaomi_ax3000v1v2/pull/1)。

| 項目 | 普通版 | NSS 版 |
| --- | --- | --- |
| 轉發 | CPU + 核心流量卸載 | NSS 12.5 + ECM |
| 系統可用的總記憶體 | 431 MB | 423 MB |
| 韌體檔名 | `*-ubootmod-squashfs-*` | `*-ubootmod-nss-squashfs-*` |
| 適合 | 300M 左右的寬頻、日常上網 | 寬頻快、無線裝置多、想要 CPU 餘量 |

NSS 版注意：

- 它會自動關掉流量卸載，改由 ECM 加速。普通版和 NSS 版互換時，建議不保留設定。
- 不支援開了 VLAN 過濾的橋接，需要 VLAN 請用普通版。
- PPPoE 撥號沒有實測。
- kmod 和普通版不通用，是單獨一套，韌體裡已經設定好。

## 實測

2026-12-29 至 30 日在一台 AP-MP03.5-C2 主機板的機器上刷進快閃記憶體實測，兩版都通過：

- 在客製 U-Boot 網頁刷入，從快閃記憶體開機，WAN 上網，雙頻無線發射
- 系統內升級:NSS 版保留設定升級，NSS 版換普通版(不保留設定)
- 從 iStore 安裝 Lucky 和 DiskMan,頁面能打開，重新開機後還在;線上安裝 kmod
- 恢復原廠系統和原廠分區表

測速條件：中國移動 300M/50M 寬頻;有線是電腦經路由器 NAT 下載;無線是 Nothing Phone 3a 和有線電腦在區域網路互傳，5 GHz 80 MHz、2.4 GHz 20 MHz,兩版測試時訊號強度接近，各 3 次取平均。

| Mbps | 普通版 | NSS 版 |
| --- | --- | --- |
| 有線下載 | 351 | 361 |
| 有線下載時路由器 CPU | 47% | 2% |
| 5 GHz 下載 / 上傳 | 310 / 400 | 678 / 662 |
| 2.4 GHz 下載 / 上傳 | 80 / 81 | 166 / 124 |

有線速度受寬頻限制，不是路由器的上限。上表和下面的連續執行，測的是加入 Argon 和 iStore 之前的版本;加入後核心沒有變，有線下載複測為 352 / 351。

連續執行：普通版 15 分鐘、NSS 版 30 分鐘，其中各滿載 10 分鐘，沒有報錯和重新開機。**沒有測過**幾天以上的長時間執行、PPPoE 撥號和后羿實機。

## 關於 iStore

- 選單「iStore」,要先連網。應用來自 iStore 自己的伺服器，不由本倉庫維護;相依的套件來自 ImmortalWrt 來源。
- iStore 會用網路埠 MAC 位址的 MD5 產生裝置識別碼，存在 `/etc/.app_store.id`,它的網頁可以讀取。
- 裝完 Aria2 點「打開」會提示找不到頁面，請從左側選單「NAS」→「Aria2」進入。
- 下載、Docker 這類佔空間的應用，資料目錄請設到 `/mnt/mmcblk0p20`。
- 系統內升級後，自己裝的應用要重裝。

## 編譯

需要 Linux 編譯環境，相依套件和 ImmortalWrt 官方要求相同。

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

NSS 腳本會改寫 `feeds.conf` 和 `.config`,打上 NSS 修補後編譯。

產物在 `bin/targets/qualcommax/ipq50xx/`:

- `*-initramfs-uImage.itb`:記憶體開機用
- `*-squashfs-factory.bin`:在客製 U-Boot 網頁裡首次刷入用
- `*-squashfs-sysupgrade.bin`:在系統裡升級用

關於編譯設定:

- 開了 `CONFIG_ALL_KMODS`,會把全部核心模組都編出來，耗時很長。只想要韌體映像的話，刪掉這一行。
- 有幾個可選模組編譯不過，所以要加 `IGNORE_ERRORS` 跳過。
- `CONFIG_KMODS_REPO` 指向作者發布的核心模組來源。只有核心 vermagic 完全一致的韌體才能裝那裡的模組(普通版 `f0ff71b4…`,NSS 版 `936e3872…`)。自己編的韌體 vermagic 一般不同，請刪掉這一行，或者改成你自己的來源。發布腳本是 [scripts/publish-kmods.sh](scripts/publish-kmods.sh)。

當時編譯用的 feeds 版本:

| feed | 提交 |
| --- | --- |
| packages | `84bd86384928` |
| luci | `d6167ea0645c` |
| routing | `cc66db23430a` |
| telephony | `2618106d5846` |
| nss_packages(只有 NSS 版) | `0d970dbf0185` |

## 預設設定

- 管理位址 `192.168.1.1`,使用者 `root`,無密碼
- 主機名 `Yongwrt`
- Wi-Fi 預設開啟，**沒有密碼**,刷完請馬上設定

## 授權

和 OpenWrt / ImmortalWrt 一樣，以 GPL-2.0 發布，見 [COPYING](COPYING)。iStore 來自 [istoreos/istore](https://github.com/istoreos/istore),授權見 [package/istore/LICENSE](package/istore/LICENSE)。
