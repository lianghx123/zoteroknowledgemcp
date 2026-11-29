# 連線 AI 用戶端

MCP 允許授權用戶端發現文獻、檢索片段、讀取結構化內容，並執行明確授權的批註或摘要寫入。外掛透過帶認證的 Streamable HTTP 提供 16 個工具，回應僅使用 SSE，不提供舊式獨立 HTTP+SSE 端點。

## 啟用存取

1. 開啟 **Zotero 設定 → Knowledge MCP → MCP 連線**。
2. 啟用本機 MCP 並套用設定。預設地址為 `http://127.0.0.1:23126/mcp/knowledge`，以設定中實際地址為準。
3. 選取**新增權杖**、輸入名稱，再選擇用戶端可存取的知識庫。若要試用下方範例，請勾選**探索與檢索**與**閱讀文獻**。批註與摘要寫入各有獨立權限。
4. 立即複製權杖秘密值；它僅顯示一次，無法找回。
5. 在用戶端的遠端或 HTTP MCP 設定中填入地址和 Bearer 權杖。保持 Zotero 執行且電腦喚醒。

權杖有效期可選 30、90、180 或 365 天。編輯名稱、知識庫或權限不會改變秘密值和到期時間；不再需要時撤銷。撤銷適用於後續請求，也包括已有連線。

## Codex 示例

在啟動用戶端的環境中設定 `ZOTERO_KNOWLEDGE_MCP_TOKEN`，然後執行：

```sh
codex mcp add zotero-knowledge --url http://127.0.0.1:23126/mcp/knowledge --bearer-token-env-var ZOTERO_KNOWLEDGE_MCP_TOKEN
```

外掛設定中也提供地址和匹配指令的複製按鈕。修改連接埠後請同步調整 URL。環境變數的設定方式以用戶端文件為準，不要把權杖放進截圖、原始碼儲存庫或問題報告。

## 使用《ReAct》試做一次搜尋與閱讀

把 [Yao 等人的《ReAct》](https://arxiv.org/abs/2210.03629v3) 加入已授權的知識庫，等待擷取完成。保持 Zotero 執行，向已連線的用戶端提問：

> 請在 Zotero 中找出 Yao 等人的《ReAct》。讀取第 4 節，比較 ReAct 和 Act 在 ALFWorld 及 WebShop 的表現，並標明各項結果出自哪一張表。

表 3 中，ALFWorld 六次試驗的最佳結果是 ReAct 71%、Act 45%。表 4 中，WebShop 的成功率分別為 40.0% 和 30.1%。兩張表都在 arXiv v3 PDF 第 8 頁。

[![ALFWorld 和 WebShop 的結果以 Markdown 表格顯示，右側對照原始 PDF 第 8 頁的表 3 與表 4](assets/showcase/react-results.png)](assets/showcase/react-results.png)

左側是擷取後的 Markdown，右側是原始 PDF。 [ReAct (Yao 等，arXiv v3)](https://arxiv.org/abs/2210.03629v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## 連線範圍

監聽器僅在 Zotero 執行時接受同機迴環存取。目前不支援公網 HTTPS、帳號遠端存取或中繼、雲連線。遠端雲用戶端不能直接存取本機迴環地址。授權用戶端可讀取權杖範圍內的資料，也可能將取回內容傳送給自己的模型服務。

工具結構及套用相容性詳見[開發者 MCP 參考](https://github.com/lianghx123/zoteroknowledgemcp/blob/main/docs/development/mcp.md)。
