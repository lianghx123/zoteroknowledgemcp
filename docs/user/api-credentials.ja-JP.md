# API 認証情報の取得

| やりたいこと | 用意するもの |
| --- | --- |
| プラグインをインストールする | Zotero と XPI |
| PDF から本文を抽出して読み、キーワードで検索する | PaddleOCR または MinerU の解析 API 認証情報 |
| 文献を意味から検索する | Alibaba Cloud Model Studio（Bailian）の埋め込み用 API キー |

解析サービスには選択した PDF が送られます。埋め込みサービスには抽出本文や意味検索のクエリが送られます。一括処理の前に、サービス側の利用枠と料金を確認してください。[データとプライバシー](privacy.md)

## PDF 解析 API

以下のうち一つを選びます。Zotero の **設定 → Knowledge MCP → 文書解析**で、先に解析サービスを選び、**API キー**に認証情報を入力します。

### PaddleOCR

1. [https://aistudio.baidu.com/paddleocr](https://aistudio.baidu.com/paddleocr)にログインします。
2. [https://aistudio.baidu.com/account/accessToken](https://aistudio.baidu.com/account/accessToken)を開き、アクセストークンを作成してコピーします。
3. Zotero で **PaddleOCR (PaddleOCR VL-1.6)** を選んで貼り付けます。既定の API エンドポイント `https://paddleocr.aistudio-app.com/api/v2/ocr/jobs` を使います。

### MinerU

1. MinerU にログインして [トークン管理](https://mineru.net/apiManage/token)を開きます。
2. 標準の解析 API 用トークンを作成してコピーします。[MinerU API のドキュメント](https://mineru.net/apiManage/docs)
3. Zotero で **MinerU (VLM)** を選んで貼り付けます。既定の API ベース URL `https://mineru.net/api/v4` を使います。

解析を有効にして保存します。Zotero でローカル PDF が添付された文献を右クリックし、**ナレッジベースに追加**を選びます。**インポートタスク**を開き、**文献の内容を抽出**の完了を確認します。[最初の文献を処理する](quick-start.md)

## 意味検索のための埋め込み API

1. Alibaba Cloud にログインし、案内が表示された場合は Model Studio（Bailian）を有効にします。
2. 公式ガイドに従ってリージョンとワークスペースを選び、API キーを作成してコピーします。プラグインの既定の接続先は中国（北京）です。キーと同じリージョンで利用できるモデルとエンドポイントを選んでください。[国際版のガイド](https://www.alibabacloud.com/help/en/model-studio/get-api-key) · [中国本土版のガイド](https://help.aliyun.com/zh/model-studio/get-api-key)
3. **設定 → Knowledge MCP → モデルと検索**の埋め込み設定にキーを入力します。既定値は `qwen3.7-text-embedding`、768 次元、接続先 `https://dashscope.aliyuncs.com/compatible-mode/v1/embeddings` です。利用するリージョンでのモデル提供状況を確認します。[Alibaba Cloud の埋め込みドキュメント](https://www.alibabacloud.com/help/en/model-studio/embedding)
4. 接続をテストしてからモデルサービスを有効にし、設定を保存して適用します。解析済みの文献はベクトル化を実行し、索引の完了を待ちます。[サービスの設定](configuration.md)

AI エージェントを接続する場合は、Zotero で MCP アクセストークンを別途作成します。[MCP 接続の設定](mcp.md)
