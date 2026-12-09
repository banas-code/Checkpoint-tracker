# Checkpoints v1.4 : compiler l’APK avec GitHub

1. Sur github.com, ouvrez votre dépôt (ou créez-en un : **+ → New repository**).
2. **Add file → Upload files** : glissez **tout le contenu** du dossier dézippé et confirmez le remplacement des fichiers existants :
   `www` (avec son dossier `lib`), `package.json`, `capacitor.config.json`, `debug.keystore`, `.gitignore` et le dossier caché `.github`.
   - Le dossier `.github` est caché : Mac, Cmd+Maj+. ; Windows, Affichage → Éléments masqués.
   - S’il n’est pas envoyé : **Add file → Create new file**, tapez `.github/workflows/build.yml`, collez le contenu du fichier, puis Commit.
3. Onglet **Actions** : « Build APK » se lance seul (5 à 10 minutes). Sinon, **Run workflow**.
4. Quand c’est vert, ouvrez l’exécution et téléchargez **Checkpoints-v1.4** en bas de page (un zip contenant `Checkpoints-v1.4.apk`).
5. Sur le téléphone, ouvrez l’APK et autorisez l’installation depuis cette source. Au premier lancement, acceptez la localisation.

## Mise à jour : une seule désinstallation
La v1.4 est signée avec une clé fixe (`debug.keystore`). Android refuse d’installer par-dessus une version signée avec une autre clé :
**désinstallez une fois la version précédente**, puis installez la v1.4. Les mises à jour suivantes se feront directement par-dessus, sans perdre vos parcours ni votre historique.
Si vous voulez garder l’existant d’une ancienne version, il est perdu à la désinstallation (elle ne propose pas d’export).
Dans la v1.4, l’onglet Historique permet de copier ses données (« Copier mes données ») et de les réimporter.
