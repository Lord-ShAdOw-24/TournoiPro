# ARENA — Gestion de tournois

Application web autonome en HTML, CSS et JavaScript. Elle fonctionne dans un navigateur moderne et sauvegarde les tournois dans le `localStorage` de l'appareil.

## Lancer le site

1. Gardez `index.html`, `style.css` et `app.js` dans le même dossier.
2. Ouvrez `index.html` dans un navigateur, ou importez les trois fichiers dans un éditeur web comme WebCode.
3. Pour publier le site, importez le dossier dans un dépôt GitHub et activez GitHub Pages sur la branche et le dossier contenant `index.html`.

## Fonctionnalités de cette version

- Création et sauvegarde de plusieurs tournois sur un même navigateur.
- Export d’un tournoi au format JSON et import d’une sauvegarde sur un autre appareil.
- Format de référence pour 24 participants : 3 chapeaux de 8, tirage des trois têtes de série séparément, puis tirage des autres joueurs.
- Quatre tours de classement, regroupement par nombre de victoires et prévention des revanches.
- Pour les effectifs de 8 à 64 autres que 24 : système suisse général sur quatre tours, sans chapeaux fixes, avec huit qualifiés.
- Saisie des scores, forfaits, classements et phase finale.
- Quarts, demi-finales, match pour la troisième place et finale au meilleur des cinq sets.
- Départage à 5 points proposé pour les égalités parfaites détectées.

## Règles de score retenues

- Tours de classement : un set à 11 points, avec deux points d'écart.
- Phase finale : meilleur des cinq sets, chaque set à 11 points avec deux points d'écart.
- Forfait en tour de classement : score comptabilisé 11–0. En phase finale : victoire 3–0 en sets.
- En système suisse avec un effectif impair, un joueur reçoit un repos technique : une victoire est ajoutée, sans points ajoutés à sa différence.

## Limites importantes à connaître

- Cette version ne possède pas encore de comptes utilisateurs, de synchronisation en ligne, de rôles administrateur/arbitre ni de partage en temps réel entre plusieurs téléphones.
- Les données restent dans le navigateur : vider les données du site peut les supprimer. Exportez le tournoi en JSON pour en conserver une copie ou le transférer vers un autre appareil.
- Le format exact des trois chapeaux est réservé à 24 joueurs. Les autres effectifs passent en système suisse global.
- Un départage de deux joueurs est géré dans l'application. Une égalité impliquant trois joueurs ou plus peut nécessiter une décision/arbitrage manuel.
- Le bouton de forfait applique le score prévu par la version actuelle ; faites valider cette convention par l'organisation avant le tournoi.
