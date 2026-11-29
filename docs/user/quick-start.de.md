# Das erste Dokument verarbeiten

Installieren Sie das Plugin und wählen Sie ein PDF, das sich lokal in Zotero öffnen lässt. Für strukturiertes Lesen und Stichwortsuche benötigen Sie die API-Zugangsdaten von PaddleOCR oder MinerU. Für semantische Suche benötigen Sie zusätzlich einen Bailian-Embedding-Schlüssel. Der Analysedienst erhält das ausgewählte PDF. [Plugin installieren](installation.md) · [API-Zugangsdaten erhalten](api-credentials.md)

![Schematischer Weg vom lokalen PDF über Import und Extraktion zum Markdown-Reader](assets/showcase/first-paper-route.png)

## 1. Analysedienst konfigurieren und speichern

Öffnen Sie **Zotero-Einstellungen → Knowledge MCP → Dokumentanalyse**. Wählen Sie unter **Parser** **PaddleOCR (PaddleOCR VL-1.6)** oder **MinerU (VLM)**. Geben Sie unter **API-Schlüssel** die Zugangsdaten ein, behalten Sie den Standardendpunkt bei, wählen Sie **Verarbeitung aktivieren** und klicken Sie auf **Speichern**.

Warten Sie auf die Speicherbestätigung. Endpunkte und Zugangsdaten beschreibt die [Dienstkonfiguration](configuration.md).

## 2. Artikel aus der Zotero-Bibliothek hinzufügen

Klicken Sie in der normalen Zotero-Liste mit der rechten Maustaste auf den Artikel und wählen Sie **Zur Wissensdatenbank hinzufügen**. Dadurch gelangt der Artikel in die Standard-Wissensbibliothek und das geeignete PDF in die Warteschlange. Für ein anderes Ziel wählen Sie **Zur Wissensdatenbank hinzufügen…**.

## 3. Auf den Abschluss der Extraktion warten

Klappen Sie links **Meine Wissensdatenbank** auf und wählen Sie **Importaufgaben**. Öffnen Sie die Aufgabe des Artikels und prüfen Sie **Dokumentinhalt extrahieren**. Sobald der Inhalt gespeichert ist, können Sie ihn lesen und durchsuchen. Die semantische Indexierung ist optional.

Fehlt die Aufgabe, prüfen Sie, ob das PDF lokal verfügbar ist und die Analyse aktiviert und gespeichert wurde. Prüfen Sie bei einem Fehler die Aufgabendetails, beheben Sie das Problem und wiederholen Sie den Versuch. Siehe [Fehlerbehebung](troubleshooting.md).

## 4. PDF öffnen und M anklicken

Öffnen Sie dasselbe PDF und klicken Sie in der Reader-Symbolleiste neben der Seitenleisten-Schaltfläche auf **M**. Falls das PDF bereits offen war, schließen und öffnen Sie es erneut. Im Markdown-Bereich erscheinen die Überschriften und der extrahierte Text.

[![Titel, Abstract und Gliederung neben Seite 1 des Original-PDFs](assets/showcase/react-overview.png)](assets/showcase/react-overview.png)

Links steht das extrahierte Markdown, rechts das Original-PDF. [ReAct (Yao et al., arXiv v3)](https://arxiv.org/abs/2210.03629v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Klicken Sie auf eine Überschrift im Inhaltsverzeichnis oder suchen Sie in der Suchseitenleiste nach einem sichtbaren Begriff. Siehe [Lesen und bearbeiten](reader.md).

## 5. Artikelübergreifend suchen oder einen Client verbinden

Finden Sie Passagen über die [Textsuche](search.md). Für die semantische Suche [richten Sie einen Embedding-Dienst ein](configuration.md) und warten auf die Indexierung. Für die Nutzung in einer lokalen KI-Anwendung [richten Sie MCP ein](mcp.md).
