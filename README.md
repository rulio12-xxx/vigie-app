# Vigie Patrimoine — appli

Code de l'appli (GitHub Pages). **Aucune donnée ici** : le portefeuille est dans le dépôt privé `rulio12-xxx/vigie-patrimoine` (`donnees/portefeuille.json`), lu et écrit avec un jeton GitHub personnel gardé dans le navigateur.

- Source : `vigie-patrimoine/app/` (reconstruite avec `app/build.py`).
- Hors ligne : `sw.js` garde l'appli en cache ; la dernière copie des données reste consultable.

## Garde-fou (depuis le 04/12/2026)

Deux fois (25/11 et 28/11), un envoi fait à partir d'une **vieille copie** d'`index.html` a effacé des fonctions (courbe CAC 40, « Préparer les ordres », frais…).

- **Toujours partir de `index.html` de `main` (ou `app/index.html` de `vigie-patrimoine` à jour)**, jamais d'une copie locale ou d'un fichier du projet.
- `sentinelles.txt` liste un texte par fonction à garder. Le contrôle `.github/workflows/garde.yml` vérifie chaque envoi sur `main` : s'il manque un de ces textes, il **annule automatiquement** l'envoi (git revert) et l'appli reste dans son état précédent.
- Pour retirer volontairement une fonction, enlever sa ligne de `sentinelles.txt` dans le même envoi. Pour une nouvelle fonction importante, y ajouter une ligne.

## Ligne moyenne (04/12/2026)

L'en-tête affiche « Ligne moyenne PEA » : valeur moyenne des lignes du PEA et du PEA-PME seulement (avant le 04/12, le PER et le CTO étaient comptés et gonflaient le chiffre : 503 € au lieu de 174 €). Depuis la v200, la cible affichée est 6 % du PEA (≈ 16 lignes), calculée en direct ; l'info-bulle liste les lignes sous la cible.
