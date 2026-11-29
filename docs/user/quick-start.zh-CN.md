# 处理第一篇文献

先安装插件，再选一篇能在 Zotero 中打开的本地 PDF。结构化阅读和关键词检索需要 PaddleOCR 或 MinerU 的解析 API 凭据，任选一种。若要使用语义检索，还需准备阿里云百炼的向量化 API Key。提取时，选中的 PDF 会发送给解析服务商。 [安装插件](installation.md) · [申请 API 凭据](api-credentials.md)

![首次使用示意图，从本地 PDF 到导入、提取，再到 Markdown 阅读器](assets/showcase/first-paper-route.png)

## 1. 配置并保存一个解析服务

打开 **Zotero 设置 → Knowledge MCP → 文档解析**。在**解析器**中选择 **PaddleOCR (PaddleOCR VL-1.6)** 或 **MinerU (VLM)**。把对应服务的凭据粘贴到 **API 密钥**，保留默认接口地址，勾选**启用解析**，点击**保存**。

看到保存成功的提示后再继续。接口与凭据见[配置服务](configuration.md)。

## 2. 从 Zotero 文献列表添加一篇论文

在 Zotero 的普通文献列表里右键点击该条目，选择**添加到知识库**。文献会进入默认知识库，符合条件的 PDF 会进入解析队列。要自行选择知识库或文件夹，使用带省略号的**添加到知识库…**。

## 3. 在导入任务里等待正文提取完成

展开 Zotero 左侧栏的**我的知识库**，点击**导入任务**。选中这篇文献的任务，查看**提取文献内容**阶段。正文保存后就能阅读和做文本检索。语义索引可以之后再配置。

如果没有任务，检查 PDF 是否已下载到本机、解析是否已启用并保存。如果提取失败，打开任务详情，按错误提示处理后重试。更多情况见[故障排查](troubleshooting.md)。

## 4. 打开 PDF，点击 M

在 Zotero 中打开刚才处理的 PDF，点击阅读器工具栏里侧栏按钮旁的 **M**。如果 PDF 在提取结束前就已打开，先关闭再重新打开。Markdown 窗格应显示章节标题和提取的正文。

[![标题、摘要和章节目录，与原 PDF 第 1 页并排显示](assets/showcase/react-overview.png)](assets/showcase/react-overview.png)

左侧是提取后的 Markdown，右侧是原 PDF。 [ReAct (Yao 等，arXiv v3)](https://arxiv.org/abs/2210.03629v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

试着点击一处目录标题，或打开搜索侧栏，查找一个正文里出现的词。更多操作见[阅读与编辑](reader.md)。

## 5. 跨文献检索，或连接 AI 客户端

用[文本检索](search.md)跨文献查找片段。想按含义找文献时，[配置嵌入服务](configuration.md)并等待索引完成。想在本机 AI 应用里使用知识库时，[设置 MCP 连接](mcp.md)。
