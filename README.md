# AutoCompEval – S'auto-évaluer et observer par compétences (MesAppsEPS Élève)

Version élève de [CompEval](https://vinztoc.github.io/CompEval_EPS/). Adresse : https://vinztoc.github.io/AutoCompEval_EPS/

## Fonctionnement
1. **Grilles** : l'élève récupère les grilles de son professeur (partagées depuis CompEval, bouton « 📤 Partager ») en scannant le QR code, en ouvrant le lien ou le fichier .json. Une grille déjà reçue est mise à jour si le professeur la repartage. L'élève peut aussi créer ses propres grilles (compétences, niveaux, couleurs, barème, texte et/ou image dans chaque case) et les montrer à un camarade par QR code.
2. **Évaluer** :
   - 🙋 **Je m'auto-évalue** : l'élève identifié par le portail élève (`eleve-core.js`) ;
   - 👀 **J'observe un camarade** : l'élève saisit le prénom, le nom et la classe du camarade observé.
   Il touche la case du niveau atteint pour chaque compétence, ajoute un commentaire, puis « ✅ Terminer et afficher le QR code ».
3. **Transmission au professeur** : le QR code est scanné dans CompEval (bouton « 📷 QR élève »). L'onglet « 📜 Historique » permet de le réafficher, ou d'afficher un seul QR code pour toutes les saisies du jour.

## Données
- Grilles et historique : localStorage `autocompeval_v1` (cet appareil). Sur une tablette partagée, l'historique est filtré par élève identifié.
- Chaque saisie est aussi enregistrée dans les données de l'élève (`ELEVE.enregistrer('autocompeval', ligne)`) : feuille « autocompeval » de son fichier .xlsx (bouton « ⬇ Mes données »), importable dans MesAppsEPS Prof.
- QR code (module commun QRX, `biblio-qr.js`) : `{app:'autocompeval', type:'resultats', v:1, grilles:[…], res:[{gi, date, mode:'auto'|'obs', cible:{nom,prenom,classe}, obs, c:[niveaux], com}]}`. Pour une grille du professeur, seule sa référence est envoyée (`{ref, nom, ni, nn}`) ; une grille créée par l'élève est envoyée complète (sans images), et CompEval la crée.

## Fichiers communs
`eps-core.js`, `eleve-core.js` (portail élève), `biblio-partage.js` + `biblio-qr.js` (partage et QR code), `portail-barre.js` (`data-pdc="eleve"`), `footer.js`, `nouveautes.js`. Logo identique à CompEval.
