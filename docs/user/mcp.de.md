# Einen KI-Client verbinden

MCP erlaubt autorisierten Clients Literatursuche, Textstellensuche, strukturiertes Lesen und explizit erlaubte Anmerkungs-/Zusammenfassungsschreibvorgänge. Das Plugin bietet 16 Werkzeuge über authentifiziertes Streamable HTTP ausschließlich mit SSE-Antworten, keinen separaten alten HTTP+SSE-Endpunkt.

## Zugriff aktivieren

1. Öffnen Sie **Zotero-Einstellungen → Knowledge MCP → MCP-Verbindung**.
2. Aktivieren Sie lokales MCP und wenden Sie die Einstellungen an. Standard: `http://127.0.0.1:23126/mcp/knowledge`; maßgeblich ist Ihre angezeigte Adresse.
3. Wählen Sie **Neues Token**, geben Sie einen Namen ein und wählen Sie die freigegebenen Wissensbibliotheken. Für das Beispiel genügen **Entdecken und suchen** und **Literatur lesen**. Schreibrechte für Anmerkungen und Zusammenfassungen werden getrennt vergeben.
4. Kopieren Sie das Geheimnis sofort. Es wird einmalig angezeigt und ist nicht wiederherstellbar.
5. Hinterlegen Sie Adresse und Bearer-Token in der Remote-/HTTP-MCP-Konfiguration des Clients. Zotero muss laufen und der Computer wach bleiben.

Token-Laufzeiten: 30, 90, 180 oder 365 Tage. Name, Bibliotheken und Rechte lassen sich ändern; Geheimnis und Ablauf bleiben unverändert. Widerrufen Sie nicht mehr benötigte Token. Der Widerruf gilt für spätere Anfragen, auch auf bestehenden Verbindungen.

## Codex-Beispiel

Stellen Sie `ZOTERO_KNOWLEDGE_MCP_TOKEN` in der Startumgebung des Clients bereit und führen Sie aus:

```sh
codex mcp add zotero-knowledge --url http://127.0.0.1:23126/mcp/knowledge --bearer-token-env-var ZOTERO_KNOWLEDGE_MCP_TOKEN
```

Die Plugin-Einstellungen bieten Adresse und passenden Befehl zum Kopieren. Passen Sie die URL bei anderem Port an. Folgen Sie der Client-Anleitung für Umgebungsvariablen und veröffentlichen Sie Token nicht in Screenshots, Quellcode oder Fehlerberichten.

## ReAct mit einem Agenten ausprobieren

Fügen Sie [ReAct von Yao et al.](https://arxiv.org/abs/2210.03629v3) zur freigegebenen Wissensbibliothek hinzu und warten Sie, bis die Extraktion fertig ist. Lassen Sie Zotero geöffnet und fragen Sie den verbundenen Client:

> Finde ReAct von Yao et al. in Zotero. Lies Abschnitt 4 und vergleiche ReAct und Act auf ALFWorld und WebShop. Nenne zu jedem Ergebnis die entsprechende Tabelle.

Laut Tabelle 3 erzielten die besten von sechs Versuchen auf ALFWorld 71 % für ReAct und 45 % für Act. Tabelle 4 nennt Erfolgsraten von 40,0 % und 30,1 % auf WebShop. Beide Tabellen stehen auf Seite 8 des arXiv-v3-PDFs.

[![Ergebnisse für ALFWorld und WebShop als Markdown-Tabellen neben Tabelle 3 und 4 auf PDF-Seite 8](assets/showcase/react-results.png)](assets/showcase/react-results.png)

Links steht das extrahierte Markdown, rechts das Original-PDF. [ReAct (Yao et al., arXiv v3)](https://arxiv.org/abs/2210.03629v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Verbindungsgrenzen

Der Listener akzeptiert nur Loopback-Zugriff vom selben Computer, während Zotero läuft. Öffentliches HTTPS, kontobasierter Fernzugriff und Relay-/Cloud-Verbindungen sind nicht verfügbar. Cloud-Clients erreichen die lokale Loopback-Adresse nicht direkt. Ein autorisierter Client erhält Daten im Token-Bereich und kann diese an seinen eigenen Modelldienst weiterleiten.

Werkzeugschemas und Kompatibilität beschreibt die [MCP-Entwicklerreferenz](https://github.com/lianghx123/zoteroknowledgemcp/blob/main/docs/development/mcp.md).
