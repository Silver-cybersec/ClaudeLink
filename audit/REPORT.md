# ClaudeLink 只读审计

审计记录时间：2026-11-28 23:22 香港时间（Asia/Hong_Kong，UTC+8）。方法是阅读基准树中的源码、清单和工作流，并做只读网络查询。未运行仓库脚本、安装器或程序，未安装依赖，未编译，未修改本机网络或系统设置。未连接代理或订阅，未对真实目标做连通性测试。未使用 pstack。静态结论不能当成已运行通过，也不能当成可以部署。

## 仓卡

| 项 | 值 |
|---|---|
| 上游 | https://github.com/slobys/ClaudeLink |
| 运行仓 | https://github.com/Silver-cybersec/ClaudeLink （fork，只作运行仓；行号链接仍指向上游） |
| 默认分支 | `codex/desktop-launcher` |
| 基准 SHA | `dd9f001b43adac9166471073671ed1b2c217328c` |
| 提交时间 | 2026-11-25 17:26:06 香港时间 |
| 提交说明 | `docs: record disposable storage regression checks [skip ci]` |
| 仓库创建 | `created_at` 2026-11-11 16:20:31Z，即 2026-11-12 00:20:31 香港时间 |
| 许可证 | GPL-3.0（未做许可证深挖） |
| 树 | `git ls-tree -r -t` 199 条，其中文件 178 个 |
| 上游自述 | Claude Code 网络环境自动配置工具（Windows / macOS）：按预设准备代理/TUN、处理 IPv6 与时区、检查连接并启动，支持临时设置恢复 |
| HEAD | 上游与 fork 的该分支 HEAD 都是这一 SHA，差异为空 |
| 其他分支 | 无。两边都只有 `codex/desktop-launcher` |
| 标签 | `v1.5.3` 指向这一 SHA。另有更早标签，本次不审其源码 |

结论：这是一个在用户点击连接并完成系统授权之后，用内置 sing-box 1.14.4 改变本机出口，并按选项关闭部分 IPv6、修改系统时区的双平台启动器。安装器本身写入当前用户目录和 HKCU。IPv6 与时区有恢复日志，TUN 的路由和 DNS 劫持不在日志里。订阅允许 HTTP。在线更新清单的签名与源码中的公钥一致；安装包字节和“是否由本提交编译”未核实。已读代码不读取 Claude 凭据文件，也没有开发者自建遥测端点。高 0、中 4、低 3。

供应链：直接依赖与 sing-box 归档钉版本，归档哈希与上游 Release API 的 digest 一致；无 lockfile，发布二进制与本提交的编译对应未核实。八项结论在本文「供应链」章，查询记录在 `audit/supply-chain.md`。

## 概览与源

版本号在 `src/Launcher.App/Launcher.App.csproj` 第 11 行为 1.5.3。父提交 `adf46924a202b769a6ec36e283eb7c548b624158`（2026-11-25 17:19:04 香港时间）与本 SHA 的差别只有 `docs/VALIDATION.md` 增加了 9 行。

主要目录：`installer/`（当前用户安装器）、`src/Launcher.App`（Windows WPF）、`src/Launcher.Core`（节点与 sing-box 配置）、`src/Launcher.Bridge`（macOS 调用的 .NET 控制台）、`src/Launcher.Mac`（SwiftUI 与 root 宿主）、`scripts/`、`design/`、`docs/`、`.github/workflows`（三个工作流）、`vendor/`（许可证、内核清单、sing-box 1.14.4 源码 zip）。`vendor/sing-box.exe` 不在 git 树中。

启用模块：代码安全、架构、供应链与依赖（八项，7 拆为 7a/7b）、功能与使用（只读，未实测）、编译与部署要求（只读，未实测）。

未启用且未做：拓扑全表、部署方案与加固、性能、许可证深挖、私库留存。除用户已有的 fork 外，本次不新建仓库。

## 架构

结论：Windows 与 macOS 共用 C# 的节点解析和配置生成；真正改系统的是各自的提权宿主；订阅提供者和所选节点处在用户流量的信任边界上。

组件与数据：

- 安装器 `installer/Installer.cs` 把自包含启动器装到 `%LOCALAPPDATA%\Programs\ClaudeLink`，写开始菜单快捷方式和 `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\ClaudeLink`。卸载保留用户数据目录。
- Windows GUI `src/Launcher.App` 把设置写入 `%LOCALAPPDATA%\ClaudeNetworkLauncher\settings.dat`（当前用户 DPAPI）。连接时生成 sing-box JSON，必要时 `runas` 启动同一 EXE 的 `--engine-host`。
- 核心库 `src/Launcher.Core` 解析分享链接、Clash YAML、sing-box outbound JSON，并生成 mixed/TUN 配置。macOS 经 `src/Launcher.Bridge/Program.cs` 以 stdin JSON 调用同一套逻辑。
- macOS GUI 把设置加密后放在 `~/Library/Application Support/ClaudeLink/settings.dat`，密钥在登录钥匙串服务 `com.slobys.claudelink.settings`。TUN 会话的 root 状态在 `/private/var/db/ClaudeLink/Sessions/<uuid>`。
- 诊断：`SessionDiagnostics` 截断并脱敏内核日志；`NetworkServices` / `Launcher.Mac/Networking.swift` 做出口与 HTTP 检查。检查结果可落在会话目录的 `network-report.json`。

权限流：主进程清单是 `asInvoker`（`src/Launcher.App/app.manifest` 第 5 行）。只有 TUN、关闭 IPv6 或匹配时区时才提权（`EngineHost.cs` 第 197 行）。macOS 非 TUN 的进程代理以普通用户运行 sing-box；桌面模式强制 TUN（`Session.swift` 第 37 行）。安装器不提权（`Installer.cs` 第 356 行）。

信任边界：

1. 用户粘贴的节点和订阅 URL 决定流量出口。
2. 提权后的 sing-box 执行已经白名单过滤的出站，并在 TUN 下对非私网地址做 `auto_route` / `strict_route`。
3. 更新包必须来自 `slobys/ClaudeLink` 的版本化 Release URL，且清单签名必须对上源码里的公钥。
4. ipify、Cloudflare、ipwho.is、ipapi.co、ip.net.coffee 只接收检查流量，不接收仓库中的 Claude 令牌。

## 代码安全

结论：高 0，中 4，低 3。详见 `audit/findings.json`。下面先给范围，再按发现编号写。

提权与系统改动（F-01、F-02）：

- Windows 提权对象是完整的 `ClaudeNetworkLauncher.exe`，参数为 `--engine-host <guid>` 或 `--recover`（`ProcessTools.cs` 第 58–65 行，`App.xaml.cs` 第 44–46 行）。UAC 取消时错误码 1223 会中止本次连接（`MainWindow.xaml.cs` 第 222 行）。
- 提权进程可以：对当时 Up 的物理网卡关闭 `ms_tcpip6`（`WindowsEnvironment.cs` 第 14–36 行）；`tzutil /s` 改系统时区（第 48–60 行）；以同一完整性级别运行 sing-box。
- macOS 用 `/usr/bin/osascript` 执行 `do shell script … with administrator privileges`（`Session.swift` 第 12–14 行）。root 脚本创建 `/private/var/db/ClaudeLink`，复制宿主和 sing-box，核对 SHA-256，再 `nohup` 启动（第 58–65 行）。宿主要求 uid 0（`Host.swift` 第 66 行），用 `networksetup -setv6off` 与 `systemsetup -settimezone`。
- 未见计划任务、launchd plist、开机 Run 键、hosts 文件编辑、系统证书安装、WinINET 系统代理或 `networksetup -setwebproxy`。
- TUN 配置（`CoreConfigBuilder.cs` 第 27–58 行）：接口名 `ClaudeLink`（macOS 在 Bridge 中去掉该字段）、地址 `172.29.255.1/30` 与 `fdfe:dcba:9876::1/126`、`auto_route` 与 `strict_route`、DNS 劫持，最终解析走经代理的 `https://1.1.1.1/dns-query`，策略 `ipv4_only`。私网 IP 走 direct。混合入站只听 `127.0.0.1`。
- 恢复：IPv6 与时区在修改前写入 `environment.json` / `journal.json`。结束时 Windows `RestoreAsync`、macOS `restore`。时区仅当当前值仍等于本次设置值才回滚；否则日志可被标成已恢复。内核先收到 Ctrl+C 或 SIGTERM，约 4 秒后 `Kill` / `SIGKILL`（`ProcessTools.cs` 第 142–152 行，`Host.swift` 第 116 行）。路由和 DNS 劫持没有单独日志。未实测残留。

远程内容（F-03）：订阅允许 `http://` 与 `https://`（`NetworkServices.cs` 第 73–74 行，`Networking.swift` 第 8 行）。节点字段有白名单（`NodeImporter.cs` 第 365–392 行），`tls.insecure` 可被订阅带入（第 314 行附近）。`EngineHost` 拒绝直接采用下载的整份内核配置，会按端口重建（第 77–78 行）。没有把订阅正文交给 shell 的路径。

更新与安装（F-04）：清单签名、文件名、大小、SHA-256 见 `ReleaseUpdater.cs` 第 98–113 行与 `Updater.swift` 第 23–62 行。安装器再核对内嵌 payload 的逐文件 SHA-256（`Installer.cs` 第 184–188 行）。macOS 构建是 ad-hoc 签名（`build-macos.sh` 第 49、69 行）。公钥位置：`ReleaseUpdater.cs` 第 9 行与 `Updater.swift` 第 9 行。私钥位置仅文档记载，不在树内：`%LOCALAPPDATA%\ClaudeLinkRelease\signing-key.dat`（`scripts/sign-release.ps1` 第 7–8 行）。本次已核对 v1.5.3 三份清单签名通过；未重算安装包哈希。

数据与凭据（F-05、F-06）：

- 设置与会话请求用 DPAPI 或钥匙串加密。会话运行中的 `config.json` 含节点口令，正常停止会删（`EngineHost.cs` 第 161、272–276 行）。
- 检查请求的域名见 `NetworkServices.cs` 第 146–186 行。专用浏览器打开 `https://ip.net.coffee/claude/`（`BrowserPrivacy.cs` 第 9 行），注入的脚本只隐藏该页 IP 显示（`design/browser-privacy.js`）。
- Claude 启动只查找可执行文件并拉起进程：Windows CLI 在子进程设置 `HTTP_PROXY` / `HTTPS_PROXY` 并清空 `ALL_PROXY`（`ClaudeTerminal.cs` 第 49–51 行）；桌面端打开 `claude://code/new?folder=`（`ClaudeDesktop.cs` 第 61–64 行）；macOS CLI 额外设置 `ALL_PROXY`（`Launcher.swift` 第 15 行）。已读代码没有打开 `.claude`、凭据文件或 Anthropic token 文件。
- 本地监听：混合代理无认证；核对浏览器的远程调试在 `127.0.0.1`；测速 Clash API 带随机 Bearer（`NodeLatency.cs` 第 67 行）。未见 `0.0.0.0` 监听。
- 发行 EXE 带测试参数（F-07，`App.xaml.cs` 第 44–61 行）。
- 仓库内的“密钥”是更新公钥和测试夹具中的占位口令。未见云厂商或 Anthropic 的私密令牌。本文不抄录公钥或占位口令。

与地区相关的行为（如实描述）：新安装默认开启 TUN、自定义严格预检、临时关闭 IPv6、匹配时区、语言 `en-US`、浏览器自动且优先 Chrome（`Models.cs` 第 57–67 行，`PRODUCT.md`）。严格预检通过条件包含三个 IPv4 出口相同、国家代码 `US`、TUN 已开、IPv6 已关、时区匹配、登录页 HTTP 2xx/3xx（`NetworkServices.cs` 第 40 行，`Launcher.Mac/Models.swift` 第 57 行）。国家与时区来自 ipwho.is，缺失时用 ipapi.co。时区在检测到出口之后才改（`MainWindow.xaml.cs` 第 251–254 行）。专用浏览器对该进程关闭 QUIC，并设置 WebRTC 策略 `disable_non_proxied_udp`（`CheckBrowser.cs` 第 63–65 行）。界面文案写明 401 不表示账户已授权，严格预检是自定义预设。程序修改的是本机出口、本机时区和专用浏览器语言，不写入 Anthropic 账户资料。

命令执行：PowerShell 使用 `-EncodedCommand`，网卡 GUID 与时区 ID 在传入前检查；macOS 对插入 shell 的路径使用单引号转义。未发现订阅文本进入这些命令串。

## 功能与使用

结论：README 与使用指南中的主流程在源码里有对应实现；系统级恢复只覆盖已记录的 IPv6 与时区。以下全部未实测。

| 宣称 | 结论 | 位置 |
|---|---|---|
| 本地 mixed 代理或 TUN | 已实现 | `CoreConfigBuilder.cs` 第 23–33 行；默认端口 17890（`Models.cs` 第 57 行） |
| 临时关闭活动物理接口 IPv6 | 已实现（只覆盖当时 Up 的物理网卡或 active 的 en 服务） | `WindowsEnvironment.cs` 第 14 行；`Host.swift` 第 34–44、92–96 行 |
| 按出口时区改系统时区 | 已实现 | `MainWindow.xaml.cs` 第 251–254 行；`Host.swift` 第 106–112 行 |
| 结束时恢复 | 部分实现 | 见 F-01。界面有「断开」和恢复入口（`MainWindow.xaml.cs` 第 321–324 行；macOS `AppState.swift` 第 23、59 行） |
| 为 CLI 与专用核对浏览器设语言 | 已实现 | `ClaudeTerminal.cs` 第 51 行；`CheckBrowser.cs` 第 45–58 行。不改系统显示语言，也不改用户日常浏览器配置 |
| 检查出口、API、登录页、OAuth 域名 | 已实现 | `NetworkServices.cs` 第 146–204 行。不发送登录令牌 |
| 打开 Claude 桌面 Code 页或 CLI | 已实现 | `ClaudeDesktop.cs`、`ClaudeTerminal.cs`、`Launcher.swift` |
| 订阅下载、失败保留旧节点、流量条 | 已实现 | `NetworkServices.DownloadSubscriptionAsync`；`SubscriptionMerge`；`subscription-userinfo` |
| 地区筛选、搜索、双跳链式代理 | 已实现 | `ProxyChain.cs`；使用指南描述为两跳 |
| 一键测速，不改 IPv6/时区/TUN | 已实现 | 目标 `NodeLatency.cs` 第 24 行；测速配置无 TUN 入站，第 61–67 行 |
| 节点与订阅加密保存在本机 | 已实现 | `Storage.cs`；`Utilities.swift` 第 36–46 行 |
| 在线更新先校验再安装 | 已实现 | `ReleaseUpdater.cs`、`Updater.swift`。未实测安装 |
| 不预装 .NET | 构建脚本发布 self-contained。未实测安装包 | `build.ps1` 第 15 行；`build-macos.sh` 第 35 行 |
| Mac 安装包尚未公证 | 与 ad-hoc 签名和 README 第 46 行一致 | `build-macos.sh` 第 69 行 |
| 修改 hosts、安装系统证书、改系统代理 | 未见实现 | 全树检索无对应调用 |
| launchd 或 Windows 计划任务持久化 | 未见实现 | root 进程是 `nohup`，不是 LaunchAgent |
| 读取或修改 Claude 配置与凭据文件 | 未见实现 | 只查找并启动官方可执行文件 |

入口：Windows 为 `ClaudeNetworkLauncher.exe`（GUI）和 `ClaudeLink-Setup-<版本>.exe`（`/update`、`/silent`、`/uninstall`）。macOS 为 `Claude Link.app`。会话参数 `--engine-host`、`--recover` 属于产品路径；其余测试参数见 F-07。

主要配置（`LauncherSettings`，`Models.cs` 第 50–68 行）：节点、订阅 URL、所选节点、项目目录、代理端口、TUN、严格预检、关闭 IPv6、匹配时区、进程语言、核对浏览器、Claude/桌面路径、启动目标、自动检查更新。

典型工作流（源码顺序，未实测）：保存节点或订阅 → 选择项目 → 连接（按需提权，启动 sing-box）→ HTTP 检查 → 可选改时区 → 若严格预检失败则询问是否仍要启动 → 打开桌面端或 CLI → 断开或 CLI 退出后走恢复。桌面模式要求 TUN（`MainWindow.xaml.cs` 第 235 行）。存在未恢复日志时，Windows 拒绝开始新会话（`EngineHost.cs` 第 191 行）。

恢复流程：用户点断开，或 macOS 退出前调用 `session.stop()`。宿主根据日志重新打开 IPv6 绑定/网络服务，并在时区仍等于本次设置值时改回。失败则保留日志并提示再试。TUN 接口是否随内核退出消失，源码没有二次检查。

## 编译与部署要求

结论：脚本与文档给出了可复现的构建入口和版本钉，但本审计没有执行构建，也没有把 Release 二进制与源码树做字节对照。未实测。

| 项 | 要求（来自文件） |
|---|---|
| 语言 | C#（`net10.0` / `net10.0-windows`）、Swift 5、安装器为 .NET Framework 4 的 `csc`（`build.ps1` 第 17–20 行） |
| SDK | 10.0.404，由脚本下载并校验 SHA-512。不改系统 PATH，放在 `.tools/` |
| Windows 构建机 | 文档写 Windows x64 与 PowerShell 7（`docs/开发与发布.md` 第 23 行）。工作流使用 `windows-latest` |
| Windows 运行 | 自包含 `win-x64`。清单的 supportedOS 为 Windows 10 标识（`app.manifest` 第 8 行）。安装不需要管理员；TUN/IPv6/时区需要 UAC |
| macOS 构建与运行 | `bash scripts/build-macos.sh arm64` 或 `x64`。Swift target `macos15.0`。`LSMinimumSystemVersion` 15.0（`build-macos.sh` 第 52–63 行）。README 要求 macOS 15，并说明尚未公证 |
| 外网（构建） | builds.dotnet.microsoft.com、github.com 上的 sing-box 1.14.4 归档 |
| 外网（运行） | 用户的订阅与节点、固定的检查 URL、GitHub Release。内核不在运行时下载 |
| 产物 | Windows：`ClaudeLink-Setup-1.5.3.exe`、便携 zip。macOS：`.app`、zip、dmg。另有源码 zip 与 `SHA256.json` |
| 与源码对应 | 标签 `v1.5.3` 指向本 SHA。部分资产的 `created_at` 早于该提交。未下载二进制，未本地编译。对应关系未核实。细节见 `audit/supply-chain.md` |

发布步骤文档：构建后运行 `scripts/sign-release.ps1`（Mac 加 `-IncludeMac`），再上传到 GitHub Release。CI 只构建和上传 artifact。

## 供应链

八项结论如下。查询时间、digest 对照、Release 文件表和历史公告范围见 `audit/supply-chain.md`。

| 项 | 结论 |
|---|---|
| 1 清单与 lockfile | 未核实 |
| 2 版本钉、校验和、直装 | 未发现问题 |
| 3 仿冒包、钩子、非官方源 | 未发现问题 |
| 4 镜像与运行时二进制 | 未发现问题 |
| 5 子模块与远程脚本/规则 | 未发现问题 |
| 6 CI | 未发现问题（Release 是否由 CI 构建：未核实） |
| 7a 恶意包 | 未核实 |
| 7b 已知漏洞 | 未发现问题（仅已查询的 YamlDotNet 18.1.0 与 sing-box 1.14.4） |
| 8 维护状态 | 未发现问题 |

## 未覆盖

- 未运行、未编译、未安装，因此不能说明功能可用、恢复在真实机器上成功，或安装包可以部署。
- 未下载 EXE、ZIP、DMG、sing-box 归档或 SDK 做本地哈希。清单签名与 API 字段对照不能代替字节复核。
- 无 lockfile，未 restore，间接依赖未列入 7a/7b。未查 Socket、Snyk。
- 未启用的模块没有交付物：拓扑全表、部署方案与加固、性能、许可证深挖、私库留存。
- 未审 `v1.5.3` 以外的源码。更早 Release 只记录了资产数量和是否带 `SHA256.json` 文件名。
- 未访问真实订阅，未观察 sing-box 被 Kill 后的路由表或 DNS。
- 本次交付是 fork 上的审计文件和 PR，没有向飞书写入。
