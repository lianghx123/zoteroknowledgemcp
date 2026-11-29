# Install and upgrade

[Download XPI](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi){ .md-button .md-button--primary }
[SHA-256 checksum](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/SHA256SUMS){ .md-button }

[Release notes and all versions](https://github.com/lianghx123/zoteroknowledgemcp/releases)

## Requirements

Install Zotero 10.0.x first. You only need Zotero and the XPI for installation. Get a local PDF and a parser API credential when you are ready to process a paper. [Get API credentials](api-credentials.md)

## Install the XPI in Zotero

![Illustrated path from an XPI file through the plugin menu to Knowledge MCP in Zotero Settings](assets/showcase/install-route.png)

1. **Download.** Save [`zotero-knowledge-mcp.xpi`](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi) somewhere easy to find, such as Downloads. In the GitHub release assets, select the file ending in `.xpi`.
2. **Open the plugin manager.** In the Zotero desktop app, choose **Tools → Plugins**. Click the gear icon at the top of the plugin manager.
3. **Select the file.** Choose **Install Plugin From File…**, select the downloaded XPI, and confirm when prompted. Restart Zotero if it asks you to.
4. **Confirm installation.** Look for **Zotero Knowledge MCP** in the plugin list. Open **Edit → Settings** on Windows/Linux or **Zotero → Settings** on macOS and select **Knowledge MCP**.

If the settings pane opens, installation is complete. Parsing, semantic search and MCP are off on a fresh installation. [Get API credentials](api-credentials.md) · [Process your first document](quick-start.md)

If Zotero rejects the file, check its `.xpi` extension, your Zotero version and the checksum below. See [troubleshooting](troubleshooting.md) for more help.

## Check the download

Download `SHA256SUMS` from the same release. Compare its XPI hash with the output:

```powershell
Get-FileHash .\zotero-knowledge-mcp.xpi -Algorithm SHA256
```

On macOS, use `shasum -a 256 zotero-knowledge-mcp.xpi`; on Linux, use
`sha256sum zotero-knowledge-mcp.xpi`.

## Upgrade safely

1. Close Zotero and make an external backup of its complete data directory,
   including the `knowledgemcp/` subdirectory.
2. Read the target release's notes, then install its XPI using the same steps.
3. Keep the backup until you have checked your libraries and processed documents.

Preview upgrades are manual. The automatic channel accepts only verified stable releases; previews are always installed manually. Zotero's own automatic-update setting controls installation of offered stable updates. With no published stable release, the feed remains empty. Installing an older XPI does not downgrade the plugin's database. An older version may reject a newer schema; recovery requires a compatible external backup, not just the old installer.

Disabling or uninstalling the plugin preserves its stored data. See
[data and privacy](privacy.md) before resetting or switching Zotero data directories.
