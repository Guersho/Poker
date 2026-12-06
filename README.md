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

Les navigateurs se connectent directement entre eux via PeerJS (serveur public gratuit pour la mise en relation). Si une connexion échoue sur un réseau d’entreprise très restrictif, essayez en 4G.
