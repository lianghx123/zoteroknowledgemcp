# API-Zugangsdaten erhalten

| Vorhaben | Voraussetzung |
| --- | --- |
| Plugin installieren | Zotero und die XPI |
| Ein PDF extrahieren, strukturiert lesen und per Stichwort durchsuchen | Zugangsdaten für einen Analysedienst, PaddleOCR oder MinerU |
| Nach Bedeutung suchen | Ein separater Embedding-API-Schlüssel für Alibaba Cloud Model Studio (Bailian) |

Der Analysedienst erhält die ausgewählte PDF-Datei. Der Embedding-Dienst erhält extrahierten Text und semantische Suchanfragen. Prüfen Sie vor einer Stapelverarbeitung Kontingent und Preise. [Daten und Datenschutz](privacy.md)

## PDF-Analyse

Wählen Sie einen der beiden Anbieter. Öffnen Sie in Zotero **Einstellungen → Knowledge MCP → Dokumentanalyse**. Wählen Sie den passenden Analysedienst, bevor Sie die Zugangsdaten unter **API-Schlüssel** eingeben.

### PaddleOCR

1. Melden Sie sich beim [https://aistudio.baidu.com/paddleocr](https://aistudio.baidu.com/paddleocr) an.
2. Öffnen Sie die [https://aistudio.baidu.com/account/accessToken](https://aistudio.baidu.com/account/accessToken). Erstellen und kopieren Sie ein Zugriffstoken.
3. Wählen Sie in Zotero **PaddleOCR (PaddleOCR VL-1.6)** und fügen Sie das Token ein. Behalten Sie den Standardendpunkt `https://paddleocr.aistudio-app.com/api/v2/ocr/jobs` bei.

### MinerU

1. Melden Sie sich bei MinerU an und öffnen Sie die [Token-Verwaltung](https://mineru.net/apiManage/token).
2. Erstellen und kopieren Sie ein Token für die Standard-Analyse-API. [MinerU-API-Dokumentation](https://mineru.net/apiManage/docs)
3. Wählen Sie in Zotero **MinerU (VLM)** und fügen Sie das Token ein. Behalten Sie die Standardadresse `https://mineru.net/api/v4` bei.

Aktivieren und speichern Sie die Analyse. Klicken Sie in Zotero mit der rechten Maustaste auf einen Artikel mit lokalem PDF und wählen Sie **Zur Wissensdatenbank hinzufügen**. Öffnen Sie **Importaufgaben** und prüfen Sie, ob **Dokumentinhalt extrahieren** abgeschlossen ist. [Erstes Dokument](quick-start.md)

## Embeddings für die semantische Suche

1. Melden Sie sich bei Alibaba Cloud an. Aktivieren Sie Model Studio (Bailian), falls Sie dazu aufgefordert werden.
2. Wählen Sie gemäß der offiziellen Anleitung eine Region und einen Arbeitsbereich. Erstellen und kopieren Sie einen API-Schlüssel. Der Standardendpunkt des Plugins ist für China (Beijing). Endpunkt und Modell müssen zur Region des Schlüssels passen. [Internationale Anleitung](https://www.alibabacloud.com/help/en/model-studio/get-api-key) · [Anleitung für Festlandchina](https://help.aliyun.com/zh/model-studio/get-api-key)
3. Geben Sie den Schlüssel unter **Einstellungen → Knowledge MCP → Modelle und Suche** im Bereich für Embeddings ein. Die Vorgaben sind `qwen3.7-text-embedding`, 768 Dimensionen und `https://dashscope.aliyuncs.com/compatible-mode/v1/embeddings`. Prüfen Sie, ob das Modell in Ihrer Region verfügbar ist. [Embedding-Dokumentation von Alibaba Cloud](https://www.alibabacloud.com/help/en/model-studio/embedding)
4. Testen Sie die Verbindung, aktivieren Sie die Modelldienste und speichern Sie die Einstellungen. Starten Sie für bereits extrahierte Dokumente die Vektorisierung und warten Sie auf die Indexierung. [Dienste konfigurieren](configuration.md)

Für einen KI-Agenten erstellen Sie bei Bedarf zusätzlich ein MCP-Zugriffstoken in Zotero. [MCP einrichten](mcp.md)
