# 處理第一篇文獻

先安裝外掛，再選一篇能在 Zotero 開啟的本機 PDF。結構化閱讀與關鍵字搜尋需要 PaddleOCR 或 MinerU 的解析 API 憑據，擇一即可。若要使用語意搜尋，還需要阿里雲百煉的向量化 API Key。擷取時會把所選 PDF 傳給解析服務。 [安裝外掛](installation.md) · [申請 API 憑據](api-credentials.md)

![首次使用示意圖，從本機 PDF 經過匯入和擷取，再到 Markdown 閱讀器](assets/showcase/first-paper-route.png)

## 1. 設定並儲存解析服務

開啟 **Zotero 設定 → Knowledge MCP → 文件解析**。在**解析器**選擇 **PaddleOCR (PaddleOCR VL-1.6)** 或 **MinerU (VLM)**，把對應憑據貼到 **API 金鑰**，保留預設端點，勾選**啟用解析**，再點選**儲存**。

看到儲存成功的提示後再繼續。端點與憑據見[設定服務](configuration.md)。

## 2. 從 Zotero 文獻清單新增一篇文獻

在 Zotero 的一般文獻清單中以滑鼠右鍵點選該項目，選擇**新增至知識庫**。文獻會加入預設知識庫，符合條件的 PDF 進入解析佇列。要指定其他知識庫或資料夾，請使用帶省略號的**新增至知識庫…**。

## 3. 等待內文擷取完成

展開 Zotero 左側欄的**我的知識庫**，選取**匯入任務**。點選文獻的任務，查看**擷取文獻內容**。內文儲存後即可閱讀及文字搜尋。語意索引可依需求設定。

若沒有任務，確認 PDF 已下載至本機，並已啟用和儲存解析設定。若擷取失敗，開啟任務詳情、處理錯誤後重試。詳見[疑難排解](troubleshooting.md)。

## 4. 開啟 PDF 並點選 M

在 Zotero 開啟剛處理的同一份 PDF，點選閱讀器工具列側欄按鈕旁的 **M**。若擷取完成前已開啟 PDF，請關閉再重新開啟。Markdown 窗格會顯示章節標題與擷取內文。

[![標題、摘要與章節目錄，以及右側的原始 PDF 第 1 頁](assets/showcase/react-overview.png)](assets/showcase/react-overview.png)

左側是擷取後的 Markdown，右側是原始 PDF。 [ReAct (Yao 等，arXiv v3)](https://arxiv.org/abs/2210.03629v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

點選一個目錄標題，或從搜尋側欄查找內文中的詞語。詳見[閱讀與編輯](reader.md)。

## 5. 跨文獻搜尋或連線用戶端

使用[文字檢索](search.md)在知識庫中查找段落。若要按語意搜尋，請[設定嵌入服務](configuration.md)並等待索引完成。若要在本機 AI 應用程式使用知識庫，請[設定 MCP 連線](mcp.md)。
