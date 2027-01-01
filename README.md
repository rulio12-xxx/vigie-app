# Vigie Patrimoine — appli

Code de l'appli (GitHub Pages). **Aucune donnée ici** : le portefeuille est dans le dépôt privé `rulio12-xxx/vigie-patrimoine` (`donnees/portefeuille.json`), lu et écrit avec un jeton GitHub personnel gardé dans le navigateur.

- Source : `vigie-patrimoine/app/` (reconstruite avec `app/build.py`).
- Hors ligne : `sw.js` garde l'appli en cache ; la dernière copie des données reste consultable.

## Garde-fou (depuis le 04/12/2026)

Deux fois (25/11 et 28/11), un envoi fait à partir d'une **vieille copie** d'`index.html` a effacé des fonctions (courbe CAC 40, « Préparer les ordres », frais…).

- **Toujours partir de `index.html` de `main` (ou `app/index.html` de `vigie-patrimoine` à jour)**, jamais d'une copie locale ou d'un fichier du projet.
- `sentinelles.txt` liste un texte par fonction à garder. Le contrôle `.github/workflows/garde.yml` vérifie chaque envoi sur `main` : s'il manque un de ces textes, il **annule automatiquement** l'envoi (git revert) et l'appli reste dans son état précédent.
- Pour retirer volontairement une fonction, enlever sa ligne de `sentinelles.txt` dans le même envoi. Pour une nouvelle fonction importante, y ajouter une ligne.

## VE/EBITDA et cartes lisibles en entier (01/01/2027, v237)

Demandes de Rulio12 : le **VE/EBITDA** s'affiche à côté du VE/EBIT, sur sa propre ligne, pour information (ni étoile ni effet sur les prix ; calcul : `vebit.py` du dépôt privé). Le bloc des critères n'est **plus coupé à 8 lignes** : la carte s'allonge. Avant tout ajout sur une carte, vérifier à 360, 393 et 412 px qu'aucun texte n'est coupé.

## Objectif du PEA : 22 lignes (28/12/2026, v235)

Demande de Rulio12 (« Objectif du pea 22 lignes ») : `LIGNES_MAX` passe de 30 à 22. L'en-tête affiche « objectif 22 lignes » et le nombre de lignes de trop ; à partir de 22 lignes, « Préparer les ordres » avertit sur les achats qui ouvriraient une nouvelle ligne au PEA. Renforts non concernés, aucune vente forcée.

## Page « 🏦 Autres placements » (28/12/2026, v234)

Demande de Rulio12 : calculer les rendements des livrets, des Grands Livrets CMB, des comptes à terme et des comptes à terme progressifs, sur une page ouverte par un bouton en haut et refermée par « ✕ Fermer » (ou le bouton retour du téléphone). Montants, taux et échéances se saisissent dans la page et sont gardés dans le dépôt privé (`journal.placements`) ; aucun montant n'est dans ce dépôt. Calcul : `placCalc` et `placTotaux` (intérêts sur un an au taux en cours, 31,4 % d'impôt sauf livrets réglementés). Depuis la v236, rubrique « Assurances vie » : rendement supposé après frais, 17,2 % de prélèvements sociaux, total séparé car non garanti. Taux publics des modèles de saisie : `PL_MOD`, à revoir à chaque révision (1er février, 1er août).

## Nombre de lignes du PEA : 30 au plus (24/12/2026, v232 ; remplacé par 22 le 28/12)

Demande de Rulio12 (« cible 27 à 34 lignes passe en règle à calcul à 30 max ») : la cible de l'en-tête reste calculée (capital du PEA ÷ 250 € à ÷ 200 €) mais ne dépasse plus 30 lignes (`LIGNES_MAX`, `lignesPea()`). Quand le plafond est atteint, « Préparer les ordres » avertit sur les achats qui ouvriraient une nouvelle ligne au PEA ; les renforts ne sont pas concernés et aucune vente n'est forcée. Depuis la v233 (« Non pas compter les stockage »), le monétaire Amundi et l'ETF Stoxx 600 (`OJ_STOCK`) ne comptent plus comme des lignes, ni dans la ligne moyenne ; leur valeur reste dans le capital.

## Vente par paliers (23/12/2026, v231)

Demande de Rulio12 (« Petit à petit tout les +5% », Safran) : la ligne affiche, après sa cible, « 🪜 palier 1/5 : vendre 47 titres, puis 346,50 €, … ». Le plan (`vente.paliers`) est suivi par le robot ; l'appli l'affiche seulement (`palTxt`).

## « Proches » = moins de 2 %, sans exception (22/12/2026, v230)

« Proches de l'achat » et « Proches de la vente » n'ajoutent plus de ligne d'office : il faut être à moins de 2 % du seuil, à 15 jours d'une échéance, ou relever d'une alerte propre à la ligne (attente d'un creux, note dégradée…). Quand il n'y en a aucune, le bouton affiche 0 et aucune vignette n'est colorée. Avant, l'appli ajoutait d'office la ligne la moins éloignée, « La plus proche » (règle du 07/11/2026) : un ETF obligataire à 3,6 % au-dessus de son seuil paraissait proche de l'achat.

## Lien « cours en direct » des actions belges (22/12/2026, v229)

Signalé par Rulio12 (« Deme groupe, le lien ne marche pas ») : l'appli fabriquait une adresse Boursorama de la Bourse de Paris (`1rPDEME.BR`), qui n'existe pas. Préfixes utilisés par `liveUrl()` : Paris `1rP`, Amsterdam (code en `.AS`) `1rA`, Bruxelles (code en `.BR`) `FF11-`, toujours sans le suffixe Yahoo. Corrige DEME, Ackermans & van Haaren, CMB.TECH, Econocom et EVS, et toute action belge ajoutée ensuite.

## Bouton « 🧭 Recherche de titres » (21/12/2026, v228)

Demande de Rulio12 (« Je parle de recherche de titres ») : en haut, à côté de « Recherche de creux ». Sert à trouver de **nouvelles idées d'achat**, comme les recherches faites jusqu'ici à la main (crible PER, hausses et baisses, thèmes, SBF 120). On choisit : place (Paris, Amsterdam, Bruxelles ou les trois), taille (toutes > 50 M€, grandes > 2 Md€, moyennes 300 M€-2 Md€, petites 50-300 M€), secteur, ordre de notation (plus grosses, PER le plus bas, plus loin du plus haut 12 mois, plus fortes baisses ou hausses du jour), nombre de valeurs notées (30 à 150), étoiles minimum, PER maximum, « seulement dans le filtre PER d'achat », « seulement les non suivies » ; ou une liste de valeurs tapée. L'appli lance `recherche_titres.yml` du dépôt privé (robot GitHub, sans IA, 1 à 2 minutes, même jeton que « Rafraîchir les cours »), attend le résultat dans `donnees/recherches/titres.json` puis affiche chaque valeur retenue : note ★ et critères, cours, seuil d'achat Vigie et écart, valeur H, PER (analystes et publié), filtre PER ✔/✘, étoiles de Lynch, analystes (objectif, nombre, potentiel), plus haut 12 mois, capitalisation, montant échangé par jour, déjà suivie ou non, et si les règles pourraient l'acheter (filtre PER et 3★ ou étoile de Lynch). Les valeurs notées mais écartées par les critères sont listées à part. Bouton **« Suivre »** (deux clics : « Suivre » puis « Confirmer ») : lance `ajouter.yml` pour cette seule valeur (PEA, en surveillance), puis resynchronise. Les 10 dernières recherches restent consultables d'un clic. Fonctions `openTitres`, `titresHtml`, `brancherSuivre` (index.html), `rechercheTitres`, `lireTitres`, `suivreValeur` (stockage.js).

## Bouton « 🔎 Recherche de creux » (21/12/2026, v227)

Demande de Rulio12 (« un bouton pour faire une recherche ») : en haut, à côté de « Préparer les ordres ». On tape une valeur suivie ou non (nom, code Yahoo ou ISIN). L'appli lance le workflow `recherche_creux.yml` du dépôt privé (robot GitHub, sans IA, environ 1 minute, même jeton que « Rafraîchir les cours » avec « Actions : read and write »), attend le résultat dans `donnees/recherches/creux.json` puis l'affiche : cours, plus haut/bas 12 mois, supports avec la chance de les toucher d'ici 1 et 3 mois, prix suggéré (support le plus bas qui garde au moins une chance sur deux en 3 mois), note et seuil Vigie (et signal d'achat du jour si la valeur est suivie), analystes, trésorerie des sociétés qui brûlent du cash. Les 20 dernières recherches restent consultables d'un clic. Fonctions `openCreux`, `creuxHtml` (index.html), `rechercheCreux`, `lireRecherches` (stockage.js). Rien n'est modifié dans le portefeuille.
## Limite d'achat d'un pari « Paris » (21/12/2026, v226)

Encadré « Paris » : une idée pas encore achetée qui a une limite d'achat (`journal.paris.liste[].achat`, saisie dans `lignes[id].pari.achat`) affiche « Achat à cours limité ≤ X € » sous sa thèse ; l'état « achat possible » (cours ≤ limite, posé par le robot qui notifie une fois « 🛒 PARI ») est en vert comme « sortie atteinte ». Premier usage : Nanobiotix, limite 16,90 €.

## Ordre de vente des ETF du CTO dans les commentaires (20/12/2026, v225)

Demande de Rulio12 (« Applique aux commentaires cto ») : chaque ligne du CTO détenue qui a un ordre de vente (`vente.ordre`) affiche dans ses commentaires 💬 « 🎯 Vente N parts à X € jusqu'au … · gain net ≈ … · puis … » (`ordreCtoTxt`). Gain net = PRU frais d'achat compris, courtage de vente 0,35 %, avant impôt. Le robot calcule aussi la chance de vente à 12 mois de ces ETF (ligne verte/orange/rouge sous le PRU). Au 20/12 : CHIP 105 €, Franklin Asia 40 €, Franklin China 27,20 €, REMX 10,50 €. Si l'ordre porte `alerteMontee` (CHIP), le commentaire ajoute « 🔔 alerte si +10 % en 5 séances ou à 5 % du prix ».

## 3e ordre près du support (01/01/2027, v239)

Une valeur n'apparaît en « Achat 3e ordre (essai) » que si son cours est à 3 % au plus de son plus bas de 6 mois en clôture (choix de Rulio12). Le robot (`appliquer.ORDRE3_SUPPORT`) décide ; la carte affiche ce plus bas (`ordre3.plusBas6`).

## Filtre PER publié jusqu'à 10 (01/01/2027, v238)

Le plafond du filtre d'achat revient de 10,5 à 10 (choix de Rulio12 après test : +15,9 %/an contre +11,3 de 2023 à 2026). Le robot (`appliquer.PER_MAX`) décide ; l'appli ne change que ses textes. La porte de Lynch couvre de nouveau 10 à 15. Une valeur déjà vendue n'apparaît plus en 2e ou 3e ordre tant que son cours dépasse son prix de rachat.

## Filtre PER publié jusqu'à 10,5 (15/12/2026, v224, remplacé le 01/01/2027)

Le plafond du filtre d'achat passe de 10 à 10,5 (décision de Rulio12 : les PER ne sont pas précis au jour près). Le robot (`appliquer.PER_MAX`) décide ; l'appli ne change que ses textes (légende du filtre, info-bulle du PER comptable). La porte de Lynch couvre maintenant 10,5 à 15.

## Ordre qui expire bientôt (15/12/2026, v223)

Sous « ● Vente … % de chance en 12 mois », une ligne orange « ⏳ ordre jusqu'au 24/12/26 : 38 % de chance d'ici là » quand l'ordre de vente (`vente.ordre.validite`) expire dans 90 jours ou moins (rouge la veille, « ordre expiré le … : à relancer » après). Chance calculée par le robot (`vente.ordre.chanceAvantExpiration`), qui envoie aussi une notification la veille et le lendemain. Fonction `expTxt`. Dans le tableau « 🛟 Sortie sans perte », un ordre choisi par Rulio12 au-dessus du point mort (`vente.ordre.choixSortie`) apparaît « ordre en place ».

## Case « Note dégradée » : sortie sans perte (14/12/2026, v222)

Carte de filtre « Note dégradée » (clé `degr`) après « Vente peu probable » (demande de Rulio12 : vérifier la stratégie quand une note est dégradée, sans perdre d'argent). Elle n'affiche que les **actions long terme détenues notées 2★ ou moins** pour lesquelles le robot a écrit `vente.sortieSansPerte`. Quand le filtre est actif, un tableau « 🛟 Sortie sans perte » s'affiche en tête de liste : ligne, point mort net (PRU frais d'achat inclus + 0,35 % de frais de vente − dividendes perçus), écart au cours, chance de le toucher en 12 mois, action selon la règle du robot (`SORTIE_NOTE`, proposée « hybride +5 % » : « ordre à X € » au point mort si la ligne est en perte, « ordre à X € » à +5 % net ou « vendre au cours » si elle est au-dessus ; « garder l'ordre » en vert avec la règle « hybride »). Chaque vignette concernée porte aussi une ligne « 🛟 Point mort … ». Rien n'est passé d'office.

## Bouton « Vente peu probable » (14/12/2026, v221)

Nouvelle carte de filtre dans la rangée des signaux, juste après « Achat 3e ordre (essai) » (demande de Rulio12) : elle n'affiche que les **lignes détenues dont la chance de vente à 12 mois est en rouge** (moins de 35 %, `vente.chance12.couleur === "rouge"` calculé par le robot). Couleur rouge #d73027, comme le texte « ● Vente … % de chance en 12 mois ». Clé `lowsell`. Le 14/12 : 7 lignes (Precia, Crédit Agricole, ABC arbitrage, LDC, Coface, Fountaine Pajot, Maurel & Prom).

## Pastille « PER 2026 » (13/12/2026, v220)

La pastille PER sous le cours affiche l'année du BPA estimé en entier, en petit et non gras : « PER <small>2026</small> 12,4 » au lieu de « PER 26e 12,4 » (demande de Rulio12). Classe CSS `.perb .pery`. La ligne « compta 2025 : y » en dessous ne change pas.

## Prix de vente et gain net en texte (13/12/2026, v219)

Chaque action vendue (en tout ou en partie) affiche dans sa ligne de commentaires 💬 : « 💰 Vendue 209,00 € le 07/12/26 (1 titre) · gain net +31,96 € (+18,1 %) ». Source : dernière vente du journal des transactions (exécutions du même jour regroupées) ; gain net = montant − frais de vente − PRU (frais d'achat compris) × quantité ; à défaut, `vendu.prix` seul. PEE exclu (retraits). Fonction `venteTxt`.

## « Proches de l'achat » = achats possibles seulement (09/12/2026, v213)

Une action à moins de 2 % de son seuil n'est plus comptée dans « Proches de l'achat » si elle ne serait de toute façon pas proposée : note 0-2★ sans étoile de Lynch (règle du 08/11/2026) ou hors filtre PER (`achat.horsFiltre`, calculé par le robot dès 2 % au-dessus du seuil). Sa tuile reste « Achat en veille » avec « seuil proche, mais … : ne sera pas proposé à l'achat ». Fonction `blocAchat()`.

## PER hors plus-value exceptionnelle (11/12/2026, v214)

Quand le BPA estimé de Yahoo inclut un gain ponctuel (vente d'une activité…), le robot garde le BPA récurrent dans `analyse.estimations` et le chiffre brut dans `analyse.estimationsYahoo`. L'info-bulle de la pastille PER ajoute « (hors exceptionnel ; Yahoo x € avec la plus-value) » et le détail de l'analyse affiche une ligne « BPA estimé corrigé » (texte de `analyse.estimationsRecurrentes.note`). Premier cas : Sogeclair, 2026e 2,21 € au lieu de 5,60 € (vente de l'ingénierie Airbus à Akkodis) → PER 15 au lieu de 5,9.

## PER au cours du jour dans les critères (09/12/2026, v212)

Le bloc des critères affiche « (au cours du jour : x) » à côté du critère PER de la note Higgons quand le cours a bougé depuis le recalcul mensuel de la note (exemple : Nexans, −23 % le 09/12, critère « PER 17,1 » de la note du 06/12 → au cours du jour 13,2). Si le seuil de la 1re étoile (12,9) est franchi, la mention ajoute « → 1re étoile gagnée/perdue au recalcul du 1er du mois » : la note elle-même reste recalculée une fois par mois. Le détail de l'analyse montre aussi « PER (note) · au cours du jour ». Les étoiles de Lynch utilisent maintenant ce même PER du jour (robot, `lynch.py`).

## Durée de détention moyenne (06/12/2026, v206)

L'en-tête affiche « Détention moyenne X mois · ventes Y mois · objectif ≤ 7 mois » : âge moyen des actions détenues au PEA et au PEA-PME depuis leur premier achat, et durée moyenne des ventes réalisées (journal des transactions). Les lignes achetées avant le début du suivi (20/10/2026) sont comptées depuis cette date : la durée est alors marquée « minorée ». Les lignes de plus de 12 mois sont comptées en rouge ; l'info-bulle détaille ventes et lignes anciennes. L'objectif vient d'un backtest de 10 ans (achats en repli vendus à +20 % : 6,2 mois en moyenne, 7,3 mois d'âge moyen en portefeuille).

## Ligne moyenne (04/12/2026)

L'en-tête affiche « Ligne moyenne PEA » : valeur moyenne des lignes du PEA et du PEA-PME seulement (avant le 04/12, le PER et le CTO étaient comptés et gonflaient le chiffre : 503 € au lieu de 174 €). Depuis la v200, la cible affichée est 6 % du PEA (≈ 16 lignes), calculée en direct ; l'info-bulle liste les lignes sous la cible.

**Chance de vente à 12 mois (v205, 06/12/2026)** : chaque action détenue affiche « ● Vente xx € : yy % de chance en 12 mois », en vert (≥ 60 %), orange (35-60 %) ou rouge (< 35 %). Le chiffre est calculé par le robot (`vente.chance12` dans `portefeuille.json`) ; les seuils de couleur ont été calibrés sur 10 ans d'historique (159 actions) : une chance annoncée de 30-40 % a donné une vente 34 fois sur 100, 60-70 % → 64 fois. Repère seulement, aucun ordre modifié.

**Chance corrigée d'après les plus hauts de séance (v207, 06/12/2026)** : un ordre limite passe dès que le cours du jour touche le prix. Testé sur 10 ans de plus hauts réels (155 actions) : la formule seule était un peu optimiste entre 25 et 55 % (35 % annoncé → 31 % réel) ; la chance affichée est maintenant corrigée (formule seule visible au survol).

**Revente à +20 % net de tous les frais (v211, 07/12/2026)** : le prix de revente proposé (bouton « Préparer les ordres », repère +20 % des cartes) = PRU × 1,20 ÷ (1 − 0,35 %), arrondi au centime supérieur ; le PRU contient déjà les frais d’chat.
