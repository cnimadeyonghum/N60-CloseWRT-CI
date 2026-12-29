# 磊科 N60 精简固件（CloseWRT-CI）

基于 [VIKINGYFY/CloseWRT-CI](https://github.com/VIKINGYFY/CloseWRT-CI) 改的单机型云编译仓库。

- 机型：**netcore,n60**（磊科 N60，MT7986A + MT7976，256M 内存 / 128M NAND，无 USB）
- 源码：`chasey-dev/immortalwrt-mt798x-rebase` 分支 `25.12`（MTK SDK 闭源驱动）
- 无线：闭源 `mt_wifi` + WARP v2（高功率，非开源 mac80211）
- 加速：`kmod-mediatek_hnat` + `luci-app-turboacc-mtk`（硬件 NAT 转发）
- 后台：http://192.168.10.1 ，密码为空
- WiFi：`N60-2.4G` / `N60-5G`，密码 `12345678`

## 插件取舍

保留（原版 GENERAL.txt 的闭源全家桶 + 少量轻量件）：

`luci-app-mtwifi-cfg`、`luci-app-turboacc-mtk`、`luci-app-eqos-mtk`、`luci-app-upnp`、
`luci-app-autoreboot`、`luci-app-ttyd`、`luci-app-cpufreq`、`luci-theme-vantage`

去掉（吃内存的大件）：

| 插件 | 原因 |
| --- | --- |
| luci-app-homeproxy（sing-box） | 常驻几十兆内存 |
| luci-app-samba4 | smbd 常驻 |
| luci-app-diskmanager / natmapt / gecoosac / wolultra | 本机用不上 |

需要临时加插件时，在 Actions 页面手动 Run workflow，`PACKAGE` 里填 `CONFIG_PACKAGE_xxx=y`（多个用换行分隔）即可，不用改仓库。

## 目录

- `Config/N60.txt`：机型与平台（只选 netcore_n60）
- `Config/GENERAL.txt`：官方通用配置，含闭源无线 / HNAT 必需项，**勿改**
- `Config/PRIVATE.txt`：本机型做减法 + 无线参数钉死，所有改动写这里
- `.github/workflows/N60.yml`：触发入口（push 或手动）
- `.github/workflows/WRT-CORE.yml`：官方编译核心

## 刷完没有 WiFi 怎么查

1. `lsmod | grep -E "mt_wifi|mt_ap|warp"` —— 三个模块都应该在
2. `dmesg | grep -iE "mt_wifi|eeprom|warp"` —— 看 EEPROM / RAM code 有没有 load 成功
3. `cat /etc/config/wireless` —— 是否生成了 radio0 / radio1
4. 首次启动没生成配置时执行 `wifi config && wifi reload`，或直接重启一次
5. 还不行：`/etc/init.d/mtwifi restart`，再看一眼 dmesg

N60 刷完没无线基本是这三种原因：

- **刷错机型**：N60 和 N60 Pro 的 EEPROM / PA 不匹配，固件互刷必没无线
- **factory 分区被覆盖**：偏移 `0x180000`、长度 `0x200000` 的 `Factory` 分区存着校准数据，被覆盖就只能拿备份的 factory.bin 恢复
- **只刷了 sysupgrade.itb**：从原厂固件第一次刷入需要配套 U-Boot（本仓库一并产出 preloader.bin / bl31-uboot.fip）

## 刷机提示

构建产物在 Releases 里：

- `*netcore_n60*squashfs-sysupgrade.itb`：系统固件，LuCI 里直接升级，或 `sysupgrade -n` 刷入
- `preloader.bin`、`bl31-uboot.fip`：U-Boot 全套，只救砖 / 换 U-Boot 时用，刷错必砖
