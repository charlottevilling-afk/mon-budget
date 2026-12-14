# Mon Budget — installation iPhone

## Contenu
- `index.html` : application
- `manifest.webmanifest` : configuration PWA
- `sw.js` : cache hors-ligne
- `icons/` : icônes iPhone/PWA

## Mise en ligne nécessaire
Pour installer comme une vraie web app sur iPhone, le dossier doit être hébergé sur une adresse HTTPS. Le service worker ne fonctionne pas depuis un simple fichier local.

Une option simple est GitHub Pages :
1. Crée un compte GitHub si nécessaire.
2. Crée un dépôt public nommé `mon-budget`.
3. Téléverse tous les fichiers et le dossier `icons` à la racine.
4. Dans Settings > Pages, choisis Deploy from a branch, `main`, `/ (root)`, puis Save.
5. Attends la publication. Ton URL ressemblera à `https://TON-PSEUDO.github.io/mon-budget/`.

## Installation sur iPhone
1. Ouvre l'URL publiée dans Safari (pas dans un navigateur intégré).
2. Appuie sur Partager.
3. Choisis « Sur l'écran d'accueil ».
4. Active « Ouvrir comme app web » si l'option apparaît, puis Ajouter.

## Données et confidentialité
Les données sont stockées localement dans Safari sur cet iPhone (localStorage). Aucun compte ni service bancaire n'est connecté. Exporte régulièrement une sauvegarde depuis Plus > Exporter une sauvegarde. Effacer les données du site Safari peut supprimer les données locales. L'application n'est pas chiffrée et ne doit pas servir à stocker des secrets.
