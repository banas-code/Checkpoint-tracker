# Checkpoints : compiler l’APK avec GitHub

1. Sur github.com : **+ → New repository**, nom au choix (ex. `checkpoints`), **Create repository**.
2. Sur la page du dépôt vide : **uploading an existing file**. Glissez-y **tout le contenu** du dossier dézippé
   (`www`, `package.json`, `capacitor.config.json`, `.gitignore` et le dossier caché `.github`), puis **Commit changes**.
   - Le dossier `.github` est caché : Mac, Cmd+Maj+. ; Windows, Affichage → Éléments masqués.
   - S’il n’est pas envoyé : **Add file → Create new file**, tapez `.github/workflows/build.yml`, collez le contenu du fichier, puis Commit.
3. Onglet **Actions** : « Build APK » se lance seul (5 à 10 minutes). Sinon, **Run workflow**.
4. Quand c’est vert, ouvrez l’exécution et téléchargez **Checkpoints-apk** en bas de page (un zip contenant `app-debug.apk`).
5. Sur le téléphone, ouvrez l’APK et autorisez l’installation depuis cette source. Au premier lancement, acceptez la localisation.
