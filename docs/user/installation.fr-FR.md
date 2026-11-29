# Installation et mise à niveau

[Télécharger le XPI](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi){ .md-button .md-button--primary }
[Empreinte SHA-256](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/SHA256SUMS){ .md-button }

[Notes et toutes les versions](https://github.com/lianghx123/zoteroknowledgemcp/releases)

## Prérequis

Installez Zotero 10.0.x. Pour installer le module, Zotero et le XPI suffisent. Pour traiter une publication, prévoyez un PDF local et des identifiants API pour un service d’analyse. [Obtenir les identifiants API](api-credentials.md)

## Installer le XPI dans Zotero

![Schéma du parcours du fichier XPI au panneau Knowledge MCP via le gestionnaire d’extensions de Zotero](assets/showcase/install-route.png)

1. **Télécharger.** Enregistrez [`zotero-knowledge-mcp.xpi`](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi) dans un dossier facile à retrouver. Dans les fichiers de la version GitHub, sélectionnez celui qui se termine par `.xpi`.
2. **Ouvrir le gestionnaire.** Dans Zotero, choisissez **Outils → Extensions** et cliquez sur la roue dentée en haut du gestionnaire.
3. **Choisir le fichier.** Sélectionnez **Installer une extension depuis un fichier…**, ouvrez le XPI téléchargé et confirmez. Redémarrez Zotero si l’application vous le demande.
4. **Vérifier l’installation.** Repérez **Zotero Knowledge MCP** dans la liste. Ouvrez les paramètres depuis le menu **Édition** sous Windows ou Linux, ou **Zotero** sous macOS, puis sélectionnez **Knowledge MCP**.

Quand le panneau de paramètres s’ouvre, l’installation est terminée. L’analyse, la recherche sémantique et MCP sont désactivés au départ. [Obtenir les identifiants API](api-credentials.md) · [Traiter le premier document](quick-start.md)

Si Zotero refuse le fichier, vérifiez l’extension `.xpi`, la version de Zotero et la somme de contrôle ci-dessous. Consultez le [dépannage](troubleshooting.md).

## Vérifier le téléchargement

Téléchargez `SHA256SUMS` depuis la même version et comparez son empreinte XPI à la sortie suivante :

```powershell
Get-FileHash .\zotero-knowledge-mcp.xpi -Algorithm SHA256
```

Sous macOS : `shasum -a 256 zotero-knowledge-mcp.xpi` ; sous Linux : `sha256sum zotero-knowledge-mcp.xpi`.

## Mettre à niveau sans perdre de données

1. Fermez Zotero et sauvegardez son répertoire de données complet, dont `knowledgemcp/`, dans un emplacement externe.
2. Lisez les notes de la version cible, puis installez son XPI comme ci-dessus.
3. Conservez la sauvegarde jusqu’à vérification des bibliothèques et documents traités.

Les préversions s’installent et se mettent à niveau manuellement. Le canal automatique ne propose que des versions stables vérifiées. Le réglage de mise à jour de Zotero contrôle leur installation. Sans version stable publiée, le flux reste vide. Installer un ancien XPI ne rétrograde pas la base. Une ancienne version peut refuser un schéma plus récent : la restauration exige une sauvegarde externe compatible.

La désactivation et la désinstallation conservent les données. Consultez [Données et confidentialité](privacy.md) avant de réinitialiser ou changer le répertoire de données Zotero.
