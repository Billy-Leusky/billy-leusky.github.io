# billy-leusky.github.io

Racine du site qui porte [Sets & Notes](https://billy-leusky.github.io/Notes/).

- `.well-known/assetlinks.json` : dit à Android que l'app « Sets & Notes » (`app.setsnotes`) et le site sont à la même
  personne. C'est ce qui enlève la barre d'adresse dans l'app : **à garder**. L'empreinte est celle de la clé de
  signature de l'app (fichier `app-android/EMPREINTE` du dépôt `Notes`).
- `.nojekyll` : sans lui, GitHub ne publierait pas le dossier `.well-known`.
- `index.html` : renvoie vers Sets & Notes.
