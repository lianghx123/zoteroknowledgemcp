# Zotero Knowledge MCP

Lesen Sie strukturierte Artikel in Zotero und lassen Sie Ihren KI-Agenten auf dieselbe Literatur zugreifen. Zotero Knowledge MCP organisiert ausgewählte PDFs als lokale Wissensbasis mit Abschnitten, Tabellen, Abbildungen und Textblöcken.

[Strukturiert lesen](#structured-reading) · [Agenten verbinden](#connect-agent) · [Installation und APIs](#install-and-api)

**Aktuelle Version: 0.2.0-preview.1.** Erfordert Zotero **10.0.x**. Native Abnahmeprüfungen erfolgten unter Windows mit Zotero 10.0.6–10.0.8; entsprechende Prüfungen unter macOS und Linux stehen aus. Installation und Upgrades dieser Vorschau erfolgen manuell.

[XPI herunterladen](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi){ .md-button .md-button--primary }
[SHA-256-Prüfsumme](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/SHA256SUMS){ .md-button }

[Versionshinweise und alle Versionen](https://github.com/lianghx123/zoteroknowledgemcp/releases)

## Einen strukturierten Artikel neben dem Original-PDF lesen { #structured-reading }

Klicken Sie im Zotero-Reader auf **M**. Springen Sie über die Gliederung zu einem Abschnitt und vergleichen Sie Abbildungen, Tabellen und Text mit dem Original-PDF. Bei Bedarf können Sie Korrekturen bearbeiten und speichern.

Links steht das extrahierte Markdown, rechts das Original-PDF. [ReAct (Yao et al., arXiv v3)](https://arxiv.org/abs/2210.03629v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

[![Titel, Abstract und Gliederung neben Seite 1 des Original-PDFs](assets/showcase/react-overview.png)](assets/showcase/react-overview.png)

*Titel, Abstract und Gliederung neben Seite 1 des Original-PDFs.*

[![Abbildung 1 mit Bildunterschrift neben derselben Abbildung auf PDF-Seite 2](assets/showcase/react-reader.png)](assets/showcase/react-reader.png)

*Abbildung 1 mit Bildunterschrift neben derselben Abbildung auf PDF-Seite 2.*

[![Ein zusammenhängender Markdown-Absatz neben dem Seitenumbruch zwischen den PDF-Seiten 3 und 4](assets/showcase/react-cross-page.png)](assets/showcase/react-cross-page.png)

*Ein zusammenhängender Markdown-Absatz neben dem Seitenumbruch zwischen den PDF-Seiten 3 und 4.*

[![Ergebnisse für ALFWorld und WebShop als Markdown-Tabellen neben Tabelle 3 und 4 auf PDF-Seite 8](assets/showcase/react-results.png)](assets/showcase/react-results.png)

*Ergebnisse für ALFWorld und WebShop als Markdown-Tabellen neben Tabelle 3 und 4 auf PDF-Seite 8.*

[![Das erkannte WebGPT-Zitat mit Literatureintrag neben der Textstelle auf PDF-Seite 9](assets/showcase/react-citation.png)](assets/showcase/react-citation.png)

*Das erkannte WebGPT-Zitat mit Literatureintrag neben der Textstelle auf PDF-Seite 9.*

[Anleitung zum Reader](reader.md)

## Einem KI-Agenten Zugriff über MCP geben { #connect-agent }

Ein kompatibler Agent auf demselben Computer kann freigegebene Bibliotheken durchsuchen, einen Artikel finden und einen Abschnitt oder Textblock lesen. Die Werkzeuge liefern Markdown mit Quellkennungen, anhand derer sich eine Passage zum Artikel zurückverfolgen lässt.

[![MCP verbindet Zotero mit einem KI-Agenten](assets/showcase/mcp-overview.png)](assets/showcase/mcp-overview.png)

[MCP-Verbindung](mcp.md) · [Wissensbibliotheken](knowledge-libraries.md) · [Suche](search.md)

## Installieren und den ersten Artikel lesen { #install-and-api }

1. [Installieren Sie das Plugin](installation.md) — Installieren Sie die XPI in Zotero. Prüfen Sie, ob **Knowledge MCP** in den Einstellungen erscheint.
2. [API-Zugangsdaten erhalten](api-credentials.md) — Besorgen Sie ein Token für PaddleOCR oder MinerU. Für die semantische Suche benötigen Sie zusätzlich einen Bailian-Embedding-Schlüssel.
3. [Verarbeiten Sie Ihr erstes Dokument](quick-start.md) — Richten Sie einen Analysedienst ein, fügen Sie ein PDF hinzu und öffnen Sie mit **M** die Markdown-Ansicht.
4. [MCP-Verbindung](mcp.md) — Aktivieren Sie MCP, wenn ein Agent auf die Wissensbibliothek zugreifen soll.

[Konfigurieren Sie die semantische Suche](configuration.md) · [Daten und Datenschutz](privacy.md) · [Fehlerbehebung](troubleshooting.md)

Plugin-Autor: [lianghx123](https://github.com/lianghx123). [Quellcode und Veröffentlichungen](https://github.com/lianghx123/zoteroknowledgemcp) sind öffentlich zugänglich.
