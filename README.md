# ImmortalWrt-ARMv8-MultiDevice

> 找固件直接看 **[固件索引 RELEASES.md](RELEASES.md)**：按设备列出最新版本与下载直链，不用在 Releases 页翻页。

基于 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) 的 **4 款 ARMv8（aarch64）设备**固件云编译仓库，通过 GitHub Actions 自动编译，产物自动发布到 Releases。

本仓由 `2286927/ImmortalWrt-MultiDevice` 拆分而来（迁移自该仓），只承载这 4 款设备；**两仓 Actions、Secrets、Releases 与缓存互不影响**，可独立运行、独立停用。

## 支持设备

| 设备 | 平台 / 目标架构 | 版本线 | 默认 LAN IP | 主机名 | 说明 |
|---|---|---|---|---|---|
| Globitel BT-R320 | MediaTek MT7981（Filogic 820）/ `aarch64_cortex-a53` | 25.12 | 172.16.0.1 | Globitel-BT-R320 | eMMC，千兆 |
| CMCC RAX3000M | MediaTek MT7981B（Filogic 820）/ `aarch64_cortex-a53` | 25.12 / 24.10（历史线） | 172.16.7.1 | CMCC-RAX3000M | eMMC 版 |
| OCTOPUS | AMLogic S912（ARMv8）/ `aarch64_generic` | 25.12 / 24.10（历史线） | 172.16.7.1 | Octopus | 单网口定制 |
| R68S | Rockchip RK3568 / `aarch64_generic` | 25.12 / 24.10（历史线） | 172.16.1.1 | R68S | 双 2.5G 网口 |

版本线状态：

- **25.12（4 条，活跃）**：`globitel-bt-r320`、`octopus`、`r68s`、`rax3000m`。软件包管理为 APK（不再使用 opkg）。
- **24.10（3 条，历史线）**：`octopus`、`r68s`、`rax3000m`——从源仓迁移而来，**沿用源仓的 disabled 状态**（`disabled_manually`），仅供查阅/必要时手动启用，日常构建走 25.12 四条线。

## 编译线一览

| 工作流 | 设备 | 版本线 | 定时（UTC） |
|---|---|---|---|
| `ImmortalWrt-25.12-globitel-bt-r320.yml` | Globitel BT-R320 | 25.12 | 周一/周四 00:10 |
| `ImmortalWrt-25.12-rax3000m.yml` | CMCC RAX3000M | 25.12 | 周一/周四 13:40 |
| `ImmortalWrt-25.12-octopus.yml` | OCTOPUS | 25.12 | 周一/周四 04:40 |
| `ImmortalWrt-25.12-r68s.yml` | R68S | 25.12 | 周一/周四 09:10 |
| `ImmortalWrt-24.10-*`（3 条，已禁用） | OCTOPUS / R68S / CMCC RAX3000M | 24.10 | — |

> 4 条 25.12 线按 **4h30m 错峰**（UTC 00:10 → 04:40 → 09:10 → 13:40 / 北京时间 08:10 → 12:40 → 17:10 → 21:40）：同 ccache / toolchain 组的设备（BT-R320+RAX3000M、OCTOPUS+R68S）与全仓共享的 `dl/` 不再并发冷启动或互相覆盖缓存，后序线可直接复用前序线刚保存的暖缓存。

另有两条轻量运维工作流：`prune-artifacts.yml`（清理历史 Actions 产物）、`prune-releases.yml`（每周清理历史 Release 并刷新 [RELEASES.md](RELEASES.md)）。

## 使用方法

1. **编译**：Fork 本仓库后，在 Actions 中选择对应设备的 workflow 手动触发（`workflow_dispatch`，可临时覆盖 `config_file` 等输入）；各线已内置每周定时编译（cron，见上表），无源码变更时自动跳过以避免空跑。
2. **下载**：编译完成后到 Releases（或 [RELEASES.md](RELEASES.md)）下载资产：
   - `*-squashfs-*.bin` / `*-sysupgrade.bin`：标准刷机/升级包
   - `*-rootfs.tar.gz`：根文件系统包
   - `*-sysupgrade.itb`（BT-R320）：FIT 格式刷机/升级包；救援镜像实际命名为 `globitel-bt-r320_<rev>_<ts>_initramfs-recovery.itb`（实测如 `globitel-bt-r320_r8ad73ba681c_202612272345_initramfs-recovery.itb`）
   - `globitel_bt-r320-gpt.bin` / `globitel_bt-r320-bl31-uboot.fip` / `globitel_bt-r320-preloader.bin`（BT-R320）：底层引导文件，仅首刷与救援使用
   - `config.txt`：该次编译的完整配置快照
   - 产物命名规则：`<DEVICE_MODEL>_<FIRMWARE_VERSION>_<YYYYMMDDHHMM>_<类型>.<扩展名>`（如 `r68s_..._20261226_1030_...`）；Release tag 形如 `<DEVICE_MODEL>-ImmortalWrt-<版本线>-<版本戳>-<YYYYMMDDHHMMSS>`。
3. **刷机**：常规设备在 U-Boot/Breed 或系统内 sysupgrade 刷入。BT-R320 首刷流程特殊——先在原厂系统内写入 GPT 分区表与 OpenWrt U-Boot，再经 U-Boot 恢复模式从 PC（静态 `192.168.1.254`，跑 TFTP 服务器如 Tftpd64）自动拉取救援镜像进入临时系统，刷入正式固件。

## 构建缓存（分组共享，控制在仓库 10 GB 上限内）

四款设备均为 aarch64，缓存全部走 GitHub Actions 自带的 `actions/cache`（单仓 10 GB 免费额度，不引入任何付费或第三方服务）。缓存只是加速手段：未命中或被淘汰只影响**耗时**，不影响产物内容。

| 缓存 | 作用范围 | 键 | 内容 |
|---|---|---|---|
| `dl/` 源码包 | 全仓共享 | `dl-<分支>-<年月>` | 上游源码包 tarball |
| toolchain | 按 target 各自独立 | `tc-<分支>-<target>-<哈希>` | `staging_dir/{host,hostcc,toolchain-*}` 安装产物 + `build_dir/host` 的 stamp 文件 |
| ccache | 按 ABI 分组 | `...-ccache-aarch64_cortex-a53` / `...-ccache-aarch64_generic` | 编译对象缓存 |

- **Post 缓存归档仍落 root 盘 → 用 `temp-reserve-mb: 3072` 保底**：`actions/cache` 的 `cache.tzst` 实测写在 `/home/runner/work/_temp`（root 盘；job env 覆盖 `RUNNER_TEMP` 对 action 运行时不生效）。本 runner 的 `/mnt` 与 `/` 同属根文件系统，`maximize-build-space` 依次创建 `/pv.img`（按 `root-reserve-mb`）与 `/mnt/tmp-pv.img`（按 `temp-reserve-mb`），后者会把前者预留的空间几乎吃光——实测 `root-reserve-mb` 取 512 / 6144 / 10240 时 action 结束时 `/` 都只剩约 100 MB，故单靠 `root-reserve-mb` 无效。真正决定归档期余量的是 `temp-reserve-mb`（四条 25.12 线均设 **3072** ≈ 3 GB）加上后续「清理磁盘空间」释放预装软件（约 3.5 GB）≈ **6.5 GB**；`root-reserve-mb` 保持原值（Globitel BT-R320 / OCTOPUS / RAX3000M 为 6144，R68S 为 10240）。`buildlv` 约 **100–102 GB**（随 runner 初始可用浮动，实测 101.9–102.2 GiB；`temp-reserve` 每 +1 GB 约少 1 GB），R68S 实测峰值占用约 67 GB、仍余 ≥ 30 GB。`.runner-temp` / `TMPDIR` 只影响普通命令与 checkout 的临时文件（落到工作盘），不改变 `actions/cache` 的归档路径。
- **toolchain 缓存只留必要内容**：`staging_dir/{host,hostcc,toolchain-*}` 安装产物 + `build_dir/host` 下**仅**保留 stamp（`.prepared*` / `.configured` / `.built`）。收官清理删除 `build_dir/target-*`、`build_dir/hostpkg`、`build_dir/toolchain-*`、`build_dir/log`、`tmp`、`logs`、`bin/targets/*/*/packages`，并删掉 `build_dir/host` 里所有非 stamp 普通文件与符号链接（LLVM/rust 构建目录即使裁掉 rustc 子目录后仍占约 12 GB），否则缓存既超预算又上传极慢。
- **ccache 分组**：`aarch64_cortex-a53` = Globitel BT-R320 + CMCC RAX3000M；`aarch64_generic` = R68S + OCTOPUS。数据目录统一 `${{ github.workspace }}/ccache`（**工作盘**，`CONFIG_CCACHE_DIR` 同步，不再占 root，约省 1 GB）。注意：设置 `CCACHE_DIR` 后 ccache **只读 `$CCACHE_DIR/ccache.conf`**、不再读 `~/.config/ccache/ccache.conf`（实测曾整轮跑在默认 5.0 GiB 上限、`compiler_check` 回退 mtime），因此两个位置的 `ccache.conf` 都写入 `max_size = 1G` 与 `compiler_check = content`（按内容而非时间戳/路径校验，跨 runner 复用不会引入错误对象），并在「启用 ccache」步骤用 `ccache -p | grep -E "max_size|compiler_check"` 打印生效值自证。恢复用 `actions/cache/restore@v5`（只恢复、不自动保存）配合组基键，避免一次运行里同时出现 `<基键>` 与 `<基键>-<run_id>` 两份重复归档；保存仍由「保存 ccache 缓存」步骤完成。
- **rust host 纳入 toolchain 缓存**：rust 包（LLVM 从源码编译，单次约 67 分钟）是最大耗时项。toolchain 缓存键把 `openwrt/feeds/packages/lang/rust/**` 计入哈希，rust 包与补丁未变时直接命中并跳过重编；变更时自动换键重编。恢复放在「加载配置」（含 diy-part2 对 `rust/Makefile` 的 `sed -i`）之后；命中时先按 `.prepared*` → `.configured` → `.built`（逐级 `sleep 1`）重排 `build_dir/host` 全部 stamp 的 mtime，再单独重排 `build_dir/host/rustc-*`，最后统一 touch `staging_dir/host/stamp/*`（含 `.rust_installed`），使 `make` 判定这些 host 包已构建、已安装。
- **容量预算**：仍以单仓 10 GB 为上限目标（toolchain 3 个 target + `dl/` 约 2.4 GB + ccache 2 组各 1 GB）；缓存被淘汰或未命中只会让下次构建重新生成，不影响产物。

## 使用注意

### 默认地址与密码

| 设备 | 默认 LAN IP | 默认密码 |
|---|---|---|
| Globitel BT-R320 | 172.16.0.1 | 空（首次登录设置） |
| R68S | 172.16.1.1 | 空（首次登录设置） |
| OCTOPUS / CMCC RAX3000M | 172.16.7.1 | 空（首次登录设置） |

**首次登录后请立即设置并修改密码**，并注意暴露公网的安全风险（如 IPv6 直达、DDNS 场景建议收紧入站规则）。

### 值守式自动升级

各线固件内置 `autoupdate` 值守升级：每天 **04:40 自动检查** Releases 新版本并提示（`/etc/crontabs/root` 已写入），支持手动立即检查与一键应用。各线资产名前缀不同（如 BT-R320 25.12 为 `autoupdate-BT-R320-25.12`），命令一致。脚本与默认配置见 `scripts/common/autoupdate*.sh`、`scripts/common/autoupdate-maint.conf`（`REPO_OWNER` / `REPO_NAME` 已指向本仓）。

### Globitel BT-R320 刷机资源包（历史归档于源仓）

BT-R320 的离线刷机包与原厂备份仍存放于源仓 `2286927/ImmortalWrt-MultiDevice` 的永久 Release `BT-R320-stock-backup`（**历史资源，归档于源仓**），本仓不复制、不覆盖：

- [Globitel-BT-R320-flash-package.zip](https://github.com/2286927/ImmortalWrt-MultiDevice/releases/download/BT-R320-stock-backup/Globitel-BT-R320-flash-package.zip)（约 84 MB：教程 + 全部刷机文件 + Tftpd64 工具 + SSH 密钥三件套）
- [Globitel-BT-R320-stock-backup.zip](https://github.com/2286927/ImmortalWrt-MultiDevice/releases/download/BT-R320-stock-backup/Globitel-BT-R320-stock-backup.zip)（约 458 MB：原厂全分区备份，含 GPT/bl2/fip/factory/kernel/rootfs/userdata 七分区与 sha256 清单）

> 本仓的存量历史固件（迁移前构建产物）同样保留在源仓 Releases；本仓 Releases 从迁移后新构建开始累积。

## 目录结构

```
.github/workflows/   4 条 25.12 构建线 + 3 条 24.10 历史线 + prune-artifacts / prune-releases
config/              各设备/版本线的 ImmortalWrt .config，以及共享注入配置（openclash / wechatpush / keepalived / docker / rust_disable）
files/               直接进固件的原生文件（ddns-go、ttyd、uhttpd、https-persist 等）
scripts/25.12/       25.12 四条线共用的 diy-part1.sh / diy-part2.sh
scripts/24.10/       24.10 三条线共用的 diy-part1.sh / diy-part2.sh
scripts/common/      autoupdate / autoupdate-maint / package-sync / patch-luci-app-socat
```

## 相关链接

- 固件索引：[RELEASES.md](RELEASES.md)
- 源仓（其余设备与历史资源）：[2286927/ImmortalWrt-MultiDevice](https://github.com/2286927/ImmortalWrt-MultiDevice)
- 上游：[immortalwrt/immortalwrt](https://github.com/immortalwrt/immortalwrt)
