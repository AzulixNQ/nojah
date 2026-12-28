# Noweiz HUB

Le site de Noweiz HUB, avec Nojah (order flow) et Weizix (ICT) : https://noweiz.com/ (l'ancien lien https://azulixnq.github.io/nojah/ y renvoie).

- `index.html` : la page (le style et le script sont dedans, aucun service extérieur).
- `img/certificats/` : les 20 preuves de payout de Nojah et Weizix, qui tradent ensemble sur les mêmes comptes : 13 certificats Lucid Trading, 4 preuves Topstep, 2 certificats FTMO et l'historique Topstep (`topstep-historique.webp`, pour le premier payout, 870 $ le 20/08/2025). Ce sont les fichiers d'origine envoyés par Nojah le 28/12/2026, seulement réduits ; les QR codes restent visibles à sa demande. `img/lucidmaxx.webp` : l'invitation LucidMaxx, recadrée.
- `fonts/` : la police du site (licence SIL Open Font License 1.1, voir `fonts/OFL.txt`).
- `og.jpg` : l'image qui s'affiche quand on partage le lien. `favicon.svg` et `apple-touch-icon.png` : les icônes.
- `apercu/` : l'ancien lien de l'aperçu, qui renvoie vers la page.
- `academy/` : **un autre site**, le site de Noweiz Academy (liste d’attente et comptes), servi sous `academy.noweiz.com` (`test.noweiz.com` y renvoie). Il est rangé ici parce que l'offre OVH Perso n'accepte qu'un seul site relié à GitHub. Son code source est dans le dépôt `AzulixNQ/noweiz-academy` ; voir `academy/LISEZMOI.md`.

Mise en ligne : hébergement OVH (offre Perso), site « Noweiz HUB », dossier `hub`, relié par Git à ce dépôt, branche `main`. Après un envoi sur GitHub : console OVH > Hébergements web > Mes sites > ⋮ du site > Git > Déployer. `.htaccess` renvoie `www`, `noweiz.fr` et `noweiz.eu` vers `https://noweiz.com/`. GitHub Pages reste actif seulement pour renvoyer l'ancien lien.

## Les rubans de lumière (22/11)
`rubans.js` dessine les rubans blancs et argentés derrière la page (WebGL). C'est une copie de `academy/assets/rubans.js` (le même fichier que Noweiz Academy, réglé ici avec `data-teinte="argent"` sur la toile) : en cas de changement, recopier l'un dans l'autre.
