# Zotero Knowledge MCP

在 Zotero 中阅读结构化论文，让 AI Agent 通过 MCP 查阅同一份文献知识库。插件把选中的 PDF 整理为可按章节、图表和文本块读取的本地知识库。

[结构化阅读](#structured-reading) · [连接 Agent](#connect-agent) · [安装与 API](#install-and-api)

**当前版本：0.2.0-preview.1。** 需要 Zotero **10.0.x**。原生验收使用 Windows 和 Zotero 10.0.6–10.0.8；macOS、Linux 的同等验收仍待完成。预览版目前采用手动安装与升级。

[下载 XPI 插件](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi){ .md-button .md-button--primary }
[SHA-256 校验文件](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/SHA256SUMS){ .md-button }

[发行说明与全部版本](https://github.com/lianghx123/zoteroknowledgemcp/releases)

## 对照原 PDF 阅读结构化论文 { #structured-reading }

在 Zotero 的 PDF 阅读器中点击 **M** 打开 Markdown 窗格。可以从目录跳到指定章节，查看图表并核对原 PDF。遇到解析错误时，可编辑并保存修正。

左侧是提取后的 Markdown，右侧是原 PDF。 [ReAct (Yao 等，arXiv v3)](https://arxiv.org/abs/2210.03629v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

[![标题、摘要和章节目录，与原 PDF 第 1 页并排显示](assets/showcase/react-overview.png)](assets/showcase/react-overview.png)

*标题、摘要和章节目录，与原 PDF 第 1 页并排显示。*

[![Markdown 中的图 1 和图注，与原 PDF 第 2 页的同一张图对照](assets/showcase/react-reader.png)](assets/showcase/react-reader.png)

*Markdown 中的图 1 和图注，与原 PDF 第 2 页的同一张图对照。*

[![左侧连续呈现同一段落，右侧原 PDF 在第 3 至 4 页之间分页](assets/showcase/react-cross-page.png)](assets/showcase/react-cross-page.png)

*左侧连续呈现同一段落，右侧原 PDF 在第 3 至 4 页之间分页。*

[![ALFWorld 和 WebShop 的实验结果以 Markdown 表格呈现，右侧对应原 PDF 第 8 页的表 3 和表 4](assets/showcase/react-results.png)](assets/showcase/react-results.png)

*ALFWorld 和 WebShop 的实验结果以 Markdown 表格呈现，右侧对应原 PDF 第 8 页的表 3 和表 4。*

[![WebGPT 的文内引文已匹配到参考文献条目，右侧为原 PDF 第 9 页的对应段落](assets/showcase/react-citation.png)](assets/showcase/react-citation.png)

*WebGPT 的文内引文已匹配到参考文献条目，右侧为原 PDF 第 9 页的对应段落。*

[阅读指南](reader.md)

## 让 AI Agent 通过 MCP 查阅知识库 { #connect-agent }

同一台电脑上的兼容 Agent 可以检索你授权的知识库，找到论文后按章节或文本块读取。返回的 Markdown 附有来源标识，便于把引用的段落追溯到原论文。

[![通过 MCP 连接 Zotero 和 AI Agent](assets/showcase/mcp-overview.png)](assets/showcase/mcp-overview.png)

[MCP 连接](mcp.md) · [知识库](knowledge-libraries.md) · [检索](search.md)

## 安装并读到第一篇文献 { #install-and-api }

1. [安装插件](installation.md) — 在 Zotero 中安装 XPI，确认设置里出现 **Knowledge MCP**。
2. [申请 API 凭据](api-credentials.md) — 先准备 PaddleOCR 或 MinerU 的解析 API 凭据。如果要用语义检索，再准备阿里云百炼的向量化 API Key。
3. [处理第一篇文献](quick-start.md) — 配置一个解析服务，添加一篇带 PDF 的文献，然后在阅读器中点击 **M** 打开 Markdown 正文。
4. [MCP 连接](mcp.md) — 需要 Agent 查阅文献时，启用 MCP 并连接知识库。

[配置语义检索](configuration.md) · [数据与隐私](privacy.md) · [故障排查](troubleshooting.md)

插件作者：[lianghx123](https://github.com/lianghx123)。[源码与发布版本](https://github.com/lianghx123/zoteroknowledgemcp)均可公开访问。
