# AI クライアントの接続

MCP では認可済みクライアントが文献発見、文章検索、構造化内容の読取り、明示的に許可された注釈・要約の書込みを行えます。認証付き Streamable HTTP（応答は SSE のみ）で 16 ツールを提供します。旧式の分離した HTTP+SSE エンドポイントはありません。

## アクセスを有効化

1. **Zotero 設定 → Knowledge MCP → MCP 接続**を開きます。
2. ローカル MCP を有効化して適用します。初期アドレスは `http://127.0.0.1:23126/mcp/knowledge` ですが、実際の設定に従ってください。
3. **新規トークン**を選び、名前とアクセスを許可するライブラリーを指定します。下の例を試すには **探索と検索** と **文献を読む** を選びます。注釈と要約の書き込みには個別の権限があります。
4. シークレットをすぐにコピーします。一度しか表示されず、復元できません。
5. クライアントのリモート・HTTP MCP 設定にアドレスと Bearer トークンを登録します。Zotero を起動し、PC をスリープさせないでください。

有効期限は 30、90、180、365 日から選べます。名前、ライブラリ、権限の変更はシークレットと期限を保持します。不要時は失効させてください。既存接続でも、その後のリクエストに失効が適用されます。

## Codex の例

クライアント起動環境に `ZOTERO_KNOWLEDGE_MCP_TOKEN` を設定し、実行します。

```sh
codex mcp add zotero-knowledge --url http://127.0.0.1:23126/mcp/knowledge --bearer-token-env-var ZOTERO_KNOWLEDGE_MCP_TOKEN
```

設定画面にはアドレスと対応コマンドのコピー操作もあります。ポート変更時は URL を合わせてください。環境変数はクライアントの手順に従い、トークンをスクリーンショット、リポジトリ、問題報告に含めないでください。

## ReAct をエージェントから調べる

[Yao らの ReAct](https://arxiv.org/abs/2210.03629v3) を許可済みのライブラリーに追加し、抽出完了を待ちます。Zotero を起動したまま、接続済みのクライアントに次のように尋ねます。

> Zotero で Yao らの ReAct を探してください。第 4 節を読み、ALFWorld と WebShop での ReAct と Act の結果を比較し、それぞれの出典となる表を示してください。

表 3 では ALFWorld の 6 試行中の最高結果が ReAct で 71%、Act で 45% です。表 4 では WebShop の成功率がそれぞれ 40.0% と 30.1% です。どちらも arXiv v3 PDF の 8 ページにあります。

[![ALFWorld と WebShop の結果を Markdown の表として表示し、PDF の 8 ページにある表 3 と表 4 と対照](assets/showcase/react-results.png)](assets/showcase/react-results.png)

左側に抽出した Markdown、右側に元の PDF が表示されます。 [ReAct (Yao ら、arXiv v3)](https://arxiv.org/abs/2210.03629v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## 接続範囲

Zotero の実行中、同じ PC のループバック接続だけを受け付けます。公開 HTTPS、アカウント式遠隔アクセス、リレー・クラウド接続は未提供です。クラウド側のクライアントは PC のループバックへ直接接続できません。許可したクライアントは対象データを取得し、自身のモデルサービスに送る場合があります。

ツール構造と互換性は [MCP 開発者リファレンス](https://github.com/lianghx123/zoteroknowledgemcp/blob/main/docs/development/mcp.md)を参照してください。
