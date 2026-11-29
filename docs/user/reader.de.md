# Extrahierten Text lesen und bearbeiten

Öffnen Sie nach der Analyse das PDF im nativen Zotero-Reader und klicken Sie auf **M**. Die Markdown-Begleitansicht zeigt den veröffentlichten Text dieses Anhangs mit verfügbaren Formeln, Tabellen, Bildern und Quellenkontext. PDF und Anmerkungen verbleiben im nativen Reader.

## Navigation

- Nutzen Sie das **Inhaltsverzeichnis**; aktuelle Überschrift und Vorfahren folgen der Leseposition.
- Die Dokumentsuche findet Text oder modellgestützte Treffer in diesem PDF.
- Zeigen Sie auf erkannte Zitate oder fokussieren Sie sie, um Literaturangaben und Quellenaktionen zu sehen. Mehrdeutige Treffer können mehrere Kandidaten zeigen.
- Die schwebende Leseleiste ändert die Schriftgröße oder springt nach oben.

Sichtbarkeit, Teilungsverhältnis, Inhaltsverzeichnis und Schriftgröße bleiben über Dokumente und Neustarts erhalten. Extraktion und Zitatzuordnung können Fehler enthalten; prüfen Sie genaue Formulierungen und Zuordnungen im PDF.

## Einen Block korrigieren

1. Öffnen Sie die Bearbeitung über das Stiftsymbol oder das Kontextmenü des Textblocks.
2. Bearbeiten Sie Markdown und wechseln Sie zwischen Quelle und Vorschau. Formelquellen sind bei unterstützter Zuordnung bearbeitbar.
3. Wenden Sie die Blockänderung an, um Arbeitsvorschau, Inhaltsverzeichnis und lokale Textsuche zu aktualisieren.
4. Nutzen Sie Rückgängig/Wiederholen und **Dokument speichern**, um Änderungen zu veröffentlichen.

Bei eindeutiger Quellzuordnung sind Blocktypwechsel, Einfügen und bestätigtes Löschen verfügbar. Nicht jeder Block unterstützt jede Aktion.

Blockänderungen anzuwenden speichert noch nicht das Dokument. Ungespeicherte Änderungen und der Verlauf im Arbeitsspeicher gehen beim Schließen des PDF-Readers oder Neustart von Plugin/Zotero verloren. Ausblenden der Markdown-Ansicht erhält die Sitzung.

Speichern veröffentlicht nach Konfliktprüfung eine neue Inhaltsgeneration. Passende unveränderte Vektoren können wiederverwendet werden; geänderter Text folgt der Hintergrund-Embedding-Richtlinie. Sichern Sie bei einem Konflikt ungespeicherten Text vor dem Neuladen.

## ReAct in Zotero { #react-showcase }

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
