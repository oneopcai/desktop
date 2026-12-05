# OneOPCAI Clipper Desktop · 一人AI突围官方下载

OneOPCAI Clipper Desktop 是 OneOPCAI Clipper 浏览器插件的桌面配套程序，由 OneOPCAI 一人AI突围开发。它在你的电脑上配合 Google Chrome 完成视频下载、评论与回复导出、账号主页作品快照；任务与结果按 AgentSchool 账号保存在本机。

本仓库只提供已编译的多平台安装包，不包含源代码。

## 下载

**当前版本 0.2.3**（内置 OneOPCAI Clipper 浏览器插件 0.6.2）

- **Windows x64**：[Gitee 下载（国内推荐）](https://gitee.com/oneopcai/desktop/raw/main/OneOPCAI-Clipper-Desktop-0.2.3-windows-amd64.zip) · [GitHub 下载](https://raw.githubusercontent.com/oneopcai/desktop/main/OneOPCAI-Clipper-Desktop-0.2.3-windows-amd64.zip)
  SHA-256：`5bbbb1edce95e882f4ed18e20ebd91a78db23a908c24297005733c8a3f5d4fff`
- **macOS Intel（x64）**：[Gitee 下载（国内推荐）](https://gitee.com/oneopcai/desktop/raw/main/OneOPCAI-Clipper-Desktop-0.2.3-darwin-amd64.zip) · [GitHub 下载](https://raw.githubusercontent.com/oneopcai/desktop/main/OneOPCAI-Clipper-Desktop-0.2.3-darwin-amd64.zip)
  SHA-256：`d2677541d522b1b459d1f5c9a35dbb23d0d79b03c3cf558db2a1838654d7325a`
- **macOS Apple Silicon（arm64）**：[Gitee 下载（国内推荐）](https://gitee.com/oneopcai/desktop/raw/main/OneOPCAI-Clipper-Desktop-0.2.3-darwin-arm64.zip) · [GitHub 下载](https://raw.githubusercontent.com/oneopcai/desktop/main/OneOPCAI-Clipper-Desktop-0.2.3-darwin-arm64.zip)
  SHA-256：`40a3053601132edf2dfbdcaa16411008c120d772f822a5ee830822b2e1f546dd`
- **Linux x64**：[Gitee 下载（国内推荐）](https://gitee.com/oneopcai/desktop/raw/main/OneOPCAI-Clipper-Desktop-0.2.3-linux-amd64.zip) · [GitHub 下载](https://raw.githubusercontent.com/oneopcai/desktop/main/OneOPCAI-Clipper-Desktop-0.2.3-linux-amd64.zip)
  SHA-256：`aab1a31063b446cc7bc3ff40200fdfe09e0498c759ac3c93e72bf99a75a739a6`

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

```text
oneopcai-clipper download "<抖音作品链接或分享文本>"
oneopcai-clipper comments "<抖音作品链接或分享文本>"
oneopcai-clipper profile "<抖音主页链接、分享文本或 sec_uid>"   # 默认且最多 18 条
oneopcai-clipper history
oneopcai-clipper status
```

详细步骤见包内 `安装教程.html`、`Chrome 与配套组件准备.md` 和 `使用说明.txt`。macOS 首次运行若被系统拦截，请按系统提示在「隐私与安全性」中允许。

## 升级

下载新版发布包解压覆盖，重新运行 `setup`，再按安装教程确认浏览器插件已更新。升级前可先运行 `oneopcai-clipper stop` 停止常驻。

## 文件与记录

默认品牌目录：Windows 为 `%USERPROFILE%\oneopcai`，其他系统为 `~/oneopcai`。视频、评论和主页快照保存在 `clipper-downloads`；任务记录位于 `clipper-data/history.sqlite3`。

## 浏览器插件单独下载

只需要浏览器插件时，见 [browser-extension](https://gitee.com/oneopcai/browser-extension)（[GitHub](https://github.com/oneopcai/browser-extension)）。

## 使用声明

OneOPCAI Clipper 浏览器插件与 OneOPCAI Clipper Desktop 由 OneOPCAI 一人AI突围开发，仅供个人学习和研究使用。

请在合法、获授权的范围内保存和使用作品及相关数据。作品或评论在页面上公开可见，并不代表获得转载、传播或商用授权。未经权利人许可且无法律依据时，请勿转载、出售、公开分享或以其他方式传播他人的作品。导出的评论、回复及其中的个人信息也应妥善保管，避免未经授权披露或转发。

请遵守适用法律和来源平台的使用规则，并尊重著作权、隐私及其他合法权益。
