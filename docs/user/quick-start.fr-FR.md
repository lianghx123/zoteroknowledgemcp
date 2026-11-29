# Traiter votre premier document

Installez le module et choisissez un PDF qui s’ouvre localement dans Zotero. La lecture structurée et la recherche par mots-clés nécessitent un identifiant API PaddleOCR ou MinerU. Pour la recherche sémantique, prévoyez aussi une clé d’embedding Bailian. Le PDF sélectionné est envoyé au service d’analyse. [Installer le module](installation.md) · [Obtenir les identifiants API](api-credentials.md)

![Schéma du parcours du PDF local au lecteur Markdown via l’importation et l’extraction](assets/showcase/first-paper-route.png)

## 1. Configurer et enregistrer un service d’analyse

Ouvrez **Paramètres de Zotero → Knowledge MCP → Analyse des documents**. Dans **Analyseur**, choisissez **PaddleOCR (PaddleOCR VL-1.6)** ou **MinerU (VLM)**. Saisissez les identifiants dans **Clé API**, conservez l’adresse par défaut, cochez **Activer l’analyse** et cliquez sur **Enregistrer**.

Attendez la confirmation d’enregistrement. Voir les adresses et identifiants dans [Configurer les services](configuration.md).

## 2. Ajouter la publication depuis la bibliothèque Zotero

Dans la liste habituelle de Zotero, faites un clic droit sur la publication et choisissez **Ajouter à la base de connaissances**. La publication est ajoutée à la bibliothèque de connaissances par défaut et le PDF admissible est mis en file. Pour choisir une autre destination, utilisez **Ajouter à la base de connaissances…**.

## 3. Attendre la fin de l’extraction

Dépliez **Ma base de connaissances** dans la barre latérale gauche et sélectionnez **Tâches d’importation**. Ouvrez la tâche de la publication et vérifiez **Extraire le contenu du document**. Une fois le contenu enregistré, vous pouvez le lire et y chercher du texte. L’indexation sémantique est facultative.

Si aucune tâche n’apparaît, vérifiez que le PDF est local et que l’analyse a été activée et enregistrée. En cas d’échec, consultez le détail, corrigez le problème puis relancez la tâche. Voir le [dépannage](troubleshooting.md).

## 4. Ouvrir le PDF et cliquer sur M

Dans Zotero, ouvrez ce même PDF et cliquez sur **M** à côté du bouton du panneau latéral dans la barre du lecteur. Si le PDF était déjà ouvert, fermez-le et rouvrez-le. Le volet Markdown affiche les titres de section et le texte extrait.

[![Titre, résumé et sommaire à côté de la page 1 du PDF d’origine](assets/showcase/react-overview.png)](assets/showcase/react-overview.png)

Le volet de gauche affiche le texte extrait en Markdown, celui de droite le PDF d’origine. [ReAct (Yao et al., arXiv v3)](https://arxiv.org/abs/2210.03629v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Cliquez sur un titre du sommaire ou ouvrez le volet de recherche pour trouver un terme visible dans le texte. Voir [Lecture et modification](reader.md).

## 5. Rechercher dans plusieurs publications ou connecter un client

Trouvez des passages avec la [recherche textuelle](search.md). Pour rechercher par sens, [configurez un service d’embeddings](configuration.md) et attendez l’indexation. Pour utiliser la bibliothèque dans une application d’IA locale, [configurez MCP](mcp.md).
