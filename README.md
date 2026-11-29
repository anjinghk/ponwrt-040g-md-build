# PonWrt 固件编译配置（XG-040G-MD + HG5382A）

主线：[pbs05/ponwrt](https://github.com/pbs05/ponwrt)（基于 ImmortalWrt，Airoha AN7581/AN7583 PON 设备，包管理器为 **apk**）。

同一套配置编译**两台机型**，各自发布独立 Release。两台**底层均用 pbs05/ponwrt 上游原样**（机型定义 / DTS / 分区 / 引导全部照上游），**上层注入同样的定制**（简体中文 / Vantage / 插件清单 / `192.168.100.1` / 北京时间）：

| 机型 | 平台 | 闪存 | profile | DEVICE 环境变量 | Release tag |
|---|---|---|---|---|---|
| **Nokia XG-040G-MD** | AN7581 | SkyHigh SPI NAND | `nokia_xg-040g-md-ubi` | `nokia_xg-040g-md-ubi`（默认） | `firmware-rN` |
| **FiberHome HG5382A** | AN7581 | 并行 NAND | `fiberhome_hg5382a` | `fiberhome_hg5382a` | `hg5382a-rN` |

两台均：管理地址 **192.168.100.1**、界面 **简体中文**、默认主题 **Vantage**、时区 **Asia/Shanghai**、插件清单（UPnP / ttyd / WOL / omcproxy / iStore）。
**r31 起为"重新来版"**：固件 = **pbs05/ponwrt 上游原样 + 固定插件清单 + 默认主题与时区**，不含 airoha-npu、autoreboot，不含任何内核补丁与性能调优；仅有的两个包级修复见第七节补2/附。HG5382A 刷机流程不同（见第七节）。华邦闪存批次可能导致免拆刷机后无法启动的风险已知晓，按此方式编译，不因此做额外改动。

> 切换机型只需设环境变量 `DEVICE`，其余配置、插件、主题全部共用。若你的机器是 AN7583 的 **XG-040G-MF**，请把 `configs/an7581.config` 换成 `configs/an7583.config`、`DEVICE` 换成 `nokia_xg-040g-mf-ubi`。

---

## 一、插件清单（r31 重新来版，严格按最终清单）

固件 = 上游原样 + **1 个主题 + 5 个应用**（`luci-app-package-manager` 为官方 config 默认自带，不占清单名额）：

| # | 插件 | 说明 | 来源 |
|---|---|---|---|
| 1 | `luci-theme-vantage` | 默认主题（含中文语言包） | 第三方 feed `anothaDev/luci-theme-vantage` |
| 2 | `luci-app-upnp` | 含两处上游 Bug 编译期修复（见七·补2） | ImmortalWrt `luci` feed |
| 3 | `luci-app-ttyd` | 含 libwebsockets 5.1 秒退修复（见七·补2 附） | ImmortalWrt `luci` feed |
| 4 | `luci-app-wol` | 网络唤醒（etherwake 本体） | ImmortalWrt `luci` feed |
| 5 | `luci-app-omcproxy` | IGMPv3/MLDv2 组播代理（IPTV 组播，自带 LuCI 界面） | PonWrt 主线 `luci` feed |
| 6 | `iStore`（`luci-app-store` 等 4 包） | 应用商店，源码编译集成（见七·补3） | `kenzok8/small-package` 只取 4 包 |

> **已移除**（r31）：`luci-app-airoha-npu`（NPU 状态面板，仅查看工具，不影响卸载本身）、`luci-app-autoreboot`（定时重启）；`feeds.addon` 同步删除 `naoki66/luci-app-airoha` 第三方源，只留 vantage 1 个第三方源。
>
> 其余应用（package-manager / upnp / ttyd / wol）在 PonWrt 自带的 `luci` 与 `packages` feed 里都有，**不需要另外加源**。

---

## 二、补齐的依赖

依赖来自各插件 Makefile 的 `LUCI_DEPENDS`，已全部写进 `config.addon`（`make defconfig` 本身也会自动选中）：

| 插件 | 运行期依赖 | 说明 |
|---|---|---|
| `luci-theme-vantage` | `luci-base` | 已有 |
| `luci-app-package-manager` | `luci-base`、`apk-openssl` | 已有（PonWrt 用 apk，不是 opkg） |
| `luci-app-upnp` | **`miniupnpd`、`rpcd-mod-ucode`** | upnp 本体必须装，否则页面开了不生效 |
| `luci-app-ttyd` | **`ttyd`** | Web 终端本体 |
| `luci-app-wol` | **`etherwake`** | 发送魔术包的本体，已补；官方默认关 |
| `luci-app-omcproxy` | **`omcproxy`** | 组播代理本体，已补；PonWrt 主线自带 |
| iStore | `curl`、`taskd`、`luci-lib-taskd`、`luci-lib-xterm`、`luci-compat` | 已补；`luci-app-store` 的 Makefile 依赖另行修正（见七·补3） |

另外 `rpcd`、`rpcd-mod-ucode`、`rpcd-mod-file` 等官方配置里已经带上了。

---

## 三、中文怎么保证

- 插件**全部有简体中文翻译**（`po/zh_Hans`），固件最终启用 9 个 `luci-i18n-*-zh-cn` 包：
  `base`、`firewall`、`package-manager`、`pon`（这 4 个官方 config 已带，故 `config.addon` 不重复写）＋
  `upnp`、`ttyd`、`vantage-theme`、`wol`、`omcproxy`（这 5 个由 `config.addon` 显式选中）。
- `CONFIG_LUCI_LANG_zh_Hans=y` 让 LuCI 构建系统生成中文语言包，官方 config 已开。
- 首次启动脚本 `zzzz-custom` 把 `luci.main.lang` 设为 `zh_cn`，并把默认主题设为 Vantage。
  若少数页面仍显示英文，到 **系统 → 系统 → 语言和界面** 选「简体中文」即可（个别新版本 LuCI 语言值写成 `zh-cn`，把脚本里 `zh_cn` 改成 `zh-cn` 即可）。

---

## 四、192.168.100.1 怎么改

三处一起改，保证首次开机、恢复出厂、failsafe 都是这个地址：

1. `.config`：`CONFIG_TARGET_PREINIT_IP` / `CONFIG_TARGET_PREINIT_BROADCAST`（`config.addon` 已含）；
2. `package/base-files/files/bin/config_generate` 里默认 LAN IP 与默认时区（`ipad=${ipaddr:-"…"}` → `192.168.100.1`；`GMT0` → `CST-8`、`UTC` → `Asia/Shanghai`，脚本自动替换，双保险）；
3. 注意官方 `config_generate` 对 LAN 用的是 **add_list**，运行时 `uci set` 会失败——所以 IP/时区全部在编译期改默认值，`zzzz-custom` 不再重复设置。

---

## 五、固件版本号（无 git hash）

主线默认编译出来是 `PonWrt SNAPSHOT r0-d9dd3a4 / LuCI Master (git-…)`。本配置把它固定成：

> **`PonWrt 2026.11 r1 / LuCI release`**

概览页其实是**两行版本号，分开管**：

- 「固件版本」行显示 `OPENWRT_RELEASE`（模板 `%D %V %C`，不含 `%R`）——**只靠 `.config` + `build.sh` 编译期替换就是干净的，不需要开机脚本**。固件文件名同步变成 `ponwrt-2026.11-r1-airoha-an7581-nokia_xg-040g-md-ubi-squashfs-sysupgrade.itb`。
- 「LuCI … (git-…)」行来自 **LuCI 包自己的** `version.uc`，`.config` 管不到——这才是开机脚本唯一要处理的版本号项。

| 位置 | 作用 |
|---|---|
| `config.addon` 的 `CONFIG_VERSIONOPT` 段 + `build.sh` 编译期 `sed` | `VERSION_NUMBER=2026.11`、`VERSION_CODE=r1` 决定「固件版本」行；`build.sh` 把 `openwrt_release` / `os-release` 模板的 `%R` 换成代号（无 git hash）；`VERSION_FILENAMES` / `VERSION_CODE_FILENAMES` 让文件名带版本 |
| `files/etc/uci-defaults/zzzz-custom` 第 4 段 | 首次开机覆盖 `/usr/share/ucode/luci/version.uc`，去掉概览页「LuCI … (git-…)」那行的 hash（这行 `.config` 管不到，且编译期用 `files/` overlay 覆盖会导致 base-files 编译失败，故放到运行时） |

**以后想改**：改 `config.addon` 的 `CONFIG_VERSION_NUMBER` / `CONFIG_VERSION_CODE`（例如 `2026.12` / `r2`）再重编译即可；开机脚本不存版本号变量，无需同步改。

> **⚠️ 不要在源码根目录写 `version` 文件**（早期版本这么做过，已撤销）。`scripts/getver.sh` 会优先读它并改写全局 `REVISION`，连带影响 base-files 的 stamp 与包版本计算，实测会导致 `package/base-files` 编译失败、整个固件编不出来。同理，也**不要用 `files/` overlay 覆盖 `/usr/share/ucode/luci/version.uc`**（编译期多出 `usr/` 目录会改变 base-files 的安装输入）；这两件事都改由首次开机脚本在运行时处理。
>
> 另两个坑：① `CONFIG_VERSION_CODE` **不能留空**，留空会回退成 git hash；② 打开 `VERSIONOPT` 后 `VERSION_DIST` 的 Kconfig 默认值是 `ImmortalWrt`，所以 `CONFIG_VERSION_DIST="PonWrt"` 必须显式写，否则固件名会变成 `immortalwrt-` 开头。
>
> 局限：uci-defaults 只在首次开机 / 恢复出厂执行一次。若以后用 sysupgrade「保留配置」升级，新固件里 `%R` 的 hash 会回来（页面主显示仍干净）；想继续干净就重刷不保留配置，或 SSH 手动跑一遍那几行 sed。

---

## 六、使用方法

### 方式 A：一键脚本（推荐）

```bash
# 1. 装编译依赖（Ubuntu/Debian，官方推荐的一键脚本）
sudo bash -c 'bash <(curl -s https://build-scripts.immortalwrt.org/init_build_environment.sh)'

# 2. 拉源码
git clone https://github.com/pbs05/ponwrt.git
cd ponwrt

# 3. 把本文件夹整个放到源码根目录，执行
#    （假设本文件夹在 /workspace/ponwrt-040g-md）
cp -r /workspace/ponwrt-040g-md ./
chmod +x ponwrt-040g-md/build.sh
./ponwrt-040g-md/build.sh          # 想看详细日志用：V=s ./ponwrt-040g-md/build.sh
```

脚本依次完成：写 `feeds.conf` → `feeds update/install -a` → 写 `files/` → 基于 `configs/an7581.config` 生成 `.config`（并关掉其它机型，只编 XG-040G-MD）→ `make defconfig` → `make download` → `make -j$(nproc)`。

产物在 `bin/targets/airoha/an7581/`，浏览器打开 `http://192.168.100.1`，默认密码为空。

### 方式 B：手动 / 自建云编译

```bash
cat /workspace/ponwrt-040g-md/feeds.addon  >> feeds.conf      # 若无 feeds.conf 先 cp feeds.conf.default feeds.conf
./scripts/feeds update -a && ./scripts/feeds install -a
cp configs/an7581.config .config
cat /workspace/ponwrt-040g-md/config.addon >> .config
cp -r /workspace/ponwrt-040g-md/files ./                      # 首次启动脚本
# 再用 python/sed 改 config_generate 里的 192.168.1.1 -> 192.168.100.1
make defconfig && make -j$(nproc) download && make -j$(nproc)
```

> `.config` 里若有同名符号重复，手动方式请用 `config.addon` 里的值覆盖原值，或先删旧行再追加（一键脚本已自动处理）。

### 方式 C：GitHub Actions 云编译（已搭好）

仓库：**https://github.com/anjinghk/ponwrt-040g-md-build**
运行状态：**https://github.com/anjinghk/ponwrt-040g-md-build/actions**

- 公开仓库、Ubuntu 24.04 runner，单个 job 上限 **6 小时**，`JOBS=2`（2 核 / 7GB 内存，避免 OOM）。
- **两个独立 workflow**：`build.yml`（XG-040G-MD，tag `firmware-rN`）与 `build-hg5382a.yml`（HG5382A，tag `hg5382a-rN`）。并发组各自独立，互不取消。
- 修改 `config.addon` / `feeds.addon` / `files/` / `build.sh` / `patches/` 再 push 会**同时触发两台编译**；也可在 Actions 页单独点某台的 **Run workflow** 手动重跑。
- 编译流程：释放磁盘 → 装 76 个编译依赖 → 浅克隆 `pbs05/ponwrt` → 运行 `build.sh`（feeds / config / iStore / ttyd 补丁 / UPnP 双修复 / defconfig / download / make）→ 收集固件 → 发布各自 Release。
- 成功后**每台的 Release** 里下载对应固件（`*-squashfs-sysupgrade.itb` 升级、`*-initramfs-recovery.itb` 救砖）；Artifacts 分别为 `ponwrt-xg-040g-md-firmware` / `ponwrt-hg5382a-firmware`（保留 30 天）。
- 失败时直接看 Actions 网页日志，常见失败点：feeds 拉取超时、磁盘不足、上游源码快照变动、Vantage 主题与 SNAPSHOT 不兼容、关键包未被 defconfig 选中。
- **仓库里没有任何密钥**：workflow 使用 GitHub 自动注入的 `GITHUB_TOKEN`，推送用的 PAT 只存在于本地，不会写进仓库、日志或产物。

> 云编译通常要 1.5~3 小时/台，也可能因上游变动失败而需要看日志迭代。刷机前请核对固件机型（`nokia_xg-040g-md-ubi` 或 `fiberhome_hg5382a`），两台引导不通用。

---

## 七、需要留意的风险

> **HG5382A 刷机请以 pbs05/ponwrt 上游定义为准**：上游 profile 为 `fiberhome_hg5382a`，DTS `an7581-fiberhome-hg5382a.dts`，并行 NAND 8bit（DTSI `an7581-fiberhome-ubi-parts.dtsi`）。分区：前 128KiB 为 `bl2`，其余为一个 UBI 分区，内含 `fip` / `ubootenv` / `ubootenv2` / `factory` / `fit` 五个卷，rootfs 在 `fit` 卷（fitblk），升级包 `sysupgrade.itb`。2.5G LAN1 用 MaxLinear GPY211，光模块为 FiberHome BOSA。校准/MAC/PON SN 存于 `factory` 卷。上游官方刷机工具：引导 [AN758x U-Boot](https://github.com/pbs05/uboot-an758x)（HG5382A 是正式 target `hg5382a` / Parallel NAND，带中英文 Web 恢复页：上电约 1 秒后按住 Reset 进入，浏览器开 `http://192.168.0.1/`）+ 转 UBI 布局 [AN758x-Stock2UBI](https://github.com/pbs05/an758x-stock2ubi) + 校准转换 [FiberHome Factory](https://github.com/pbs05/fiberhome-factory)。**这些以源码为准，不要照搬 MD 的免拆流程**（两台引导不通用）。

> **⚠️ HG5382A 华邦闪存批次（重要，issue #21 实测）**：部分 HG5382A 用 Winbond **W29N02KVSIAF** 256MB 并行 NAND。原厂整片按 **8bit BCH** 编码；`uboot-an758x` v2026.07-3 起按 ONFI 标称改成 **4bit**，Stock2UBI 免拆写入的 BL2/FIP 是原厂内核写的 8bit 数据，通用 BL2 按 4bit 解码 → 大量 ECC 不可纠正、找不到 fip 卷 → **黑灯变砖**。到手先 telnet `dmesg | grep -i nand` 查闪存；华邦批次需用 xe5700 的 [uboot-an758x-winbond](https://github.com/xe5700/uboot-an758x-winbond) 临时 8bit 引导过渡再刷回官方；已黑灯只能拆机 TTL + XMODEM 救砖（主板 TX/RX 未标注，参考 [issue #21](https://github.com/pbs05/uboot-an758x/issues/21)）。普通批次按常规 uboot 流程即可。

1. **Vantage 兼容性**：官方标注支持 OpenWrt **25.12 / 24.10**，`Snapshots` 为「Untested」。PonWrt 是 ImmortalWrt master 的 SNAPSHOT（内核 6.18），能编译但没经过官方验证。若刷好后主题白屏，SSH 里执行
   `uci set luci.main.mediaurlbase=/luci-static/bootstrap; uci commit luci` 换回默认主题，或去掉 `CONFIG_PACKAGE_luci-theme-vantage` 重编。
2. **NPU 状态页（r31 起未装）**：`luci-app-airoha-npu` 已按清单移除，固件里没有 NPU/PPE 状态面板（只是查看工具，不影响 NPU/卸载硬件本身）。需要时加 `CONFIG_PACKAGE_luci-app-airoha-npu=y` 并在 `feeds.addon` 恢复 `naoki66/luci-app-airoha` 源重编（git 历史 r30 及之前有完整配置）。
3. **`luci-app-vantage`（仪表盘）没装**：你只要了主题，主题可独立工作。若想要 dashboard，额外加
   `CONFIG_PACKAGE_luci-app-vantage=y` + `CONFIG_PACKAGE_luci-i18n-vantage-zh-cn=y`，并装上 `umdns`（可选，用于客户端名称）。
4. **刷机风险**：PonWrt 官方强调，刷写或修改 PON 参数可能导致无法注册光网络、丢失原厂校准/身份数据。刷前务必**完整备份原厂固件与校准分区**，并确认操作符合当地运营商规定。
5. `feeds update -a` 需要能访问 GitHub；国内网络建议先配好代理或镜像，否则容易超时中断。

---

## 七·补、网络唤醒用法（本次追加）

> IPTV 插件（原「服务 → IPTV」页面）已移除：其二层桥方案在联通 3300/4075 环境会出现机顶盒认证卡顿，实际 IPTV 改用独立脚本方案（组播口关 MAC 学习 + 静态钉网关 MAC），不在本固件插件清单内。

### 网络唤醒（WOL）

LuCI「服务 → 网络唤醒」，添加设备填名称 + MAC 地址，接口选 `br-lan`，点唤醒即发送魔术包。前提是**被唤醒设备**的网卡/BIOS 已开启 WoL、关机后网卡仍供电；路由器与它在同一二层网络。桥梁由 `etherwake` 提供。

---

## 七·补2、luci-app-upnp 两处上游 Bug 的编译期修复

`build.sh` 的 `[3.5/7]` 步对 feeds 源码做精准行级替换（改不到的会告警，便于发现版本差异）：

1. **活动端口映射列表空白**：miniupnpd 2.3.11 起在 nft DNAT 规则插入 `counter packets N bytes N`，2022 年写死的正则要求 `dport` 后紧跟 `dnat`，导致列表空白（上游 [issue #9214](https://github.com/openwrt/luci/issues/9214)，PR #9200/#9269 至今未合并）。修复：`luci.upnp` 正则的 `dport ([0-9]+)` 与 `dnat` 之间加 `.*`，兼容有/无 counter。
2. **description 存储型 XSS**：`upnp.js` 的 `s.render` 首次渲染把 `rule.descr` 裸字符串交给 `innerHTML`（CVE-2026-61875 漏补，[issue #9203](https://github.com/openwrt/luci/issues/9203)）。修复：该处改为 `'%h'.format(rule.descr)`；`poll_status` 那处上游已修，不动。

### 附：luci-app-ttyd 网页终端秒退修复（r31 起恢复，编入固件）

> **版本轨迹**：r20~r29 内置此修复 → r30 纯净版曾移除 → r31 按最终清单恢复。

`luci-app-ttyd` 用的 `ttyd 1.7.7` 搭配 PonWrt 的 `libwebsockets 5.1.0` 时，日志出现 `Listening on port: 7681` 后立刻 `lws_context_destroy` 秒退。原因是 1.7.7 的 `main()` 用 `lws_service(context, 0)` 驱动事件循环，而 lws 5.1 改用 foreign event loop 后该调用立即返回、context 随之销毁。修复：把 `lws_service(context, 0)` 改为 `uv_run(server->loop, UV_RUN_DEFAULT)`，与 ttyd 上游 [commit fddd638](https://github.com/tsl0922/ttyd/commit/fddd63815631223a794f3474869d5685362d5017) 及 Gentoo/FreeBSD 的同款修复一致。

实现：`patches/pkg/ttyd/200-fix-libwebsockets-5.1.patch`，`build.sh` 的 `[2.1/7]` 步放入 ttyd 包的 `patches/` 目录（dry-run 验证补丁上下文后注入，版本漂移会告警），由 build system 在源码 prepare 阶段自动应用。

---

## 七·补3、iStore 应用商店（源码编译集成）

iStore（`luci-app-store`）**从源码编译进固件**，开机即用、无需联网安装：

- `build.sh` 的 `[2.5/7]` 步浅克隆 `kenzok8/small-package`，**只取 4 个包**：`luci-app-store`（本体）、`luci-lib-taskd`、`luci-lib-xterm`、`taskd`（依赖），不引入该仓库里几百个无关包。
- 修正 `luci-app-store/Makefile`：把 `LUCI_DEPENDS` 改为仅 `+luci-lib-taskd`、删除 `LUCI_EXTRA_DEPENDS`（原依赖 `libuci-lua`/`mount-utils` 在 PonWrt 精简树里没有，会导致 defconfig 静默剔除本体）。运行期真正需要的 `curl`/`taskd`/`luci-compat` 由 `config.addon` 显式选中。
- `build.sh` 有**硬校验**：`luci-app-store`/`miniupnpd-nftables`/`curl` 等关键包任一未被 defconfig 选中就立即中止，避免白编数小时后才发现没装全。

> 参考了 `zk6685/zk-vikingowrt` 的做法：只拷贝 iStore 相关的 4 个包，不把 small-package 的其他应用编进来。

---

## 七·补4、版本说明（r31：重新来版）

**r31 起固件 = pbs05/ponwrt 上游原样 + 固定插件清单 + 默认主题/时区**，不含任何内核补丁与网络栈调优。历史演进：

- **r23**：撤回照搬 `wuziwei/ponwrt-ZN504-HG5585F` 的性能调优（FullCone 982-985、BBR、MSS 钳制、NOTRACK、sysctl 等 14 项）。其中 `fullcone=2` 实测破坏 masquerade 导致 **IPv4 完全无法上网**，基础联网稳定优先于 NAT1 等增益。
- **r25~r27**：加回 pbs05 上游 PR 体系的 bug 修复补丁（931 PPE WAN 卸载 / 932 网桥 FDB 下行卸载 / 947×2 QDMA SRAM 拥塞阈值 / 941×2 NPU sysfs 诊断 / 951×2 桥接 TTL 保持）并打开 `flow_offloading=1` + `flow_offloading_hw=1`。
- **r28~r29**：IPTV 组播 CPU 优化（NOTRACK + br-iptv 显式关 snooping）。
- **r30**：按用户决定**全部移除**内核补丁与调优（含 ttyd 补丁）。
- **r31（当前）**：按最终清单**重新来版**——插件精简为 1 主题 + 5 应用（去掉 airoha-npu、autoreboot，并从 feeds.addon 删掉 airoha 第三方源），恢复 ttyd 秒退修复。网络栈行为完全跟随上游默认。

### r30/r31 保持移除的项与影响

| 保持移除项 | 影响 |
|---|---|
| 931 / 932 + flow_offloading 开关 | **WAN PPE/NPU 硬件卸载失效**（上游默认不开 flowtable 硬件卸载，且无缺陷修复），NAT 行为仍是标准 masquerade |
| 941×2 / 947×2 / 951×2 | QDMA 突发尾丢包；桥接 fastpath TTL 递减（NPU 面板本身也随 airoha-npu 移除） |
| SkyHigh 闪存补丁 | Winbond/华邦批次无影响；SkyHigh S35ML 批次如出现伪位翻转需找回（git 历史 r29） |
| 组播 NOTRACK + 关 snooping 热插拔 | IPTV 播放时 CPU 占用略升（组播重新过 conntrack）；IPTV 功能本身不受影响（VLAN 过滤、omcproxy 是设备侧配置，snooping 上游默认即关闭） |
| uhttpd max_requests=16 | LuCI 高频操作时可能略卡（上游默认 max_requests=3） |

> 历史补丁文件均可从本仓库 git 历史（r30 及之前的 commit）找回。r31 编入的包级修复仅有：UPnP counter 正则 + XSS 双修复（`build.sh [3.5/7]`，修上游 LuCI 未合并 bug）、ttyd libwebsockets 5.1 秒退修复（`build.sh [2.1/7]` + 补丁文件）；另有 iStore 源码集成、ccache（仅加快重编）。DHCP force 亦早已于 r24 移除。

## 七·补5、软件源白名单（固件里不出现"莫名其妙的源"）

固件 `/etc/apk/repositories.d/` 的在线源由上游 `include/feeds.mk` 的 `FeedSourcesAppendAPK` 生成：**只有 `CONFIG_FEED_xxx=y` 的 feed 才会写入源行**（`m` 注释、`n` 完全不写）。据此 `build.sh` 有两道闸门：

1. **`[4.5/7]` 白名单设置**（defconfig 之前）：动态读取 `feeds.conf`，凡不在标准源清单（`packages / luci / routing / telephony`，另有 `targets`/`base` 由内核与 `PER_FEED_REPO` 自动带）里的 feed——包括第三方 vantage 和上游自带的 `video`/`pon_drivers`/`pon_userspace`（这三者在官方下载站根本没有对应目录，属于典型"莫名其妙的源"）——一律写 `CONFIG_FEED_xxx=n`。
2. **defconfig 之后硬终检**：逐条检查 `.config` 中 `CONFIG_FEED_*`，任何非标准 feed 若仍为 `y`/`m`（说明被后续流程覆盖），**立即中止编译**而不是带病出固件。

已验证不受影响的项：第三方 feed 只用于**编译期取源码**，包能否编入固件由 `CONFIG_PACKAGE_*` 决定，与在线源开关无关（r27~r30 云编译均实证）；iStore 本体不安装任何源文件（conffiles 仅 `/etc/config/istore`），装插件走的是系统标准源 + iStore 自己的内部镜像，不改你的软件源列表。

## 八、文件清单

| 文件 | 用途 |
|---|---|
| `build.sh` | 一键编译脚本（`DEVICE` 切机型；feeds / config / iStore / ttyd 补丁 / UPnP 双修复 / defconfig / download / make；**无任何内核补丁与调优**） |
| `feeds.addon` | 1 行第三方 feed（vantage） |
| `config.addon` | 追加到 `.config` 的完整符号（插件、依赖、中文、IP、版本号、ccache） |
| `patches/pkg/ttyd/200-fix-libwebsockets-5.1.patch` | ttyd 秒退修复（build.sh 注入 ttyd 包 patches/） |
| `files/etc/uci-defaults/zzzz-custom` | 首次开机设置（中文 / Vantage 主题 / 去 git hash，仅界面个人化） |
| `.github/workflows/build.yml` | XG-040G-MD 云编译 workflow（tag `firmware-rN`，含 ccache/失败兜底） |
| `.github/workflows/build-hg5382a.yml` | HG5382A 云编译 workflow（tag `hg5382a-rN`） |
| `push.py` | 通过 GitHub Data API 把上述文件推送到编译仓库（含已删除路径的幂等清理） |

> 历史文件（931/932/941/947/951/SkyHigh 补丁、NOTRACK、热插拔脚本）已随 r30 移除，可从 git 历史 r29 找回。`version.uc` 编译期 overlay 早已删除，改由 `zzzz-custom` 首次开机时生成，避免触发 `package/base-files` 编译失败。iStore 已从旧的「运行时安装」改为源码编译集成。
