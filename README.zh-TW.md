![Yongwrt for Redmi AX3000 (RA81)](https://www.getpicion.com/wp-content/uploads/2026/12/image-9.png)

# Yongwrt for Redmi AX3000 (RA81)

[简体中文](README.md) | **繁體中文** | [English](README.en.md)

紅米 AX3000(RA81,IPQ5018)的 Yongwrt 韌體原始碼，基於 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) openwrt-25.12 分支(上游提交 `3a0f609352e0`)。原 ImmortalWrt 說明見 [README-ImmortalWrt.md](README-ImmortalWrt.md)。

本倉庫只有韌體原始碼，不含 U-Boot。

**韌體下載:<https://github.com/yongnetwork/yongwrt-redmi_ax3000_ra81/releases/latest>**

**刷機教學:<https://www.getpicion.com/archives/5106>**

## 先看這裡

- 韌體只有**大分區版**(`xiaomi_redmi-ax3000-ubootmod`):系統分區從原廠的 36 MiB 擴到 117.5 MiB。刷之前要先依教學刷入客製 U-Boot 和大分區表，**原廠分區表上不能刷**。
- 只在**一台 M81 主機板**(ESMT F50D1G41LB 快閃記憶體)上實測過。M79 主機板沒有實機測過。
- 有普通版和 NSS 版兩種，差別見下文。
- 刷機前請先備份全部分區。恢復原廠沒有在測試機上實測。

| 項目 | 規格 |
| --- | --- |
| SoC | Qualcomm IPQ5018,2 核 Cortex-A53,1.0 GHz |
| 記憶體 / 快閃記憶體 | 256 MiB / 128 MiB NAND |
| 交換晶片 | Qualcomm QCA8337 |
| 無線 | IPQ5018 2.4 GHz + QCN6122 5 GHz(ath11k) |
| 網口 | WAN + LAN1-3,全 Gigabit |

## 改動

- **裝置支援**:RA81(M81 主機板)和小米 AX3000 V1 是同一塊板，裝置樹 `ipq5018-redmi-ax3000-ubootmod.dts` 直接引用 V1 的，只改分區和無線校準名稱。映像定義 `xiaomi_redmi-ax3000-ubootmod`(117.5 MiB rootfs,單一 UBI)。
- **無線**:新增 `ipq-wifi-xiaomi_redmi-ax3000` 板級資料，取自原廠檔案;校準資料從 ART 讀取。
- **MAC 位址**:LAN 和 WAN 都用 ART 裡的出廠位址，但**和原廠對調**。寬頻綁定了 MAC 的要留意。
- **升級**:`sysupgrade` 把單一 UBI 原地寫入大分區;`fw_printenv` / `fw_setenv` 可用。
- **快閃記憶體**:OOB 只有 64 位元組的晶片自動改用 4-bit ECC。
- **256 MiB 記憶體**:ath11k 資料通路的環形緩衝區改小;預設開啟 zram 交換。
- **FullCone NAT**:防火牆重新載入時不再清掉其他模組註冊的連線追蹤通知。修補來自 fabio([#1](https://github.com/yongnetwork/yongwrt-xiaomi_ax3000v1v2/pull/1))。
- **預設主機名**:Yongwrt。
- **核心模組來源**:`CONFIG_KMODS_REPO` 選項讓映像裡的 kmods 來源指向自建倉庫，見下文。

原始碼樹裡還有同一作者其他 qualcommax 機型的改動。它們和 RA81 共用核心修補，所以一起保留。

## 普通版和 NSS 版

NSS 版把有線轉發和兩個頻段的無線都交給 IPQ5018 內建的 NSS 網路處理器。原始碼在 [`nss` 分支](https://github.com/yongnetwork/yongwrt-redmi_ax3000_ra81/tree/nss),基於 fabio 為小米 AX3000 做的 [NSS 移植](https://github.com/yongnetwork/yongwrt-xiaomi_ax3000v1v2/pull/1)。

| 項目 | 普通版 | NSS 版 |
| --- | --- | --- |
| 轉發 | CPU + 核心流量卸載 | NSS 12.5 + ECM |
| 開機後可用記憶體 | 約 49 MB | 約 33 MB |
| 韌體檔名 | `*-ubootmod-squashfs-*` | `*-ubootmod-nss-squashfs-*` |
| 適合 | 求穩、外掛裝得多 | 寬頻快、無線裝置多、想要 CPU 餘量 |

NSS 版注意：

- 它會自動關掉流量卸載，改由 ECM 加速。保留設定刷回普通版後流量卸載仍是關的，需要的話在「網路 → 防火牆」裡重新開啟。
- 不支援開了 VLAN 過濾的橋接，需要 VLAN 請用普通版。
- PPPoE 撥號沒有實測。
- kmod 和普通版不通用，是單獨一套，韌體裡已經設定好。

## 實測

2026-12-25 至 26 日刷進快閃記憶體實測。

- **普通版**:四個網口 Gigabit、雙頻無線、`fw_printenv`、保留設定的 `sysupgrade`、線上軟體來源都正常，連續執行約 10 小時沒有當機。測 2.4 GHz 時手機斷開過兩次，原因未確認。
- **NSS 版**:有線和雙頻無線都接入 NSS,重新開機、防火牆重新載入正常，沒有當機。**還沒有長時間執行**。

測速條件：中國移動 300M/50M 寬頻;有線是電腦經路由器 NAT 下載;無線是 Nothing Phone 3a 和有線電腦在區域網路互傳，5 GHz 80 MHz、2.4 GHz 20 MHz,各 3 次取平均。

| Mbps | 普通版 | NSS 版 |
| --- | --- | --- |
| 有線下載(2 次) | 298 / 359 | 356 / 360 |
| 有線下載時路由器 CPU | 大多 23-54% | 1-3% |
| 5 GHz 下載 / 上傳 | 193 / 202 | 433 / 541 |
| 2.4 GHz 下載 / 上傳 | 104 / 50 | 129 / 70 |

**無線速度不能直接比較**:測 NSS 版時手機訊號明顯更強。可靠的差別是 CPU 佔用。

## 編譯

需要 Linux 編譯環境，相依套件和 ImmortalWrt 官方要求相同。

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

NSS 腳本會改寫 `feeds.conf` 和 `.config`,打上 NSS 修補後編譯。

產物在 `bin/targets/qualcommax/ipq50xx/`:

- `*-initramfs-uImage.itb`:記憶體開機用
- `*-squashfs-factory.ubi`:在客製 U-Boot 網頁裡首次刷入用
- `*-squashfs-sysupgrade.bin`:在系統裡升級用

關於編譯設定:

- 開了 `CONFIG_ALL_KMODS`,會把全部核心模組都編出來，耗時很長。只想要韌體映像的話，刪掉這一行。
- 有幾個選用模組編譯不過，所以要加 `IGNORE_ERRORS=m` 跳過。
- `CONFIG_KMODS_REPO` 指向作者發布的核心模組來源。只有核心 vermagic 完全一致的韌體才能裝那裡的模組(普通版 `f0ff71b4…`,NSS 版 `936e3872…`)。自己編的韌體 vermagic 一般不同，請刪掉這一行，或改成你自己的來源。發布腳本是 [scripts/publish-kmods.sh](scripts/publish-kmods.sh)。

當時編譯用的 feeds 版本:

| feed | 提交 |
| --- | --- |
| packages | `84bd86384928` |
| luci | `d6167ea0645c` |
| routing | `cc66db23430a` |
| telephony | `2618106d5846` |

## 預設設定

- 管理位址 `192.168.1.1`,使用者 `root`,無密碼
- 主機名 `Yongwrt`
- Wi-Fi 預設沒有密碼，刷完請先設定

## 授權

和 OpenWrt / ImmortalWrt 一樣，以 GPL-2.0 發布，見 [COPYING](COPYING)。
