# OneOPCAI Clipper Desktop · 一人AI突围官方下载

OneOPCAI Clipper Desktop 是 OneOPCAI Clipper 浏览器插件的桌面配套程序，由 OneOPCAI 一人AI突围开发。它在你的电脑上配合 Google Chrome 完成视频下载、图文作品的手动保存、评论与回复导出、账号主页作品快照；任务与结果按 AgentSchool 账号保存在本机。

本仓库发布官方构建的 Windows、macOS 与 Linux 安装包，以及随包文档。

## 下载

**当前版本 0.4.2**（内置 OneOPCAI Clipper 浏览器插件 0.7.3）

- **Windows x64**：[Gitee 下载（国内推荐）](https://gitee.com/oneopcai/desktop/raw/main/OneOPCAI-Clipper-Desktop-0.4.2-windows-amd64.zip) · [GitHub 下载](https://raw.githubusercontent.com/oneopcai/desktop/main/OneOPCAI-Clipper-Desktop-0.4.2-windows-amd64.zip)
  SHA-256：`0b21a99f29daa5a72c6b8d4f24fdd6f081be027113c1a9cf0f6e4cc0b33a850b`
- **macOS Intel（x64）**：[Gitee 下载（国内推荐）](https://gitee.com/oneopcai/desktop/raw/main/OneOPCAI-Clipper-Desktop-0.4.2-darwin-amd64.zip) · [GitHub 下载](https://raw.githubusercontent.com/oneopcai/desktop/main/OneOPCAI-Clipper-Desktop-0.4.2-darwin-amd64.zip)
  SHA-256：`0cb500aefd502ec44a696504ab9eeed461c7aa2b270cdbeaf4ee45e501e7860f`
- **macOS Apple Silicon（arm64）**：[Gitee 下载（国内推荐）](https://gitee.com/oneopcai/desktop/raw/main/OneOPCAI-Clipper-Desktop-0.4.2-darwin-arm64.zip) · [GitHub 下载](https://raw.githubusercontent.com/oneopcai/desktop/main/OneOPCAI-Clipper-Desktop-0.4.2-darwin-arm64.zip)
  SHA-256：`9dc3f9ccb681e1a99e30c41f360a14ed9fc28fedca0f14a782a0f19b4bcf1af0`
- **Linux x64**：[Gitee 下载（国内推荐）](https://gitee.com/oneopcai/desktop/raw/main/OneOPCAI-Clipper-Desktop-0.4.2-linux-amd64.zip) · [GitHub 下载](https://raw.githubusercontent.com/oneopcai/desktop/main/OneOPCAI-Clipper-Desktop-0.4.2-linux-amd64.zip)
  SHA-256：`83254379bd469e96750bbc457f58c5d92a99ec3990a2c88f9f7667f4ea7f2437`

0.4.2 的变化（相对 0.4.1）：

- **手动下载图文也必须先登录 AgentSchool。** 插件所有功能（收藏、视频下载、图文下载、评论导出）统一要求浏览器里已登录 AgentSchool；未登录时点图文下载箭头只提示登录，不读取图片、不申请下载权限、不落盘。
- **内置插件升到 0.7.3**：内容脚本先做账号校验，后台 `note.prepare` / `note.download` 再做一次会话校验；登出后正在进行的图文批量会在下一个文件停止。
- 桌面端自带的 `download` / `comments` / `profile` 仍由桌面自己的登录把关；无登录返回 `auth_required`。
- **从 0.4.1 升级不用重新登录**：运行新版 `setup` 即可，登录状态、任务记录、设置和已下载文件都保留。

0.4.1 的变化（相对 0.4.0）：

- **纯微信账号可以直接在桌面端登录。** 未绑定邮箱的账号（`email=null`）现在可以通过 `oneopcai-clipper login` 完成 AgentSchool 登录；桌面端 `status` 用微信账号名（`full_name`）显示，不再出现空邮箱或 UUID。登录页提示明确为「微信扫码关注『一人AI突围』公众号并发送配对码」；已绑定邮箱的账号仍可用邮箱验证码。
- **内置插件升到 0.7.2**：插件接受空邮箱会话，标识只使用账号 ID，资料展示回退到 `full_name`。
- Windows 版 0.4.1 已在纯微信账号（未绑定邮箱）上真机验证：登录、`status`、`download`、`profile` 均通过；`comments` 任务完成，但遇到抖音站点验证时为 partial（不是登录失败）。
- **从 0.4.0 升级不用重新登录**：运行新版 `setup` 即可，登录状态、任务记录、设置和已下载文件都保留。

0.4.0 的变化（相对上一个公开版本 0.3.2）：

- **2026-12-11 安装包刷新：内置插件升到 0.7.1，新增网页上的图文手动下载；桌面程序本身与 0.4.0 相同。**
- **图文作品（抖音的 note）现在能采集了。** 桌面端的 `download` 接受图文链接（`/note/<编号>`、分享短链，以及写在 `/video/<编号>` 里的图文）。正文和图片落到下载目录的 `notes/douyin-<作品编号>/`：`images/01.jpg…`、同名 `.txt`（正文原文）和 `.json`（作品信息、每张图的字节数、SHA-256 与像素，`complete: true` 才算全部取到）。图片按页面提供的展示图逐张取回（JPEG/PNG 优先，不转码、不加水印、不改地址），取到第一张就开始落盘，不等全部取齐。实况图附带的短视频与配乐本轮不采，只在 JSON 里记录。
- **图文的评论区也能导出。** 在图文页上 `comments` 读同一套评论数据，导出 JSON 的 `permalink` 写图文自己的 `/note/` 地址。
- **用 `/video/<编号>` 打开图文时不再白等。** 站点先用一份没有播放器、没有作品数据的空壳页过渡几秒到几十秒（实测最长 70 秒）；0.4.0 给这种页面两倍的无进展等待（120 秒），其余页面仍是 60 秒。作品不存在或被删除时，站点跳到精选页，任务立即以「作品身份无效」结束，不再等满一分钟。
- **作者的下载开关不再参与判断。** 抖音的网页数据里没有「作者是否允许下载」这个字段（按真实页面抓取核实过）；本次把视频路径里一个从不命中的旧判断删掉，行为不变：不登录能看到的内容，就能下载。
- **网页上的下载箭头可以直接保存图文了（插件 0.7.1）。** 在 `/note/<编号>` 详情页把鼠标移到图片上，点同一排的圆形「下载图文」箭头：正文和图片保存到 `下载目录/notes/douyin-<作品编号>/`（`images/01.jpg…`、同名 `.txt`、同名 `.json`，`complete: true` 才算全部写完）。这条路径不要求 Desktop 运行，也不要求 AgentSchool 登录；第一次点击需要允许浏览器下载权限一次。旁边的「下载评论」胶囊是插件的评论导出按钮，不是抖音的。
- **从 0.3.2 升级不用重新登录**：运行新版的 `setup` 即可，登录状态、任务记录、设置和已下载的文件都保留。

0.3.2 的变化（相对上一个公开版本 0.3.1）：

- **图文作品（抖音的 note）现在说清楚「暂不支持」，不再报成别的错误。** 图文笔记的分享链接以前被当成「不是抖音作品或主页的链接」，提示里还把这条链接当示例显示；现在提示「图文作品 <作品编号> 暂不支持下载：本程序只下载视频作品」。作品编号写在 `/video/` 地址里的图文同样认得出，任务记录的原因代码是 `note_unsupported`。图文的图片和文字目前不采集，重试无用。
- **批量提交时，逐条说出哪一条没被接受、为什么。** 一批里有一条链接不对时，其余的照常提交和处理；终端逐条写出被拒的输入和原因（「无法识别」是没看懂这个输入，「不支持」是图文作品这类目前做不了的），最后一行是「共 N 条输入：X 条已提交，Y 条未提交」。被拒的链接整条显示，不再截到作品编号之前。只要有一条没被接受，退出码仍是 1。
- **刚启动的那一下不再被别的命令挤掉。** 以前程序刚启动的瞬间如果同时运行了 `status`，启动中的程序偶尔会误报「已有 OneOPCAI Clipper Desktop 在运行」然后退出，其实什么都没在运行；现在会先等一下再下结论。真有程序在运行时，这句提示晚半秒出现。
- **从 0.3.0 或 0.3.1 升级不用重新登录。** 运行新版的 `setup` 即可，登录状态、任务记录、设置和已下载的文件都保留。

0.3.1 的变化（相对 0.3.0）：

- **`login` 等你完成网页登录时，不再反复向 AgentSchool 查询。** 0.3.0 在等待期间大约每秒查询一次登录状态；0.3.1 只在浏览器页面发生变化时确认（打开登录页时、离开登录区之后），其余时间不发送请求。登录的步骤、命令和登录状态的保存方式都没有变。
- **等待超时或连接断开时提示更清楚。** 超时会说明等了多久也没有等到在 Chrome 里完成登录；这时重新运行 `oneopcai-clipper login`，浏览器里已经登录的话直接通过。
- **从 0.3.0 升级不用重新登录。** 运行新版的 `setup` 即可，登录状态、任务记录、设置和已下载的文件都保留。

0.3.0 起的变化（相对 0.2.6）：

- **登录一次，记在本机。** 运行 `oneopcai-clipper login` 之后，登录状态保存在这台电脑的系统凭据库（没有系统凭据库时，保存在仅本人可读的文件里），下次使用不需要重复登录。隔一天以上再用，程序会自己向 AgentSchool 续期。
- **查任务记录不再依赖网络。** `history`、`status`、`cancel` 只读本机，断网时照常可用。断网时下载会以网络原因失败，联网后重试即可，不需要重新登录。
- **登录出问题时说清楚原因。** 登录已被平台结束、超过 30 天没能联网确认、或平台拒绝了续期时，新任务以退出码 4 结束并写明原因（`auth_required（原因）`），`history` 仍可查询。登录已结束时重新运行 `login`；平台恢复后，被暂停的任务自动恢复。
- **新增 `logout` 命令。** 撤销平台上的会话并删除本机凭据，不影响浏览器里的官网登录。
- **`status` 多了登录信息。** 账号、登录时间、最近一次联系平台的时间和凭据存放位置。

Windows 版的 0.4.0 发布包在真实环境里验证过：2 张、7 张与 66 张的图文（逐张 SHA-256 核对、`complete: true`）、上一版失败的 2 张图文链接、已删除作品立即失败、视频下载与评论导出、图文评论导出，以及混合批量（合法那条照常处理、非法那条逐条说明原因）。macOS 与 Linux 版由同一份代码构建并通过了打包检查，还没有在真机上完整跑过。

## 压缩包内容

每个 ZIP 解压后是一个以 `OneOPCAI-Clipper-Desktop-0.4.2-<系统>-<架构>` 命名的文件夹。请保留整个文件夹使用，不要只复制主程序；安装教程、说明和配套 Skill 都随包提供。

| 文件 | 作用 |
| --- | --- |
| `oneopcai-clipper-desktop.exe`（Windows）<br>`oneopcai-clipper-desktop`（macOS / Linux） | 桌面主程序。负责启动常驻服务、连接 Chrome、调用内置浏览器插件，执行下载、评论导出和主页快照等任务。运行 `setup` 后会安装短命令 `oneopcai-clipper`。 |
| `安装教程.html` | 图文安装教程。说明如何运行 `setup`、连接 Chrome（默认是专属 Chrome）以及完成登录。 |
| `Chrome 与配套组件准备.md` | 检查并安装 Google Chrome 的说明，以及桌面端与浏览器插件配合前的准备步骤。 |
| `使用说明.txt` | 完整使用手册。包含 `login`、`download`、`comments`、`profile`、`history`、`status`、`logout`、`stop` 等命令的参数、流程、文件位置和退出码说明。 |
| `使用声明.md` | 使用范围、内容版权与个人信息注意事项。 |
| `skills/oneopcai-clipper/SKILL.md` | 配套 Skill 说明。给支持 Skill 的 AI 工具读取，帮助 Agent 自动调用桌面命令；普通用户手动使用时可查阅，不需要执行。 |
| `manifest.json` | 包元数据。记录安装包版本、目标平台、内置浏览器插件版本、构建时间和文件校验信息，供安装与排查使用，不需要手动修改。 |

## 它如何工作

- 桌面程序在本机启动常驻服务，通过调试连接操作 Chrome。默认是程序自己打开的专属 Chrome 窗口，与平时的 Chrome 互不影响，全程不需要点“允许”；想用平时的 Chrome，运行 `oneopcai-clipper config --chrome approve` 切换（见下文「安装与使用」）。
- 浏览器插件由桌面程序自动装进它连接的 Chrome，负责页面识别、媒体与接口访问，并把任务交给桌面端；
- 下载、评论导出和主页快照由本机命令发起，文件保存在本机品牌目录，任务记录按 AgentSchool 账号保存在本机；
- 抖音页面可以保持游客状态，AgentSchool 账号用于登录和任务记录；
- 桌面程序用保存在本机的登录向 AgentSchool 确认账号。浏览器插件面板里的手动下载与收藏，继续使用浏览器里的官网登录。

## 系统要求

- Windows x64、macOS（Intel 或 Apple Silicon）或 Linux x64；
- Google Chrome 141 或更高版本，浏览器插件随桌面安装包提供；
- 需要 AgentSchool 账号；抖音可保持游客状态。

## 安装与使用

1. 下载并解压与本机系统和 CPU 匹配的发布包。macOS 或 Linux 解压后如无执行权限，先运行 `chmod +x oneopcai-clipper-desktop`。
2. Windows 运行 `.\oneopcai-clipper-desktop.exe setup --add-to-path`，`--add-to-path` 为可选；macOS 或 Linux 运行 `./oneopcai-clipper-desktop setup`。
3. 在一个终端运行 `oneopcai-clipper serve` 并保持运行。程序会打开自己的 Chrome 窗口，请保持该窗口与终端开着。
4. 在另一个终端运行 `oneopcai-clipper login`，在程序打开的 Chrome 窗口中完成 AgentSchool 登录。程序先打开官网登录页（浏览器里已登录时直接通过），再自动完成本机登录；登录状态保存在本机，之后不需要重复登录。官网提供「在此设备保持登录」时，可在自己的设备上勾选。
5. 在同一次常驻会话中使用以下命令提交和查询。

| 命令 | 作用 |
| --- | --- |
| `oneopcai-clipper download "<抖音作品链接或分享文本>"` | 下载作品视频到本机。 |
| `oneopcai-clipper comments "<抖音作品链接或分享文本>"` | 导出作品评论与回复。 |
| `oneopcai-clipper profile "<抖音主页链接、分享文本或 sec_uid>"` | 导出账号主页作品快照。默认且最多 18 条，`--count` 只能缩小到 1–18。 |
| `oneopcai-clipper history` | 查看任务记录、状态与已保存文件，只读本机，断网时也可用。下载中的任务带已收字节数；失败的任务带原因代码，例如 `download_stalled`（下载停顿，未能续接）、`note_unsupported`（图文作品，本程序目前只处理视频）；主页快照任务带请求条数和快照摘要。 |
| `oneopcai-clipper status` | 查看常驻服务状态与登录状态。 |
| `oneopcai-clipper login` | 登录 AgentSchool。登录状态保存在本机，之后不需要重复登录。 |
| `oneopcai-clipper logout` | 退出登录：撤销平台上的会话并删除本机凭据，不影响浏览器里的官网登录。 |
| `oneopcai-clipper stop` | 停止常驻服务。 |

批量提交时，每个链接单独作为一个参数传入，例如 `oneopcai-clipper comments "<链接1>" "<链接2>"`。同一批任务使用一个 `serve` 实例，任务依次处理。若要为整批指定下载目录，在启动时运行 `oneopcai-clipper serve --dir "<目录>"`。

一批里有的输入没被接受时，其余的照常提交和处理，终端逐条写出是哪一条、为什么。

没有登录时，`download`、`comments`、`profile` 和 `history` 以退出码 4 结束并提示先运行 `oneopcai-clipper login`，不会先打开 Chrome。

不启动常驻服务、直接运行一条命令也可以：程序同样会打开专属 Chrome 窗口，命令结束后自动关闭。专属 Chrome 使用一份全新的浏览器配置，平时 Chrome 里的内容不会带过来；第一次请在程序打开的窗口里完成 AgentSchool 登录，抖音网站要求登录时也请在这个窗口里登录。

想改用平时自己的 Chrome：先运行 `oneopcai-clipper config --chrome approve`，再在 Chrome 打开 `chrome://inspect/#remote-debugging` 开启远程调试；运行命令时出现批准提示，请点击允许。

详细步骤见包内 `安装教程.html`、`Chrome 与配套组件准备.md` 和 `使用说明.txt`。macOS 首次运行若被系统拦截，请按系统提示在「隐私与安全性」中允许。

## 升级

先运行 `oneopcai-clipper stop` 停止常驻，再下载新版发布包解压覆盖，重新运行 `setup`，然后按安装教程确认浏览器插件已更新。升级完成后重新运行 `serve`，并刷新已打开的抖音页面。

从 0.3.0 或 0.3.1 升级：运行新版的 `setup` 即可，不需要重新登录；任务记录、设置和已下载的文件都保留。

从 0.2.6 或更早的版本升级：第一次使用前运行一次 `oneopcai-clipper login`。0.3.0 起登录状态由桌面程序保存在本机；已有的任务记录、设置和已下载的文件都保留。

从 0.2.4 升级：`setup` 会删除旧版本创建的开始菜单与桌面快捷方式，之后不再创建，请在终端运行 `oneopcai-clipper serve`；`--desktop-shortcut` 选项已取消。删不掉的链接会提示一行，稍后重新运行 `setup` 即可。

从 0.2.4 或更早的版本升级后，连接方式是专属 Chrome；终端若提示「已改用默认的专属 Chrome」，属正常现象。想继续用平时的 Chrome，运行一次 `oneopcai-clipper config --chrome approve`。

## 文件与记录

默认品牌目录：Windows 为 `%USERPROFILE%\oneopcai`，其他系统为 `~/oneopcai`。

- 视频、评论和主页快照保存在 `clipper-downloads`；
- 评论 JSON 在 `clipper-downloads/comments`，主页快照在 `clipper-downloads/profiles`；
- 登录状态保存在系统凭据库；`clipper-data` 里的 `login.json` 只记录账号与时间，不包含登录凭据；
- 任务记录位于 `clipper-data/history.sqlite3`，包含文件大小、SHA-256 与保存状态；下载中的任务带已收字节数与最近一次有进展的时刻，主页快照任务另带请求条数与快照摘要。记录只保存在本机。

## 浏览器插件

OneOPCAI Clipper 浏览器插件随桌面安装包一起提供，装好桌面端即同时装好。运行 `setup` 时，插件文件被放到品牌目录下的 `clipper-extension`；桌面程序连接 Chrome 时，自动把插件装进浏览器。

## 使用声明

OneOPCAI Clipper 浏览器插件与 OneOPCAI Clipper Desktop 由 OneOPCAI 一人AI突围开发，仅供个人学习和研究使用。

请在合法、获授权的范围内保存和使用作品及相关数据。作品或评论在页面上公开可见，并不代表获得转载、传播或商用授权。未经权利人许可且无法律依据时，请勿转载、出售、公开分享或以其他方式传播他人的作品。导出的评论、回复及其中的个人信息也应妥善保管，避免未经授权披露或转发。

请遵守适用法律和来源平台的使用规则，并尊重著作权、隐私及其他合法权益。
