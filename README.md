# Poker Texas Hold’em à deux

Un seul fichier : `index.html`. Deux modes : contre l’ordinateur, ou contre un ami en ligne.

## Mettre en ligne (GitHub Pages)
1. Créez un dépôt public et déposez `index.html` à la racine.
2. Settings → Pages → Deploy from a branch → `main` / `(root)`.
3. Le site est disponible sur `https://VOTRE-PSEUDO.github.io/NOM-DU-DEPOT/`.

## Jouer avec un ami
1. Ouvrez le site, cliquez sur « Inviter un ami ».
2. Envoyez-lui le lien affiché (il se termine par `?join=...`).
3. La partie démarre dès qu’il l’ouvre. Gardez votre page ouverte : c’est elle qui distribue les cartes.

Les navigateurs communiquent via des relais MQTT publics sur WebSocket. Le jeu se connecte à tous les relais joignables en même temps, dont `public.cloud.shiftr.io` sur le port 443, qui passe la plupart des pare-feu d’entreprise. Une coupure réseau brève ne termine plus la partie : la reconnexion est automatique. La bibliothèque `mqtt.min.js` est fournie dans le dépôt pour ne pas dépendre d’un CDN.
