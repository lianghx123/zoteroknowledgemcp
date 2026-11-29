# Lire et modifier le texte extrait

Après l’analyse, ouvrez le PDF dans le lecteur natif Zotero et cliquez sur **M**. Le panneau Markdown affiche le texte publié de cette pièce jointe avec les formules, tableaux, images et contexte disponibles. PDF et annotations restent dans le lecteur natif.

## Naviguer

- Le **Sommaire** suit le titre courant et ses parents pendant la lecture.
- La recherche du document trouve du texte ou des résultats issus des modèles dans ce PDF.
- Survolez ou focalisez une citation reconnue pour consulter les références et actions disponibles. Une correspondance ambiguë peut proposer plusieurs candidats.
- La barre flottante ajuste la taille du texte et permet de remonter en haut.

Visibilité, proportion des panneaux, sommaire et taille du texte persistent entre documents et redémarrages. Extraction et correspondances de citations peuvent être imparfaites ; vérifiez les formulations et attributions exactes dans le PDF.

## Corriger un bloc

1. Activez l’édition avec le crayon ou le menu contextuel du bloc.
2. Modifiez le Markdown et alternez source et aperçu. La source des formules est modifiable lorsque la correspondance du bloc le permet.
3. Appliquez le bloc pour actualiser l’aperçu de travail, le sommaire et la recherche locale.
4. Annulez/rétablissez au besoin, puis choisissez **Enregistrer le document** pour publier.

Le changement de type, l’insertion et la suppression confirmée sont disponibles pour les blocs à correspondance non ambiguë. Toutes les actions ne sont pas possibles partout.

Appliquer un bloc n’enregistre pas le document. Les modifications non enregistrées et l’historique en mémoire sont perdus à la fermeture du lecteur ou au redémarrage du module/Zotero. Masquer le panneau Markdown conserve la session.

L’enregistrement publie une nouvelle génération après contrôle des conflits. Les vecteurs compatibles inchangés sont réutilisables ; le texte modifié suit la politique d’embeddings en arrière-plan. En cas de conflit, conservez le texte non enregistré avant de recharger.

## ReAct dans Zotero { #react-showcase }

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
