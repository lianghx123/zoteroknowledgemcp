# Zotero Knowledge MCP

Zotero で構造化された論文を読み、同じ文献を AI エージェントからも参照できます。Zotero Knowledge MCP は選んだ PDF を見出し、表、図、テキストブロックを持つローカルのナレッジベースにまとめます。

[構造化された論文を読む](#structured-reading) · [エージェントを接続](#connect-agent) · [インストールと API](#install-and-api)

**現在のバージョン：0.2.0-preview.1。** Zotero **10.0.x** が必要です。ネイティブ環境での検証は Windows と Zotero 10.0.6–10.0.8 で行われており、macOS と Linux の同等の受け入れ検証は未完了です。このプレビュー版のインストールと更新は手動です。

[XPI をダウンロード](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi){ .md-button .md-button--primary }
[SHA-256 チェックサム](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/SHA256SUMS){ .md-button }

[リリースノートとすべてのバージョン](https://github.com/lianghx123/zoteroknowledgemcp/releases)

## 元の PDF と並べて構造化された論文を読む { #structured-reading }

Zotero の PDF リーダーで **M** をクリックすると Markdown ペインが開きます。目次から節に移動し、図表や抽出本文を元の PDF と見比べられます。必要な箇所を編集し、修正を保存できます。

左側に抽出した Markdown、右側に元の PDF が表示されます。 [ReAct (Yao ら、arXiv v3)](https://arxiv.org/abs/2210.03629v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

[![タイトル、要旨、目次を元の PDF の 1 ページと並べて表示](assets/showcase/react-overview.png)](assets/showcase/react-overview.png)

*タイトル、要旨、目次を元の PDF の 1 ページと並べて表示。*

[![Markdown の図 1 とキャプションを PDF の 2 ページにある同じ図と並べて表示](assets/showcase/react-reader.png)](assets/showcase/react-reader.png)

*Markdown の図 1 とキャプションを PDF の 2 ページにある同じ図と並べて表示。*

[![PDF の 3〜4 ページにまたがる段落を Markdown ではひと続きで表示](assets/showcase/react-cross-page.png)](assets/showcase/react-cross-page.png)

*PDF の 3〜4 ページにまたがる段落を Markdown ではひと続きで表示。*

[![ALFWorld と WebShop の結果を Markdown の表として表示し、PDF の 8 ページにある表 3 と表 4 と対照](assets/showcase/react-results.png)](assets/showcase/react-results.png)

*ALFWorld と WebShop の結果を Markdown の表として表示し、PDF の 8 ページにある表 3 と表 4 と対照。*

[![WebGPT の本文中の引用を参考文献と照合し、PDF の 9 ページにある該当箇所と並べて表示](assets/showcase/react-citation.png)](assets/showcase/react-citation.png)

*WebGPT の本文中の引用を参考文献と照合し、PDF の 9 ページにある該当箇所と並べて表示。*

[閲覧ガイド](reader.md)

## AI エージェントから MCP でナレッジベースを参照する { #connect-agent }

同じコンピューターで動く対応エージェントは、許可されたライブラリーを検索し、論文の特定の節やブロックを読めます。結果には Markdown と出典を識別する ID が含まれ、該当箇所を元の文献まで追跡できます。

[![MCP が Zotero と AI エージェントをつなぐ](assets/showcase/mcp-overview.png)](assets/showcase/mcp-overview.png)

[MCP 接続](mcp.md) · [ナレッジライブラリ](knowledge-libraries.md) · [検索](search.md)

## インストールして最初の文献を読む { #install-and-api }

1. [プラグインをインストール](installation.md) — Zotero に XPI をインストールし、設定に **Knowledge MCP** が表示されることを確認します。
2. [API 認証情報の取得](api-credentials.md) — PaddleOCR または MinerU の解析 API トークンを用意します。意味検索も使う場合は、Bailian の埋め込み用 API キーも用意します。
3. [最初の文献を処理](quick-start.md) — 解析サービスを設定して PDF を追加し、**M** をクリックして Markdown 本文を開きます。
4. [MCP 接続](mcp.md) — エージェントから参照したいときに MCP を有効にして、ライブラリーに接続します。

[セマンティック検索を設定](configuration.md) · [データとプライバシー](privacy.md) · [トラブルシューティング](troubleshooting.md)

作者：[lianghx123](https://github.com/lianghx123)。[ソースとリリース](https://github.com/lianghx123/zoteroknowledgemcp)は公開されています。
