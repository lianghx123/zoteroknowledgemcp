# Obtenir les identifiants API

| Votre objectif | À préparer |
| --- | --- |
| Installer le module | Zotero et le XPI |
| Extraire un PDF pour le lire et y chercher des mots-clés | Un identifiant d’analyse PaddleOCR ou MinerU |
| Chercher par sens | Une clé API d’embedding distincte pour Alibaba Cloud Model Studio (Bailian) |

Le service d’analyse reçoit le PDF sélectionné. Le service d’embedding reçoit le texte extrait et les requêtes sémantiques. Vérifiez ses quotas et tarifs avant un traitement par lot. [Données et confidentialité](privacy.md)

## Analyse de PDF

Choisissez l’un des deux fournisseurs. Dans Zotero, ouvrez **Paramètres → Knowledge MCP → Analyse des documents**. Sélectionnez le service choisi avant de saisir l’identifiant dans **Clé API**.

### PaddleOCR

1. Connectez-vous au [https://aistudio.baidu.com/paddleocr](https://aistudio.baidu.com/paddleocr).
2. Ouvrez la [https://aistudio.baidu.com/account/accessToken](https://aistudio.baidu.com/account/accessToken), créez un jeton d’accès et copiez-le.
3. Dans Zotero, sélectionnez **PaddleOCR (PaddleOCR VL-1.6)** et collez le jeton. Gardez l’adresse par défaut `https://paddleocr.aistudio-app.com/api/v2/ocr/jobs`.

### MinerU

1. Connectez-vous à MinerU et ouvrez la [gestion des jetons](https://mineru.net/apiManage/token).
2. Créez et copiez un jeton pour l’API d’analyse standard. [Documentation de l’API MinerU](https://mineru.net/apiManage/docs)
3. Dans Zotero, sélectionnez **MinerU (VLM)** et collez le jeton. Gardez l’adresse de base `https://mineru.net/api/v4`.

Activez l’analyse et enregistrez. Dans Zotero, faites un clic droit sur un document muni d’un PDF local et choisissez **Ajouter à la base de connaissances**. Ouvrez **Tâches d’importation** et vérifiez que **Extraire le contenu du document** est terminé. [Premier document](quick-start.md)

## Embeddings pour la recherche sémantique

1. Connectez-vous à Alibaba Cloud. Activez Model Studio (Bailian) si le portail vous le demande.
2. Suivez la procédure officielle pour choisir une région et un espace de travail, puis créer et copier une clé API. L’adresse par défaut du module correspond à la Chine (Pékin). Le modèle et l’adresse doivent correspondre à la région de la clé. [Guide international](https://www.alibabacloud.com/help/en/model-studio/get-api-key) · [Guide pour la Chine continentale](https://help.aliyun.com/zh/model-studio/get-api-key)
3. Saisissez la clé dans la partie embedding de **Paramètres → Knowledge MCP → Modèles et recherche**. Par défaut, le module utilise `qwen3.7-text-embedding`, 768 dimensions et `https://dashscope.aliyuncs.com/compatible-mode/v1/embeddings`. Vérifiez que le modèle est disponible dans votre région. [Documentation des embeddings Alibaba Cloud](https://www.alibabacloud.com/help/en/model-studio/embedding)
4. Testez la connexion, activez les services de modèles, puis enregistrez et appliquez. Pour les documents déjà analysés, lancez la vectorisation et attendez l’indexation. [Configuration des services](configuration.md)

Pour connecter un agent d’IA, créez un jeton d’accès MCP distinct dans Zotero. [Configurer MCP](mcp.md)
