# Paolo Iron Workout (Capacitor + GitHub Actions APK)

Projet prêt à être envoyé sur GitHub pour générer automatiquement un fichier `.apk` Android.

## Contenu du dépôt
- `www/index.html` : ton application **Paolo Iron Workout (v15)**
- `package.json` : dépendances Capacitor (`@capacitor/core`, `@capacitor/cli`, `@capacitor/android`)
- `capacitor.config.json` : configuration de l'app (`com.paolo.ironworkout`)
- `.github/workflows/build-apk.yml` : workflow GitHub Actions qui compile l'APK automatiquement

## Étapes pour obtenir ton APK sur GitHub
1. Crée un nouveau dépôt sur GitHub (ex: `paolo-iron-workout`).
2. Envoie **tout le contenu** de ce dossier dans la branche `main`.
3. Va dans l'onglet **Actions** de ton dépôt GitHub.
4. Attends la fin du workflow **Build Android APK (Capacitor)** (2 à 4 minutes).
5. Ouvre le run terminé et télécharge l'artifact **paolo-iron-workout-apk** (tu y trouveras `app-debug.apk`).
6. Transfère et installe `app-debug.apk` sur ton téléphone Android.
