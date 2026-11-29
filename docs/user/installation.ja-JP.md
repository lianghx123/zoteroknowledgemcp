# インストールと更新

[XPI をダウンロード](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi){ .md-button .md-button--primary }
[SHA-256 チェックサム](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/SHA256SUMS){ .md-button }

[リリースノートとすべてのバージョン](https://github.com/lianghx123/zoteroknowledgemcp/releases)

## 必要な環境

Zotero 10.0.x を先にインストールしてください。プラグインのインストールに必要なのは Zotero と XPI です。文献の処理にはローカルの PDF と解析サービスの API 認証情報を用意します。 [API 認証情報の取得](api-credentials.md)

## Zotero に XPI をインストールする

![XPI ファイルをプラグイン管理画面でインストールし、Zotero 設定の Knowledge MCP を開くまでの図](assets/showcase/install-route.png)

1. **ダウンロードする。** [`zotero-knowledge-mcp.xpi`](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi) をダウンロードフォルダーなどに保存します。GitHub リリースの配布ファイルから、拡張子が `.xpi` のファイルを選びます。
2. **プラグイン管理画面を開く。** Zotero デスクトップで **ツール → プラグイン** を選び、管理画面の上部にある歯車アイコンをクリックします。
3. **インストールするファイルを選ぶ。** **ファイルからプラグインをインストール…** を選び、ダウンロードした XPI を開いて確認します。再起動を求められた場合は、Zotero を再起動します。
4. **インストールを確認する。** 一覧で **Zotero Knowledge MCP** を探します。Windows と Linux では **編集** メニューから、macOS では **Zotero** メニューから設定を開き、**Knowledge MCP** を選びます。

設定画面が開けばインストール完了です。初期状態では文書解析、意味検索、MCP は無効です。[API 認証情報の取得](api-credentials.md)から[最初の文献の処理](quick-start.md)へ進みます。

インストールできない場合は、`.xpi` 拡張子、Zotero のバージョン、以下のチェックサムを確認してください。詳しくは[トラブルシューティング](troubleshooting.md)を参照してください。

## ダウンロードの確認

同じリリースの `SHA256SUMS` を取得し、XPI のハッシュを次の出力と比較します。

```powershell
Get-FileHash .\zotero-knowledge-mcp.xpi -Algorithm SHA256
```

macOS では `shasum -a 256 zotero-knowledge-mcp.xpi`、Linux では `sha256sum zotero-knowledge-mcp.xpi` を使います。

## 安全な更新

1. Zotero を終了し、`knowledgemcp/` を含むデータディレクトリ全体を外部の場所にバックアップします。
2. 更新先のリリースノートを読み、同じ手順で XPI をインストールします。
3. ライブラリと処理済み文献を確認するまでバックアップを保持します。

プレビュー版のインストールと更新は常に手動です。自動更新は検証済みの安定版だけを対象とし、インストールは Zotero 自身の更新設定に従います。安定版の公開がなければフィードは空のままです。古い XPI を入れてもデータベースは旧スキーマに戻りません。古い版が新しいスキーマを拒否する場合、互換性のある外部バックアップが必要です。

無効化やアンインストールではデータは保持されます。Zotero のデータディレクトリをリセット・変更する前に[データとプライバシー](privacy.md)を確認してください。
