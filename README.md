# mask-read

> 在 VS Code 里读书：书籍放在书架，章节在侧栏切换，当前阅读行显示在窗口底部。

`mask-read` 是一款 VS Code 阅读扩展，可阅读本地书籍，也可通过 Legado 书源搜索在线书籍。用快捷键逐行、逐章阅读，继续工作时无需切换到另一个阅读器。

[![Visual Studio Marketplace Version](https://img.shields.io/visual-studio-marketplace/v/builder0615.mask-read?label=VS%20Code%20Marketplace)](https://marketplace.visualstudio.com/items?itemName=builder0615.mask-read)
[![GitHub Release](https://img.shields.io/github/v/release/Builder0615/mask-book?label=GitHub%20Release)](https://github.com/Builder0615/mask-book/releases/latest)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[安装扩展](https://marketplace.visualstudio.com/items?itemName=builder0615.mask-read) · [下载最新 VSIX](https://github.com/Builder0615/mask-book/releases/latest) · [查看所有版本](https://github.com/Builder0615/mask-book/releases)

![mask-read 在 VS Code 侧栏管理书架和章节，并在状态栏显示当前阅读行](docs/images/reader-overview.png)

<p align="center"><sub>界面示意图 · 书架、章节目录和状态栏阅读行</sub></p>

## 快速开始

1. 从 [VS Code Marketplace 安装 mask-read](https://marketplace.visualstudio.com/items?itemName=builder0615.mask-read)，或在终端运行 `code --install-extension builder0615.mask-read`。
2. 点击活动栏里的 **mask-read** 图标打开书架，点击书架标题栏的 **添加** 按钮，选择一本本地书籍或一个目录。
3. 在 **章节目录** 中选择章节。打开书籍后，当前阅读行会显示在 VS Code 窗口底部的状态栏。

在线阅读：在书源管理中导入 Legado 书源或订阅源，再点击书架标题栏的搜索按钮，输入书名或作者即可查找。

## 在编辑器里逐行阅读

书架、章节和书源都集中在 VS Code 侧栏。打开书籍后，状态栏显示当前章节的正文行；长行会分段展示，按快捷键继续阅读。点击目录项则从对应章节开头开始。

| 操作 | 默认快捷键 |
| --- | --- |
| 上一行 / 下一行 | `Alt + ←` / `Alt + →` |
| 上一章 / 下一章 | `Alt + ↑` / `Alt + ↓` |
| 显示 / 隐藏阅读行 | `Alt + Space` |

三个快捷键的修饰键可在设置中分别改为 `Ctrl`（macOS 为 `Command`）、`Shift` 或组合键。翻行跨过章节边界时会继续到相邻章节；换章快捷键会定位到目标章节开头。

## 本地书架与在线书源

本地文件和在线书籍都可以加入书架。书架记录用于快速切换最近阅读的内容；从书架移除记录不会删除磁盘上的原文件。选择目录时会递归查找支持的书籍格式。

![mask-read 的书源管理和在线搜索流程示意图](docs/images/source-workflow.png)

<p align="center"><sub>界面示意图 · 导入书源、搜索在线书籍并按需读取章节</sub></p>

书源管理面板支持：

- 导入 Legado 书源 JSON：可输入 HTTP(S) 地址、本地文件路径或直接粘贴 JSON。
- 导入订阅源：保存订阅名称和地址，支持刷新、重命名和删除。
- 启用、停用、全选或批量删除书源；搜索时只请求已启用的文本书源。
- 搜索结果加入书架后，在线正文会在首次打开章节时加载。

扩展兼容 Legado 声明式规则，包括请求头、GET/POST、CSS、XPath、JSONPath、模板拼接与回退，以及 `##` 正则清洗。书源中的任意 JavaScript、登录界面、CookieJar、WebView JS 和音频源不会执行，因此部分依赖这些能力的书源可能无法使用。

## 支持的文件格式

| 类型 | 格式 | 说明 |
| --- | --- | --- |
| 电子书 | EPUB、FB2 | 读取目录并按章节阅读。 |
| 文档 | PDF、DOCX、ODT | PDF 提取文字；DOCX 和 ODT 读取段落文本。 |
| 纯文本 | TXT、TEXT、NOVEL、LOG | 支持 UTF-8、UTF-16、GB18030/GBK 编码识别。 |
| 标记文本 | Markdown、RST、AsciiDoc、Org、HTML、HTM、XHTML、XML | 按文本读取；HTML/XML 会提取正文并识别章节标题。 |
| 其他文本 | RTF、SRT、VTT、ASS、SSA | 作为文字内容快速阅读。 |

扫描版 PDF 需要 OCR，当前版本不会识别图片文字，也不会还原复杂排版。MOBI、AZW 等需要专用二进制解码的格式暂不支持。Markdown 等格式会保留原始标记。

## 设置

在 VS Code 设置中搜索 `maskRead`：

| 设置项 | 默认值 | 作用 |
| --- | --- | --- |
| `maskRead.textEncoding` | `auto` | 文本文件编码；中文 TXT 显示乱码时可尝试 `gb18030`。 |
| `maskRead.maxRecentBooks` | `12` | 最近书籍数量，可设为 1–30。 |
| `maskRead.statusBarMaxLength` | `72` | 状态栏每段显示的最大字符数；超长行可继续翻行查看。 |
| `maskRead.shortcut.lineModifier` | `alt` | 翻行快捷键的修饰键，基础键为左右方向键。 |
| `maskRead.shortcut.chapterModifier` | `alt` | 换章快捷键的修饰键，基础键为上下方向键。 |
| `maskRead.shortcut.toggleModifier` | `alt` | 显示/隐藏阅读行的修饰键，基础键为空格。 |
| `maskRead.onlineSearchMaxSources` | `12` | 每次搜索最多请求的已启用文本书源数，可设为 1–100。 |
| `maskRead.onlineRequestTimeoutMs` | `15000` | 在线书源单次请求超时，单位为毫秒。 |

## 下载与安装

- **插件市场：**[Visual Studio Marketplace — mask-read](https://marketplace.visualstudio.com/items?itemName=builder0615.mask-read)。可在 VS Code 扩展面板中搜索 `mask-read` 并安装，市场会提供已发布的扩展版本。
- **GitHub Release：**[下载最新 VSIX 安装包](https://github.com/Builder0615/mask-book/releases/latest)。下载 `mask-read-版本号.vsix` 后，在扩展面板选择 **从 VSIX 安装…**；也可运行 `code --install-extension ./mask-read-版本号.vsix`。

## 开源协议

[MIT License](LICENSE)
