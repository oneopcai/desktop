# OneOPCAI Clipper Desktop · 一人AI突围官方下载

OneOPCAI Clipper Desktop 是 OneOPCAI Clipper 浏览器插件的桌面配套程序，由 OneOPCAI 一人AI突围开发。它在你的电脑上配合 Google Chrome 完成视频下载、评论与回复导出、账号主页作品快照；任务与结果按 AgentSchool 账号保存在本机。

本仓库发布官方构建的 Windows、macOS 与 Linux 安装包，以及随包文档。

## 下载

**当前版本 0.2.4**（内置 OneOPCAI Clipper 浏览器插件 0.6.2）

- **Windows x64**：[Gitee 下载（国内推荐）](https://gitee.com/oneopcai/desktop/raw/main/OneOPCAI-Clipper-Desktop-0.2.4-windows-amd64.zip) · [GitHub 下载](https://raw.githubusercontent.com/oneopcai/desktop/main/OneOPCAI-Clipper-Desktop-0.2.4-windows-amd64.zip)
  SHA-256：`71bcf4f41a1fa698855f6d105018a668a428b23c72018ea7a45a941a7231e8eb`
- **macOS Intel（x64）**：[Gitee 下载（国内推荐）](https://gitee.com/oneopcai/desktop/raw/main/OneOPCAI-Clipper-Desktop-0.2.4-darwin-amd64.zip) · [GitHub 下载](https://raw.githubusercontent.com/oneopcai/desktop/main/OneOPCAI-Clipper-Desktop-0.2.4-darwin-amd64.zip)
  SHA-256：`a45b6f62700f65e723b02550201cb0e9f5d2546fd69dcb70b65d9166c5dd6bd9`
- **macOS Apple Silicon（arm64）**：[Gitee 下载（国内推荐）](https://gitee.com/oneopcai/desktop/raw/main/OneOPCAI-Clipper-Desktop-0.2.4-darwin-arm64.zip) · [GitHub 下载](https://raw.githubusercontent.com/oneopcai/desktop/main/OneOPCAI-Clipper-Desktop-0.2.4-darwin-arm64.zip)
  SHA-256：`cab7982811ac565a8d1dbe4ef0ae076e1f5bf5dac9cc0872fe2dbf20d1f176c6`
- **Linux x64**：[Gitee 下载（国内推荐）](https://gitee.com/oneopcai/desktop/raw/main/OneOPCAI-Clipper-Desktop-0.2.4-linux-amd64.zip) · [GitHub 下载](https://raw.githubusercontent.com/oneopcai/desktop/main/OneOPCAI-Clipper-Desktop-0.2.4-linux-amd64.zip)
  SHA-256：`e27fa5a75d1cedca8a3eb0ecf1d8cee0d74d65a83bc6a4957a4e0cc995006a2f`

0.2.4 的变化：用 `oneopcai-clipper history` 查看主页快照任务时，记录里直接带请求条数、采集条数、状态、停止原因和覆盖度，不用打开快照文件；macOS 与 Linux 包解压后可直接运行。

## 压缩包内容

每个 ZIP 解压后是一个以 `OneOPCAI-Clipper-Desktop-0.2.4-<系统>-<架构>` 命名的文件夹。请保留整个文件夹使用，不要只复制主程序；安装教程、说明和配套 Skill 都随包提供。

| 文件 | 作用 |
| --- | --- |
| `oneopcai-clipper-desktop.exe`（Windows）<br>`oneopcai-clipper-desktop`（macOS / Linux） | 桌面主程序。负责启动常驻服务、连接本机 Chrome、调用内置浏览器插件，执行下载、评论导出和主页快照等任务。运行 `setup` 后会安装短命令 `oneopcai-clipper`。 |
| `安装教程.html` | 图文安装教程。说明如何运行 `setup`、连接 Chrome、安装或复用内置插件，以及完成登录。 |
| `Chrome 与配套组件准备.md` | 检查并安装 Google Chrome 的说明，以及桌面端与浏览器插件配合前的准备步骤。 |
| `使用说明.txt` | 完整使用手册。包含 `download`、`comments`、`profile`、`history`、`status`、`stop` 等命令的参数、流程、文件位置和退出码说明。 |
| `使用声明.md` | 使用范围、内容版权与个人信息注意事项。 |
| `skills/oneopcai-clipper/SKILL.md` | 配套 Skill 说明。给支持 Skill 的 AI 工具读取，帮助 Agent 自动调用桌面命令；普通用户手动使用时可查阅，不需要执行。 |
| `manifest.json` | 包元数据。记录安装包版本、目标平台、内置浏览器插件版本、构建时间和文件校验信息，供安装与排查使用，不需要手动修改。 |

## 它如何工作

- 桌面程序在本机启动常驻服务，通过 Chrome 的调试连接操作同一台设备上的 Google Chrome；
- 浏览器插件负责页面识别、媒体与接口访问，并把任务交给桌面端；
- 下载、评论导出和主页快照由本机命令发起，文件保存在本机品牌目录，任务记录按 AgentSchool 账号保存在本机；
- 抖音页面可以保持游客状态，AgentSchool 账号用于登录和任务记录。

## 系统要求

- Windows x64、macOS（Intel 或 Apple Silicon）或 Linux x64；
- Google Chrome 141 或更高版本，浏览器插件随桌面安装包提供；
- 需要 AgentSchool 账号；抖音可保持游客状态。

## 安装与使用

1. 下载并解压与本机系统和 CPU 匹配的发布包。macOS 或 Linux 解压后如无执行权限，先运行 `chmod +x oneopcai-clipper-desktop`。
2. Windows 运行 `.\oneopcai-clipper-desktop.exe setup --add-to-path`，`--add-to-path` 为可选；macOS 或 Linux 运行 `./oneopcai-clipper-desktop setup`。
3. 在一个终端运行 `oneopcai-clipper serve` 并保持运行。批准模式需在 Chrome 中允许调试连接；也可以先运行 `oneopcai-clipper config --chrome dedicated` 使用独立的 Chrome 配置。
4. 在另一个终端运行 `oneopcai-clipper login`，在 Desktop 连接的 Chrome 中完成 AgentSchool 登录。官网提供「在此设备保持登录」时，可在自己的设备上勾选。
5. 在同一次常驻会话中使用以下命令提交和查询。

| 命令 | 作用 |
| --- | --- |
| `oneopcai-clipper download "<抖音作品链接或分享文本>"` | 下载作品视频到本机。 |
| `oneopcai-clipper comments "<抖音作品链接或分享文本>"` | 导出作品评论与回复。 |
| `oneopcai-clipper profile "<抖音主页链接、分享文本或 sec_uid>"` | 导出账号主页作品快照。默认且最多 18 条，`--count` 只能缩小到 1–18。 |
| `oneopcai-clipper history` | 查看任务记录、状态与已保存文件。主页快照任务带请求条数和快照摘要（采集条数、状态、停止原因、覆盖度）。 |
| `oneopcai-clipper status` | 查看常驻服务状态。 |
| `oneopcai-clipper stop` | 停止常驻服务。 |

批量提交时，每个链接单独作为一个参数传入，例如 `oneopcai-clipper comments "<链接1>" "<链接2>"`。同一批任务使用一个 `serve` 实例，任务依次处理。若要为整批指定下载目录，在启动时运行 `oneopcai-clipper serve --dir "<目录>"`。

详细步骤见包内 `安装教程.html`、`Chrome 与配套组件准备.md` 和 `使用说明.txt`。macOS 首次运行若被系统拦截，请按系统提示在「隐私与安全性」中允许。

## 升级

先运行 `oneopcai-clipper stop` 停止常驻，再下载新版发布包解压覆盖，重新运行 `setup`，然后按安装教程确认浏览器插件已更新。升级完成后重新运行 `serve`，并刷新已打开的抖音页面。

## 文件与记录

默认品牌目录：Windows 为 `%USERPROFILE%\oneopcai`，其他系统为 `~/oneopcai`。

- 视频、评论和主页快照保存在 `clipper-downloads`；
- 评论 JSON 在 `clipper-downloads/comments`，主页快照在 `clipper-downloads/profiles`；
- 任务记录位于 `clipper-data/history.sqlite3`，包含文件大小、SHA-256 与保存状态；主页快照任务另带请求条数与快照摘要。记录只保存在本机。

## 浏览器插件单独下载

只需要浏览器插件时，见 [browser-extension](https://gitee.com/oneopcai/browser-extension)（[GitHub](https://github.com/oneopcai/browser-extension)）。

## 使用声明

OneOPCAI Clipper 浏览器插件与 OneOPCAI Clipper Desktop 由 OneOPCAI 一人AI突围开发，仅供个人学习和研究使用。

请在合法、获授权的范围内保存和使用作品及相关数据。作品或评论在页面上公开可见，并不代表获得转载、传播或商用授权。未经权利人许可且无法律依据时，请勿转载、出售、公开分享或以其他方式传播他人的作品。导出的评论、回复及其中的个人信息也应妥善保管，避免未经授权披露或转发。

请遵守适用法律和来源平台的使用规则，并尊重著作权、隐私及其他合法权益。
