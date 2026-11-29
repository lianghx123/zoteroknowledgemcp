# Zotero Knowledge MCP

Lisez des articles structurés dans Zotero et donnez à votre agent d’IA accès aux mêmes publications. Zotero Knowledge MCP organise les PDF sélectionnés en une base locale de sections, tableaux, figures et blocs de texte.

[Lecture structurée](#structured-reading) · [Connecter un agent](#connect-agent) · [Installation et API](#install-and-api)

**Version actuelle : 0.2.0-preview.1.** Nécessite Zotero **10.0.x**. Les vérifications natives ont utilisé Windows et Zotero 10.0.6–10.0.8 ; une validation équivalente sous macOS et Linux reste à effectuer. Cette préversion s’installe et se met à niveau manuellement.

[Télécharger le XPI](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi){ .md-button .md-button--primary }
[Empreinte SHA-256](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/SHA256SUMS){ .md-button }

[Notes et toutes les versions](https://github.com/lianghx123/zoteroknowledgemcp/releases)

## Lire un article structuré à côté du PDF d’origine { #structured-reading }

Dans le lecteur Zotero, cliquez sur **M** pour ouvrir le volet Markdown. Utilisez le sommaire pour accéder à une section et comparer figures, tableaux et texte au PDF. Corrigez et enregistrez le texte au besoin.

Le volet de gauche affiche le texte extrait en Markdown, celui de droite le PDF d’origine. [ReAct (Yao et al., arXiv v3)](https://arxiv.org/abs/2210.03629v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

[![Titre, résumé et sommaire à côté de la page 1 du PDF d’origine](assets/showcase/react-overview.png)](assets/showcase/react-overview.png)

*Titre, résumé et sommaire à côté de la page 1 du PDF d’origine.*

[![Figure 1 et sa légende à côté de la même figure à la page 2 du PDF](assets/showcase/react-reader.png)](assets/showcase/react-reader.png)

*Figure 1 et sa légende à côté de la même figure à la page 2 du PDF.*

[![Un paragraphe continu en Markdown à côté du saut de page entre les pages 3 et 4 du PDF](assets/showcase/react-cross-page.png)](assets/showcase/react-cross-page.png)

*Un paragraphe continu en Markdown à côté du saut de page entre les pages 3 et 4 du PDF.*

[![Résultats ALFWorld et WebShop en Markdown à côté des tableaux 3 et 4, page 8 du PDF](assets/showcase/react-results.png)](assets/showcase/react-results.png)

*Résultats ALFWorld et WebShop en Markdown à côté des tableaux 3 et 4, page 8 du PDF.*

[![La citation de WebGPT associée à sa référence bibliographique à côté du passage de la page 9 du PDF](assets/showcase/react-citation.png)](assets/showcase/react-citation.png)

*La citation de WebGPT associée à sa référence bibliographique à côté du passage de la page 9 du PDF.*

[Guide du lecteur](reader.md)

## Donner à un agent d’IA accès à la base via MCP { #connect-agent }

Un agent compatible sur le même ordinateur peut interroger les bibliothèques autorisées, trouver un article et lire une section ou un bloc de texte précis. Le résultat inclut du Markdown et des identifiants qui permettent de retrouver le passage dans l’article.

[![MCP relie Zotero à un agent d’IA](assets/showcase/mcp-overview.png)](assets/showcase/mcp-overview.png)

[Connexion MCP](mcp.md) · [Bibliothèques de connaissances](knowledge-libraries.md) · [Recherche](search.md)

## Installer le module et lire une première publication { #install-and-api }

1. [Installez le module](installation.md) — Installez le XPI dans Zotero et vérifiez que **Knowledge MCP** apparaît dans les paramètres.
2. [Obtenir les identifiants API](api-credentials.md) — Obtenez un jeton d’analyse PaddleOCR ou MinerU. Pour chercher par sens, obtenez aussi une clé d’embedding Bailian.
3. [Traitez votre premier document](quick-start.md) — Configurez un service d’analyse, ajoutez un PDF et ouvrez son texte Markdown avec **M**.
4. [Connexion MCP](mcp.md) — Activez MCP quand vous souhaitez donner accès à la bibliothèque à un agent.

[Configurez la recherche sémantique](configuration.md) · [Données et confidentialité](privacy.md) · [Dépannage](troubleshooting.md)

Auteur : [lianghx123](https://github.com/lianghx123). Le [code et les versions](https://github.com/lianghx123/zoteroknowledgemcp) sont accessibles publiquement.
