# Connecter un client IA

MCP permet aux clients autorisés de découvrir des publications, rechercher des passages, lire du contenu structuré et effectuer des écritures d’annotations ou de résumés explicitement permises. Le module fournit 16 outils via Streamable HTTP authentifié avec uniquement des réponses SSE, sans ancien point d’accès HTTP+SSE séparé.

## Activer l’accès

1. Ouvrez **Paramètres de Zotero → Knowledge MCP → Connexion MCP**.
2. Activez MCP local et appliquez. Adresse par défaut : `http://127.0.0.1:23126/mcp/knowledge` ; utilisez celle de vos paramètres.
3. Sélectionnez **Nouveau jeton**, donnez-lui un nom et choisissez les bibliothèques accessibles au client. Pour l’exemple, cochez **Découvrir et rechercher** et **Lire la littérature**. L’écriture d’annotations et la modification de résumés ont des droits distincts.
4. Copiez immédiatement le secret. Il ne s’affiche qu’une fois et ne peut pas être récupéré.
5. Configurez le serveur MCP distant/HTTP du client avec l’adresse et le jeton Bearer. Gardez Zotero ouvert et l’ordinateur éveillé.

Durées : 30, 90, 180 ou 365 jours. Modifier nom, bibliothèques ou droits conserve le secret et l’expiration. Révoquez les jetons inutiles ; la révocation concerne les requêtes suivantes, même sur une connexion existante.

## Exemple Codex

Définissez `ZOTERO_KNOWLEDGE_MCP_TOKEN` dans l’environnement de lancement du client, puis exécutez :

```sh
codex mcp add zotero-knowledge --url http://127.0.0.1:23126/mcp/knowledge --bearer-token-env-var ZOTERO_KNOWLEDGE_MCP_TOKEN
```

Les paramètres fournissent l’adresse et la commande à copier. Adaptez l’URL si le port change. Suivez la documentation du client pour les variables d’environnement ; ne publiez jamais le jeton dans une capture, un dépôt ou un rapport.

## Essayer ReAct avec un agent

Ajoutez [ReAct de Yao et al.](https://arxiv.org/abs/2210.03629v3) à la bibliothèque autorisée et attendez la fin de l’extraction. Laissez Zotero ouvert et demandez au client connecté :

> Trouve ReAct de Yao et al. dans Zotero. Lis la section 4 et compare ReAct et Act sur ALFWorld et WebShop. Cite le tableau correspondant à chaque résultat.

Dans le tableau 3, le meilleur de six essais sur ALFWorld atteint 71 % pour ReAct et 45 % pour Act. Le tableau 4 indique des taux de réussite de 40,0 % et 30,1 % sur WebShop. Les deux tableaux figurent à la page 8 du PDF arXiv v3.

[![Résultats ALFWorld et WebShop en Markdown à côté des tableaux 3 et 4, page 8 du PDF](assets/showcase/react-results.png)](assets/showcase/react-results.png)

Le volet de gauche affiche le texte extrait en Markdown, celui de droite le PDF d’origine. [ReAct (Yao et al., arXiv v3)](https://arxiv.org/abs/2210.03629v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Limites de connexion

Le serveur accepte seulement la boucle locale sur le même ordinateur, lorsque Zotero fonctionne. HTTPS public, accès distant par compte et relais/cloud ne sont pas disponibles. Un client cloud ne peut pas joindre directement votre boucle locale. Un client autorisé peut recevoir les données permises et les transmettre à son propre modèle.

Les schémas et la compatibilité sont détaillés dans la [référence MCP développeur](https://github.com/lianghx123/zoteroknowledgemcp/blob/main/docs/development/mcp.md).
