# Installation und Upgrade

[XPI herunterladen](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi){ .md-button .md-button--primary }
[SHA-256-Prüfsumme](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/SHA256SUMS){ .md-button }

[Versionshinweise und alle Versionen](https://github.com/lianghx123/zoteroknowledgemcp/releases)

## Voraussetzungen

Installieren Sie zuerst Zotero 10.0.x. Für die Installation genügen Zotero und die XPI. Für die Verarbeitung eines Artikels benötigen Sie ein lokales PDF und API-Zugangsdaten eines Analysedienstes. [API-Zugangsdaten erhalten](api-credentials.md)

## Die XPI in Zotero installieren

![Schematischer Weg von der XPI über die Plugin-Verwaltung zu Knowledge MCP in den Zotero-Einstellungen](assets/showcase/install-route.png)

1. **Herunterladen.** Speichern Sie [`zotero-knowledge-mcp.xpi`](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi) beispielsweise im Download-Ordner. Wählen Sie in den Dateien des GitHub-Releases die Datei mit der Endung `.xpi`.
2. **Plugin-Verwaltung öffnen.** Wählen Sie in Zotero **Extras → Plugins**. Klicken Sie oben auf das Zahnradsymbol.
3. **Datei auswählen.** Wählen Sie **Plugin aus Datei installieren…** aus, öffnen Sie die XPI und bestätigen Sie die Installation. Starten Sie Zotero neu, wenn Sie dazu aufgefordert werden.
4. **Installation prüfen.** Suchen Sie in der Liste nach **Zotero Knowledge MCP**. Öffnen Sie unter Windows oder Linux **Bearbeiten → Einstellungen**, unter macOS **Zotero → Einstellungen**. Wählen Sie **Knowledge MCP**.

Wenn sich die Einstellungen öffnen lassen, ist die Installation abgeschlossen. Analyse, semantische Suche und MCP sind zunächst deaktiviert. [API-Zugangsdaten erhalten](api-credentials.md) · [Erstes Dokument verarbeiten](quick-start.md)

Wenn Zotero die Datei ablehnt, prüfen Sie die Endung `.xpi`, die Zotero-Version und die unten beschriebene Prüfsumme. Weitere Hilfe finden Sie in der [Fehlerbehebung](troubleshooting.md).

## Download prüfen

Laden Sie `SHA256SUMS` aus derselben Veröffentlichung herunter und vergleichen Sie den XPI-Hash mit der Ausgabe:

```powershell
Get-FileHash .\zotero-knowledge-mcp.xpi -Algorithm SHA256
```

Unter macOS: `shasum -a 256 zotero-knowledge-mcp.xpi`; unter Linux: `sha256sum zotero-knowledge-mcp.xpi`.

## Sicher aktualisieren

1. Schließen Sie Zotero und sichern Sie das vollständige Datenverzeichnis einschließlich `knowledgemcp/` an einem externen Speicherort.
2. Lesen Sie die Versionshinweise des Ziels und installieren Sie dessen XPI wie oben beschrieben.
3. Bewahren Sie die Sicherung auf, bis Bibliotheken und verarbeitete Dokumente geprüft sind.

Vorschauen werden immer manuell installiert und aktualisiert. Der automatische Kanal bietet ausschließlich geprüfte stabile Versionen an. Zoteros eigene Update-Einstellung steuert deren Installation. Ohne stabile Veröffentlichung bleibt der Feed leer. Eine ältere XPI stuft die Datenbank nicht zurück. Ältere Versionen können ein neueres Schema ablehnen; zur Wiederherstellung ist eine kompatible externe Sicherung erforderlich.

Deaktivieren oder Deinstallieren erhält die Daten. Lesen Sie vor einem Zurücksetzen oder Wechsel des Zotero-Datenverzeichnisses [Daten und Datenschutz](privacy.md).
