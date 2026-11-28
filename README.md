<div align="center">

# Web to Markdown for Scripting

**网页转 Markdown · 轻量化的 iOS 网页正文提取与笔记归档工具**

![Platform](https://img.shields.io/badge/Platform-iOS-000000?style=flat-square)
![Runtime](https://img.shields.io/badge/Runtime-Scripting-3478F6?style=flat-square)
![Language](https://img.shields.io/badge/Language-TypeScript-3178C6?style=flat-square)
![Format](https://img.shields.io/badge/Output-Markdown-555555?style=flat-square)
![Version](https://img.shields.io/badge/Version-1.1.0-3478F6?style=flat-square)

[项目介绍](#项目介绍) · [功能概览](#功能概览) · [快速开始](#快速开始) · [开发记录](docs/CHANGELOG.md)

</div>

---

## 项目介绍

Web to Markdown for Scripting 是一款运行于 iOS Scripting 环境的网页正文提取工具。它将网页中的标题、作者、发布日期、摘要及正文整理为 Markdown 文本，便于阅读、保存、分享和建立个人知识库。

无需部署独立服务器或安装独立 IPA。既可以通过可视化界面操作，也可通过 Scripting 的 Intent 接收网页链接，实现快捷指令工作流。

## 功能概览

| 模块 | 功能 | 状态 |
| --- | --- | --- |
| 网页输入 | 手动输入 HTTP / HTTPS URL | 已实现 |
| 分享与自动化 | URL、文本及快捷指令参数接收 | 已接入，待真机验证 |
| 正文提取 | 清理导航、脚本等噪声，筛选正文候选区域 | 已实现 |
| 元数据 | 标题、作者、发布日期、摘要 | 已实现，取决于网页内容 |
| 质量评分 | 1–100 的启发式候选评分，无候选时为 0 | 已实现 |
| 内容预览 | 文章信息及 Markdown 源文本预览 | 已实现 |
| 剪贴板 | 复制 Markdown 文本 | 已接入 |
| 文件保存 | 输出 UTF-8 文本形式的 .md 文件 | 已接入 |
| 富文本转换 | 保留原始标题层级、列表、链接、表格与代码块 | 尚未完整支持 |
| 媒体归档 | 图片、视频及附件保存 | 未实现 |
| 站点适配 | 社交平台专用解析与登录状态管理 | 未实现 |

上述状态来自源代码检查，尚未重新进行真机运行或兼容性测试。

## 快速开始

### 环境要求

- iPhone 或 iPad，已安装 Scripting。
- 可运行 TypeScript / TSX 并支持 WebScraper、Intent、FileManager 等相关 API 的 Scripting 环境。
- 正常的网络连接。

### 安装

1. 从 [GitHub 下载项目 ZIP](https://github.com/Darkspace-As/web-to-markdown-scripting/archive/refs/heads/main.zip)。
2. 解压后，将包含 `script.json`、`index.tsx`、`intent.tsx` 和 `extractor.ts` 的完整目录导入 Scripting 的脚本目录。
3. 在 Scripting 中打开「网页转 Markdown」项目。

不同版本 Scripting 的导入菜单可能有所区别。

### 方式一：可视化界面

1. 输入完整网页 URL。
2. 点击「提取正文」，等待处理。
3. 查看文章信息、质量评分和 Markdown 预览。
4. 选择「复制并保存」「只复制」或「只保存」。
5. 点击「输出 Markdown」。

### 方式二：分享菜单与快捷指令

脚本配置声明支持 URL 和文本意图输入。通过 Scripting 的分享入口或快捷指令传入网页链接，由 `intent.tsx` 接收并执行提取。

Intent 模式会将 Markdown 保存至脚本文档目录，并将 Markdown 文本返回给调用方；具体分享菜单和快捷指令操作取决于所安装的 Scripting 版本。

### 输出位置

| 模式 | 保存路径 |
| --- | --- |
| 可视化界面 | `FileManager.documentsDirectory/<文章标题>-YYYY-MM-DD.md` |
| Intent | `FileManager.documentsDirectory/<文章标题>.md` |
| 剪贴板 | 可视化界面的复制选项 |

文件名会过滤常见非法字符并限制标题长度。同名文件没有自动编号或冲突处理，请注意避免覆盖已有笔记。

保存后的 Markdown 可手动导入 Obsidian 或其他支持 Markdown 的笔记应用。当前没有直接同步至 Obsidian Vault 的功能。

## 输出示例

以下为虚构示例，仅用于展示输出结构：

```markdown
# 如何建立个人知识库

作者：示例作者
日期：2026-10-30
> 记录、整理和复用知识的方法。

这是提取后的文章正文第一段。

这是提取后的文章正文第二段。
```

原始 URL 保存在内部 Article 数据对象中，但当前不会自动写入 Markdown 文档。

## 技术架构

```mermaid
flowchart TD
    A[手动输入 URL] --> C[WebScraper]
    B[分享或快捷指令] --> C
    C --> D[HTML 清理与元数据提取]
    D --> E[正文候选评分与筛选]
    E --> F[生成 Markdown 文本]
    F --> G[预览与剪贴板]
    F --> H[本地 Markdown 文件]
    F --> I[Intent 文本返回]
```

正文提取使用基于正则表达式的启发式算法，综合文本长度、段落数量、标点、链接和噪声词评分选择正文候选区域。评分不是准确率或完整性的保证。

## 项目结构

```text
web-to-markdown-scripting/
├── index.tsx          # 可视化界面、提取与输出
├── intent.tsx         # 分享及快捷指令输入
├── extractor.ts       # HTML 解析、正文评分与 Markdown 生成
├── script.json        # Scripting 项目配置
├── docs/
│   └── CHANGELOG.md   # 历史开发记录
└── README.md
```

## 已知限制

- 当前主要生成纯文本段落式 Markdown，并非完整的 HTML 到 Markdown 转换器。
- 原始图片、视频、超链接、表格、富文本样式和附件不会被完整保留。
- 短段落、复杂嵌套结构可能丢失；无正文候选时会使用最多 12,000 个字符的清理后文本作为回退。
- 登录限制、付费墙、动态渲染和反爬策略可能影响提取结果；没有针对各平台的专用适配。
- 当前未实现批量处理、历史管理、自动同步及独立自动化测试。

## 数据与隐私

项目通过 Scripting WebScraper 获取目标网页，不要求配置第三方 AI API 密钥。输出使用本地文档目录和系统剪贴板，当前源代码未实现自建后端上传、云同步或用户账号管理。

使用者应遵守网站服务条款及版权要求，仅保存有权访问的内容。请勿在未经授权的情况下传播私人或受版权保护的资料。

## 开发与维护

后续可围绕结构化 Markdown 转换、媒体引用、站点适配、文件命名冲突处理、Obsidian 工作流和测试覆盖进行完善。以上为建议方向，不属于当前已完成功能。

| 文档 | 内容 |
| --- | --- |
| [CHANGELOG.md](docs/CHANGELOG.md) | 开发记录与版本历史 |
| [提交历史](https://github.com/Darkspace-As/web-to-markdown-scripting/commits/main) | 原始 Git 提交记录 |
| [Issues](https://github.com/Darkspace-As/web-to-markdown-scripting/issues) | 问题反馈与功能建议 |

## 许可证

当前仓库未包含许可证文件。公开可见不代表已授权无限制复制、修改或再分发。

---

<div align="center">

**Web to Markdown for Scripting**

TypeScript · iOS · Markdown · Local-first

</div>
