# 安裝與升級

[下載 XPI 外掛](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi){ .md-button .md-button--primary }
[SHA-256 驗證檔案](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/SHA256SUMS){ .md-button }

[發行說明與所有版本](https://github.com/lianghx123/zoteroknowledgemcp/releases)

## 使用要求

先安裝 Zotero 10.0.x。安裝外掛只需要 Zotero 和 XPI。準備處理文獻時，再備妥本機 PDF 和解析服務的 API 憑據。 [申請 API 憑據](api-credentials.md)

## 在 Zotero 安裝 XPI

![安裝示意圖，從 XPI 檔案經附加元件管理頁進入 Zotero 設定中的 Knowledge MCP](assets/showcase/install-route.png)

1. **下載檔案。** 將 [`zotero-knowledge-mcp.xpi`](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi) 儲存到容易找到的位置，例如「下載」資料夾。在 GitHub 發行附件中，選擇以 `.xpi` 結尾的檔案。
2. **開啟附加元件管理。** 在 Zotero 桌面應用程式選擇**工具 → 附加元件**，再點選管理畫面上方的齒輪。
3. **選擇安裝檔。** 點選**從檔案安裝附加元件…**，選取下載的 XPI 並依提示確認。若 Zotero 要求重新啟動，請依提示操作。
4. **確認安裝完成。** 在附加元件清單找到 **Zotero Knowledge MCP**。Windows 與 Linux 從**編輯 → 設定**進入，macOS 從 **Zotero → 設定**進入，再選取 **Knowledge MCP**。

設定頁可開啟即表示安裝完成。新安裝預設關閉解析、語意檢索和 MCP。接著先[申請 API 憑據](api-credentials.md)，再[處理第一篇文獻](quick-start.md)。

若 Zotero 拒絕安裝，請檢查附檔名是否為 `.xpi`、Zotero 版本是否相符，並按下方說明驗證檔案。更多問題見[疑難排解](troubleshooting.md)。

## 驗證下載檔案

從同一釋出頁下載 `SHA256SUMS`，將其中的 XPI 雜湊與以下指令的輸出比較：

```powershell
Get-FileHash .\zotero-knowledge-mcp.xpi -Algorithm SHA256
```

macOS 使用 `shasum -a 256 zotero-knowledge-mcp.xpi`；Linux 使用 `sha256sum zotero-knowledge-mcp.xpi`。

## 安全升級

1. 關閉 Zotero，在外部位置備份完整資料目錄，包括 `knowledgemcp/` 子目錄。
2. 閱讀目標版本的發行說明，再按照相同步驟安裝其 XPI。
3. 檢查知識庫和已處理文獻後，再決定何時清理備份。

預覽版一律手動安裝與升級。自動更新管道僅提供已驗證的正式版；Zotero 本身的自動更新設定決定是否安裝可用的正式更新。尚無正式發布時，更新來源維持空白。安裝舊 XPI 不會降級外掛資料庫；舊版本可能拒絕較新的結構，復原需要相容的外部備份。

停用或移除外掛會保留已存資料。重設或切換 Zotero 資料目錄前，請閱讀[資料與隱私](privacy.md)。
