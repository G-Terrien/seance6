# seance6

Exemples du cours d'**enseignement scientifique – Terminale** sur l'intelligence artificielle.

## Contenu (`seance6.ipynb`)

Le notebook reprend l'intégralité de la fiche TP (« Séance 6 Ens Sc IA ») et **se répond entièrement dans Jupyter** : chaque question est suivie d'une cellule « Réponses » (double-clic pour écrire).

- **1°) Définition** : autonomie et adaptabilité.
- **Exemple 0** : IA or not IA ? — débat autour de 8 propositions (tableur, GPS, Spotify, Deep Blue…).
- **2°) Apprentissage Machine** : définition, puis les trois modalités :
  - **a) supervisé** — Exemple 1 : réseaux de neurones (Class'Code IAI, pixees.fr) ; Exemple 2 : courbes d'ajustement (régression linéaire) sur le **prix du m² dans le 6ᵉ arrondissement de Paris** (`data/donnees.txt`, année 0 = 2000) avec prédictions 2021 (à comparer au prix réel de 15 291 €), 2022 et 2050 (extrapolation peu fiable) ; Exemple 3 : plus proche voisin (diagnostic tumeurs malignes/bénignes, Geogebra).
  - **b) non supervisé** — Exemple 4 : Twitch (cartographie des chaînes, suggestions de streamers).
  - **c) par renforcement** — Exemple 5 : IA au jeu du bâton (type Fort Boyard ; entraînement commenté, table `V(s)` apprise, évaluation, puis jeu contre l'IA).
- **d) Bilan** : Quizz 1, 2, 3 (avec les schémas d'aide).
- **3°) Des limites ?** — Exemple 6 : robot Microsoft « Tay » (données d'entraînement polluées) ; Exemple 7 : algorithmes de suggestion YouTube (biais de confirmation, effet bulle, schéma à tracer en Python) ; Exemple 8 : lois de la robotique d'Asimov.
- **4°) Chasse au bogue** — faire deviner des chiffres manuscrits à une IA **scikit-learn** (k plus proches voisins) : consigne guidée (démarche exécuter → lire → localiser → corriger → vérifier), trois bogues à expliquer et corriger (savoir-faire exigible), puis **« faites deviner VOTRE écriture à l'IA »** : dessin sur grille papier 8×8 (`img/grille_vide.png` imprimable, à recopier en valeurs) ou photo du dessin convertie en 8×8 avec PIL — avec la discussion sur la représentativité des données d'entraînement. Nécessite scikit-learn (disponible sur Basthon).
- **Bonus (pour les plus rapides)** — test de diagnostic : tableau de contingence VP/FP/VN/FN et **formule de Bayes** (P(malade | test positif)).
- **Synthèse de la séance** et cellule `session_info` (versions utilisées).

## Utilisation

- Prérequis : Python 3 avec `pip install -r requirements.txt`, puis Jupyter (`jupyter lab`) ou VS Code.
- Exécuter les cellules dans l'ordre. Les exemples 1, 3 et 4 affichent des sites externes en iframe : connexion Internet et navigateur requis.
- La dernière cellule est interactive : taper 1, 2 ou 3 (bâtons à retirer) ; une valeur négative quitte le jeu.

## Charte graphique

Le TP respecte la charte des documents du cours (voir le dépôt `Generateur_figure`) :

- cadre et accents **cyan** `mycyan` — rgb 0, 0.83, 0.9 (`#00d4e6` en CSS) ;
- fonds **jaune** `myyellow` — rgb 1, 1, 0.8 (`#ffffcc`) ;
- encadrés façon `tcolorbox` : bordure cyan 2 pt, coins arrondis, ombre portée ; erreurs en rouge ;
- corps en police **serif**, y compris les figures matplotlib (`font.family = serif`).

Les encadrés des cellules markdown et les figures respectent cette charte ; à conserver pour toute évolution du TP. Les encadrés HTML s'affichent dans Jupyter (GitHub en simplifie le style).
