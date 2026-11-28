# 开发记录 / Development Log

本文档根据仓库现有 Git 提交、项目配置及源代码整理。原始提交历史保留不变，日期采用 UTC。未从历史记录确认的版本号和测试结果不作推测。

## 2026-10-30 — 可视化界面

提交：[fd25dd9](https://github.com/Darkspace-As/web-to-markdown-scripting/commit/fd25dd9f5e5b87d2bc786d38fa4a671d7162e0af)

原始提交说明：Add visual UI for URL extraction and Markdown preview

- 新增网页 URL 输入与正文提取界面。
- 增加文章信息、正文质量评分与 Markdown 文本预览。
- 支持复制、保存、复制并保存三种输出方式。

## 2026-10-29 — 初始提交

提交：[ec3fbf8](https://github.com/Darkspace-As/web-to-markdown-scripting/commit/ec3fbf8bc0578f8e26786f22d8b8163475d9cacf)

原始提交说明：Initial release: web to Markdown Scripting script

- 建立网页正文提取与 Markdown 转换脚本。

## 当前代码状态（配置版本 1.1.0）

- 通过 Scripting WebScraper 请求网页 HTML。
- 使用正则表达式清理噪声、提取元数据并选择正文候选区域。
- 支持 URL、文本意图输入与快捷指令参数。
- 支持 Markdown 剪贴板输出及本地文件保存。
- 尚未实现完整 HTML 到 Markdown 的结构化转换、媒体附件归档及站点专用适配器。
- 仓库暂无独立自动化测试文件；真机运行、分享菜单和快捷指令兼容性尚未在本次文档维护中验证。

## 2026-11-29 — 项目文档建设

- 新建 README，介绍项目定位、功能、使用方式、技术架构及已知限制。
- 将历史开发记录独立整理至本文件。
- 本次仅更新文档，不修改源代码或版本配置。

完整历史：[Git 提交记录](https://github.com/Darkspace-As/web-to-markdown-scripting/commits/main)。
