# 供应链与依赖

查询时刻：2026-11-28 23:18–23:22 香港时间（UTC+8）。只读查询 OSV、GitHub Release / tag / Actions commit、NuGet 与 .NET 10.0 发布元数据。用源码中的公钥核对了 v1.5.3 三份更新清单的签名。未执行 `dotnet restore`，未安装包，未下载或运行 sing-box、安装包、DMG。

基准：`dd9f001b43adac9166471073671ed1b2c217328c`。结论只用：未发现问题／可疑／已确认／未核实。

## 汇总

| 项 | 结论 | 证据要点 |
|---|---|---|
| 1 清单与 lockfile | 未核实 | 直接依赖已读到；无 lockfile；间接依赖未展开 |
| 2 版本钉、校验和、直装 | 未发现问题 | SDK、sing-box 归档、YamlDotNet 版本均写死；无 git URL 包 |
| 3 仿冒包、钩子、非官方源 | 未发现问题 | 无 nuget.config、无安装钩子；内核来自 SagerNet 发布页 |
| 4 镜像与运行时二进制 | 未发现问题 | 无容器。运行时不下载内核。归档 SHA-256 与上游 API digest 一致 |
| 5 子模块与远程脚本/规则 | 未发现问题 | 无子模块，无 curl\|bash / irm\|iex。运行时拉取订阅与更新清单 |
| 6 CI | 未发现问题 | Action 已钉 SHA 且与官方 tag 一致；无危险触发；无密钥。Release 是否由 CI 构建：未核实 |
| 7a 恶意包 | 未核实 | OSV 对所查包名无 `MAL-`。未查 Socket/Snyk。0 条不等于已证明无恶意包 |
| 7b 已知漏洞 | 未发现问题 | 仅 YamlDotNet 18.1.0 与 sing-box 1.14.4。传递依赖未查 |
| 8 维护状态 | 未发现问题 | 两个上游仍发布；sing-box 钉在比最新版旧两个补丁的 1.14.4 |

## 1. 依赖清单与 lockfile

结论：未核实。

直接声明的 NuGet 依赖只有 `YamlDotNet` 18.1.0，位于 `src/Launcher.Core/Launcher.Core.csproj` 第 9 行。App、Bridge、Tests 只引用该工程或 WPF/WinForms SDK，没有第二份包清单。仓库中没有 `packages.lock.json`、`packages.config`、`Directory.Packages.props`、`nuget.config`、`global.json`。

构建脚本另外钉死、但不进入 NuGet 图的组件：.NET SDK 10.0.404（`scripts/bootstrap.ps1` 第 6 行，`scripts/build-macos.sh` 第 19 行）、sing-box 1.14.4（`vendor/core-manifest.json`）。`vendor/sing-box.exe` 被 `.gitignore` 忽略，不在本树中。`vendor/sing-box-1.14.4-source.zip` 在树中（约 2.7 MB），构建脚本不编译这份源码快照。

未运行 restore，间接依赖列表未生成，故该项整体为未核实。

## 2. 版本钉、校验和、git／URL 直装

结论：未发现问题。

- YamlDotNet 版本写在 csproj，不是浮动版本。
- SDK：脚本向 `https://builds.dotnet.microsoft.com/dotnet/release-metadata/10.0/releases.json` 查找恰好为 10.0.404 的文件，并用元数据中的 SHA-512 核对压缩包。本次只确认元数据里存在 10.0.404 的 `win-x64` zip 与 `osx-arm64`/`osx-x64` tar.gz，未下载 SDK。查询时刻该通道的 `latest-sdk` 也是 10.0.404。
- sing-box Windows 归档 SHA-256 `99185d75d314a07dbba4a130c8ad986cbeb629a07927975636b341ca61f991df` 同时出现在 `bootstrap.ps1` 第 22 行和 `vendor/core-manifest.json`。macOS arm64 / x64 归档哈希写在 `build-macos.sh` 第 25 行。
- 已提交的 exe SHA-256 为 `8f30682ee198855440d2a7fe070d5d3653793b2d01bb8c85eea88f93bbe7c8b9`。`bootstrap.ps1` 在核对归档后会把解出的 exe 哈希写回 manifest，不再与这份已提交 exe 哈希做相等断言。运行时 `CoreAssets.Ensure` 对照的是编进程序的 manifest。
- 没有 `PackageReference` 使用 git URL、`npm` 直链或未钉版本的脚本安装。

## 3. 仿冒或可疑包名、安装钩子、非官方源

结论：未发现问题。

包名是 `YamlDotNet`。没有 nuget.config，因此构建使用 SDK 默认源。仓库内没有 `.nuspec`、npm/pip 安装钩子或包的 `install.ps1`。sing-box 的 URL 主机是 `github.com/SagerNet/sing-box`。未对 NuGet 全库做仿冒名扫描。

## 4. 容器镜像与运行时二进制

结论：未发现问题。

仓库没有 Dockerfile 或镜像引用。

运行时不下载 sing-box。Windows 从程序集资源释放 `sing-box.exe`，SHA-256 必须等于内嵌 manifest（`src/Launcher.App/Services/ProcessTools.cs` 的 `CoreAssets`，约第 69–98 行）。macOS 使用 app 包内的 `sing-box`，root 启动前对照编译期写入的 `BuildInfo.coreHash`（`src/Launcher.Mac/Host.swift` 第 85 行，哈希由 `scripts/build-macos.sh` 第 50–57 行在 ad-hoc 签名之后计算）。

2026-11-28 23:20 香港时间，GitHub Release API 对 SagerNet `v1.14.4`（发布于 2026-10-24 09:04:25 香港时间）给出的 digest 与仓库钉值一致：

| 资产 | API digest |
|---|---|
| `sing-box-1.14.4-windows-amd64.zip` | `sha256:99185d75d314a07dbba4a130c8ad986cbeb629a07927975636b341ca61f991df` |
| `sing-box-1.14.4-darwin-arm64.tar.gz` | `sha256:0d8c7f5ed5d587b0f1a5e9772a708ec3bfa4ac4c9329604b01d8d9c2ba406838` |
| `sing-box-1.14.4-darwin-amd64.tar.gz` | `sha256:eae86b9b033bba50b7c44ab719e4bfac0aca05efd28483390ed3aa510f32db25` |

这是 API 字段对照，不是重新下载后本地重算。exe 哈希未从归档解出复核。上游另有 `windows-amd64-legacy-windows-7` 与 `darwin-amd64-legacy-macos-10.13` 资产，本仓库脚本未使用。

## 5. 子模块、下载脚本、运行时配置

结论：未发现问题。

没有 `.gitmodules`。已读的脚本和源码中没有 `curl|bash`、`irm|iex`。

构建期下载仅限：官方 .NET 元数据所指的 SDK 包（校验 SHA-512）、SagerNet 上钉死的 sing-box 归档（校验 SHA-256）、以及缺失时的 sing-box LICENSE 文本。

运行期会拉取：

- 用户填写的订阅 URL（http 或 https），正文交给 `NodeImporter` 解析，不交给 shell。见代码安全 F-03。
- `github.com/slobys/ClaudeLink` 的 `update.json` / `update-macos-*.json` 及其 `.sig`，签名通过后按清单下载安装包。
- 连通性检查使用的固定 HTTPS 探测 URL。见代码安全 F-06。

没有运行时拉取规则集文件或远程可执行文件。测速目标写死为 `https://www.gstatic.com/generate_204`（`src/Launcher.Core/NodeLatency.cs` 第 24 行；`src/Launcher.Mac/Latency.swift` 第 12 行使用同一地址）。

## 6. CI 工作流

结论：未发现问题。发布到 GitHub Releases 是否由 CI 完成：未核实。

三个工作流：

| 文件 | 触发 | 权限 | Action |
|---|---|---|---|
| `.github/workflows/windows.yml` | `push` 全分支、`pull_request`、`workflow_dispatch` | `contents: read` | `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1`（注释 v7.0.1）；`actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9`（注释 v7.0.2） |
| `.github/workflows/macos.yml` | 路径过滤的 `push`、`workflow_dispatch`。无 `pull_request` | `contents: read` | 同上两个 SHA |
| `.github/workflows/network-diagnostics.yml` | 仅 `workflow_dispatch` | `contents: read` | 无第三方 Action。在托管 runner 上只读查询网卡 |

2026-11-28 23:21 香港时间核对 tag 对象：`actions/checkout` 的 `v7.0.1` 与 `actions/upload-artifact` 的 `v7.0.2` 的 commit SHA 与上述钉值相同。

未见 `pull_request_target`、`workflow_run`、`secrets.` 引用或写权限。Windows 工作流会运行 `bootstrap.ps1`、`build.ps1`、`test.ps1` 并上传 artifact，保留 14 天。macOS 工作流运行 `build-macos.sh` 并上传 zip/dmg 与测试输出。两个工作流都没有创建 GitHub Release 的步骤。`docs/开发与发布.md` 写明签名私钥不进 CI，Release 由维护者在本地签名后上传。

只读的最近运行（不代表本审计重新执行了构建）：

- 2026-11-25 17:19:10 香港时间，`workflow_dispatch` 的 Windows 工作流在 `adf46924a202` 上结论为 success。该 SHA 是基准提交的父提交。
- 基准提交信息含 `[skip ci]`。返回的最近 15 次运行里没有 `dd9f001b43adac9166471073671ed1b2c217328c`。

因此：工作流本身未发现危险配置；v1.5.3 GitHub Release 资产不能据此看成该 SHA 的 CI 产物。资产时间见下文。

## 7a. 依赖是否恶意

结论：未核实。

OSV `POST /v1/query`（2026-11-28 23:18–23:22 香港时间）：

| 查询 | 返回的 `MAL-` |
|---|---|
| NuGet `YamlDotNet` 18.1.0 | 0 |
| NuGet `YamlDotNet`（不限版本） | 0。另有历史漏洞 GHSA，见 7b |
| Go `github.com/sagernet/sing-box` 1.14.4 | 0 |
| Go `github.com/sagernet/sing-box`（不限版本） | 0 |

未查询 Socket、Snyk、osv-scanner 恶意包库或 npm/PyPI。OSV 0 条不能当成“已确认无恶意”。

## 7b. 已知漏洞

结论：未发现问题。范围只包括下面两个已查询版本。传递依赖与未下载二进制内部组件未核实。

| 组件 | 版本 | OSV 结果 | 说明 |
|---|---|---|---|
| NuGet YamlDotNet | 18.1.0 | 该版本 0 条 | 不限版本时返回 `GHSA-rpch-cqj9-h65r` / `CVE-2018-1000210`。影响范围是 0 至 5.0.0（不含）。18.1.0 不在该范围内 |
| Go github.com/sagernet/sing-box | 1.14.4 | 该版本 0 条 | 不限版本时返回 `GHSA-r5hm-mp3j-285g` / `CVE-2023-43644`（SOCKS 入站认证绕过）。修复版本为 1.4.5 与 1.5.0-rc.5。1.14.4 不在受影响范围内。本仓库的入站是回环上的 `mixed`，不是带认证的 SOCKS 入站 |

未对 .NET 运行时 10.0.15（元数据中的 `latest-release`）做单独的 OSV 枚举。SDK 钉的是 10.0.404，与查询时刻的 `latest-sdk` 相同。

## 8. 主要依赖维护状态

结论：未发现问题。

| 组件 | 本仓库 | 查询时刻上游 | 时间（香港时间） |
|---|---|---|---|
| YamlDotNet | 18.1.0 | NuGet 最新版本仍是 18.1.0；GitHub Release `v18.1.0` | 包发布 2026-06-27 06:53:00 |
| sing-box | 1.14.4 | 最新 Release `v1.14.6` | 1.14.4 发布于 2026-10-24 09:04:25；1.14.6 发布于 2026-11-28 08:57:36 |
| .NET SDK | 10.0.404 | 10.0 通道 `latest-sdk` 为 10.0.404 | 以 2026-11-28 23:20 香港时间的元数据为准 |

sing-box 仍在发布，本仓库固定在 1.14.4。未阅读 1.14.5 与 1.14.6 的变更说明，也不把“落后两个补丁”写成已确认漏洞。

## GitHub Releases

`v1.5.3` 的 git 标签指向基准 SHA。Release 发布于 2026-11-25 17:27:49 香港时间，非草稿、非预发布。资产 14 个。同页有 `SHA256.json`（1316 字节）和 `update.json.sig`、`update-macos-arm64.json.sig`、`update-macos-x64.json.sig`。

已下载的只是清单与 `SHA256.json`，没有下载 EXE、ZIP、DMG。`SHA256.json` 的 13 个文件名覆盖除其自身以外的全部资产。三份 update 清单的 `Size` 等于下表大小，`Sha256` 等于 `SHA256.json` 中的同名条目。用 `ReleaseUpdater.cs` / `Updater.swift` 中的同一把公钥，按 P-1363 ECDSA P-256 + SHA-256 核对三份清单，三份均通过。未对 EXE/ZIP/DMG 重算 SHA-256，因此“清单哈希等于文件字节”未核实。

`v1.5.3` 资产（创建时间为 GitHub `created_at`，香港时间）：

| 文件 | 大小（字节） | 创建时间 | 校验和 |
|---|---:|---|---|
| `ClaudeLink-Setup-1.5.3.exe` | 97762816 | 2026-11-25 17:20:47 | 有。`SHA256.json` 与 `update.json` |
| `ClaudeLink-Portable-1.5.3-win-x64.zip` | 97720308 | 2026-11-25 17:20:48 | 有。`SHA256.json`。不在 `update.json` 的 AssetName 中 |
| `ClaudeLink-1.5.3-macos-x64.dmg` | 77371672 | 2026-11-25 17:25:03 | 有。`SHA256.json`。更新清单签名的是同架构 zip，不是 dmg |
| `ClaudeLink-1.5.3-macos-x64.zip` | 68225312 | 2026-11-25 17:25:03 | 有。`SHA256.json` 与 `update-macos-x64.json` |
| `ClaudeLink-1.5.3-macos-arm64.dmg` | 71491663 | 2026-11-25 17:27:10 | 有。`SHA256.json`。更新清单签名的是 zip |
| `ClaudeLink-1.5.3-macos-arm64.zip` | 62947472 | 2026-11-25 17:27:10 | 有。`SHA256.json` 与 `update-macos-arm64.json` |
| `ClaudeLink-Source-1.5.3.zip` | 2944362 | 2026-11-25 17:27:10 | 有。`SHA256.json`。未解压对照本树 |
| `update.json` | 228 | 2026-11-25 17:27:10 | 有 `.sig`，本次签名核对通过 |
| `update.json.sig` | 88 | 2026-11-25 17:27:10 | `SHA256.json` 含该文件名 |
| `update-macos-arm64.json` | 234 | 2026-11-25 17:27:11 | 有 `.sig`，本次签名核对通过 |
| `update-macos-arm64.json.sig` | 88 | 2026-11-25 17:27:11 | `SHA256.json` 含该文件名 |
| `update-macos-x64.json` | 232 | 2026-11-25 17:27:12 | 有 `.sig`，本次签名核对通过 |
| `update-macos-x64.json.sig` | 88 | 2026-11-25 17:27:13 | `SHA256.json` 含该文件名 |
| `SHA256.json` | 1316 | 2026-11-25 17:27:13 | 文件本身是校验和清单，未见单独签名 |

基准提交时间是 2026-11-25 17:26:06 香港时间。Windows 安装包、便携包和 macOS x64 的 zip/dmg 创建时间早于该提交。macOS arm64 与源码包的创建时间晚于该提交。该提交只修改 `docs/VALIDATION.md`。源码包、安装包与本树的字节对应关系未核实。

更早的 Release（本次未下载其 `SHA256.json`，只记录 API 中的资产个数与是否出现该文件名）。时间均为香港时间：

| 标签 | 发布时间 | 资产数 | 含 `SHA256.json` | 含 `.sig` |
|---|---|---:|---|---|
| v1.5.2 | 2026-11-22 14:16:50 | 14 | 是 | 是 |
| v1.5.1 | 2026-11-13 09:27:56 | 14 | 是 | 是 |
| v1.5.0 | 2026-11-13 09:01:01 | 14 | 是 | 是 |
| v1.4.1 | 2026-11-12 22:51:22 | 14 | 是 | 是 |
| v1.4.0 | 2026-11-12 22:15:43 | 14 | 是 | 是 |
| v1.3.3 | 2026-11-12 21:02:43 | 14 | 是 | 是 |
| v1.3.2 | 2026-11-12 20:01:45 | 14 | 是 | 是 |
| v1.3.1 | 2026-11-12 18:57:43 | 14 | 是 | 是 |
| v1.3.0 | 2026-11-12 18:19:29 | 14 | 是 | 是 |
| v1.2.2 | 2026-11-12 11:53:33 | 14 | 是 | 是 |
| v1.2.1 | 2026-11-12 11:17:47 | 14 | 是 | 是 |
| v1.2.0 | 2026-11-12 09:48:57 | 14 | 是 | 是 |
| v1.1.2 | 2026-11-12 07:26:15 | 8 | 是 | 是 |
| v1.1.1 | 2026-11-12 00:51:26 | 7 | 是 | 是 |

git tag `v1.1.0` 存在（附注标签 `2c3197fadd18658ed2ad6d9516baef33ba64c6a9`，提交 `dbd68a4c743597fe921ed04ddab02dd5b28052c9`）。本次 Releases API 返回的 15 个 Release 不含它。未审该标签的树。

安装器在解压时按内嵌 `Payload.manifest.json` 核对每个文件的 SHA-256（`installer/Installer.cs` 第 184–188 行）。该核对发生在用户已经运行 EXE 之后。首次从浏览器下载 EXE 时，程序自身不会先做这步核对。
