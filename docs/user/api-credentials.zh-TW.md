# 申請 API 憑據

| 用途 | 需要準備 |
| --- | --- |
| 安裝外掛 | Zotero 與 XPI |
| 擷取 PDF 內文，用於結構化閱讀與關鍵字搜尋 | PaddleOCR 或 MinerU 的解析 API 憑據，擇一即可 |
| 依語意搜尋文獻 | 另外準備阿里雲百煉 API Key，用於向量化（文字嵌入） |

解析服務會收到所選的 PDF。嵌入服務會收到擷取後的文字與語意查詢。批次處理前請查閱供應商的額度與計費方式。[資料與隱私](privacy.md)

## PDF 解析 API

以下兩家擇一。在 Zotero 開啟**設定 → Knowledge MCP → 文件解析**，選取對應的解析器，再將憑據填入 **API 金鑰**。

### PaddleOCR

1. 登入[https://aistudio.baidu.com/paddleocr](https://aistudio.baidu.com/paddleocr)。
2. 開啟 [https://aistudio.baidu.com/account/accessToken](https://aistudio.baidu.com/account/accessToken)，建立並複製權杖。
3. 在 Zotero 選擇 **PaddleOCR (PaddleOCR VL-1.6)** 並貼上權杖，保留預設端點 `https://paddleocr.aistudio-app.com/api/v2/ocr/jobs`。

### MinerU

1. 登入 MinerU 並開啟 [Token 管理](https://mineru.net/apiManage/token)。
2. 建立並複製標準解析 API 的權杖。[MinerU API 文件](https://mineru.net/apiManage/docs)
3. 在 Zotero 選擇 **MinerU (VLM)** 並貼上權杖，保留預設 API 基底網址 `https://mineru.net/api/v4`。

啟用解析並儲存。在 Zotero 中對有本機 PDF 的文獻按右鍵，選擇**新增至知識庫**。開啟**匯入任務**，確認**擷取文獻內容**完成。[第一篇文獻指南](quick-start.md)

## 用於語意搜尋的向量化 API

1. 登入阿里雲。若有提示，開通百煉服務。
2. 按官方指引選擇區域及工作空間，建立並複製 API Key。外掛預設使用中國大陸（北京）端點。模型及端點必須與金鑰所在區域相容。[國際站申請說明](https://www.alibabacloud.com/help/en/model-studio/get-api-key) · [中國站申請說明](https://help.aliyun.com/zh/model-studio/get-api-key)
3. 在 **Zotero 設定 → Knowledge MCP → 模型與檢索**的嵌入設定貼上金鑰。預設模型為 `qwen3.7-text-embedding`，維度為 768，端點為 `https://dashscope.aliyuncs.com/compatible-mode/v1/embeddings`。請確認所在區域的模型可用性。[百煉嵌入文件](https://www.alibabacloud.com/help/en/model-studio/embedding)
4. 測試嵌入連線，成功後啟用模型服務並儲存套用。已解析的文獻可執行向量化，並等待索引完成。[服務設定](configuration.md)

若要連線 AI Agent，請另外在 Zotero 建立 MCP 存取權杖。[MCP 連線](mcp.md)
