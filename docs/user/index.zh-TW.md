# Zotero Knowledge MCP

在 Zotero 閱讀結構化論文，讓 AI Agent 透過 MCP 查閱同一份文獻知識庫。外掛將選定的 PDF 整理為可依章節、圖表和文字區塊讀取的本機知識庫。

[結構化閱讀](#structured-reading) · [連線 Agent](#connect-agent) · [安裝與 API](#install-and-api)

**目前版本：0.2.0-preview.1。** 需要 Zotero **10.0.x**。原生驗收使用 Windows 和 Zotero 10.0.6–10.0.8；macOS、Linux 的同等驗收仍待完成。預覽版目前採用手動安裝與升級。

[下載 XPI 外掛](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi){ .md-button .md-button--primary }
[SHA-256 驗證檔案](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/SHA256SUMS){ .md-button }

[發行說明與所有版本](https://github.com/lianghx123/zoteroknowledgemcp/releases)

## 對照原始 PDF 閱讀結構化論文 { #structured-reading }

在 Zotero 的 PDF 閱讀器中點選 **M** 開啟 Markdown 窗格。從目錄跳到指定章節、查看圖表並與原始 PDF 核對。需要時可編輯並儲存修正。

左側是擷取後的 Markdown，右側是原始 PDF。 [ReAct (Yao 等，arXiv v3)](https://arxiv.org/abs/2210.03629v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

[![標題、摘要與章節目錄，以及右側的原始 PDF 第 1 頁](assets/showcase/react-overview.png)](assets/showcase/react-overview.png)

*標題、摘要與章節目錄，以及右側的原始 PDF 第 1 頁。*

[![Markdown 中的圖 1 與圖說，對照原始 PDF 第 2 頁的同一張圖](assets/showcase/react-reader.png)](assets/showcase/react-reader.png)

*Markdown 中的圖 1 與圖說，對照原始 PDF 第 2 頁的同一張圖。*

[![左側連續顯示同一段落，右側原始 PDF 在第 3 至 4 頁之間分頁](assets/showcase/react-cross-page.png)](assets/showcase/react-cross-page.png)

*左側連續顯示同一段落，右側原始 PDF 在第 3 至 4 頁之間分頁。*

[![ALFWorld 和 WebShop 的結果以 Markdown 表格顯示，右側對照原始 PDF 第 8 頁的表 3 與表 4](assets/showcase/react-results.png)](assets/showcase/react-results.png)

*ALFWorld 和 WebShop 的結果以 Markdown 表格顯示，右側對照原始 PDF 第 8 頁的表 3 與表 4。*

[![WebGPT 的文內引文已配對至參考文獻，右側是原始 PDF 第 9 頁的對應段落](assets/showcase/react-citation.png)](assets/showcase/react-citation.png)

*WebGPT 的文內引文已配對至參考文獻，右側是原始 PDF 第 9 頁的對應段落。*

[閱讀指南](reader.md)

## 讓 AI Agent 透過 MCP 查閱知識庫 { #connect-agent }

同一台電腦上的相容 Agent 可以搜尋經你授權的知識庫，找到論文後按章節或文字區塊讀取。傳回的 Markdown 含來源識別碼，可將段落追溯至原始論文。

[![透過 MCP 連接 Zotero 與 AI Agent](assets/showcase/mcp-overview.png)](assets/showcase/mcp-overview.png)

[MCP 連線](mcp.md) · [知識庫](knowledge-libraries.md) · [檢索](search.md)

## 安裝並閱讀第一篇文獻 { #install-and-api }

1. [安裝外掛](installation.md) — 在 Zotero 安裝 XPI，確認設定中出現 **Knowledge MCP**。
2. [申請 API 憑據](api-credentials.md) — 先準備 PaddleOCR 或 MinerU 的解析 API 憑據。若要使用語意搜尋，再準備阿里雲百煉的向量化 API Key。
3. [處理第一篇文獻](quick-start.md) — 設定一個解析服務，加入一篇有 PDF 的文獻，再點選 **M** 開啟 Markdown 內文。
4. [MCP 連線](mcp.md) — 需要 Agent 查閱文獻時，啟用 MCP 並連線至知識庫。

[設定語意檢索](configuration.md) · [資料與隱私](privacy.md) · [疑難排解](troubleshooting.md)

外掛作者：[lianghx123](https://github.com/lianghx123)。[原始碼與釋出版本](https://github.com/lianghx123/zoteroknowledgemcp)均可公開存取。
