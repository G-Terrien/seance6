# seance6

Exemples du cours d'**enseignement scientifique – Terminale** sur l'intelligence artificielle.

## Contenu (`seance6.ipynb`)

- **Exemple 0** : IA or not IA ? — débat autour de 8 propositions (tableur, GPS, Spotify, Deep Blue…).
- **Exemple 1** : réseaux de neurones — simulateur Class'Code IAI (pixees.fr).
- **Exemple 2** : courbe d'ajustement (régression linéaire) en Python sur `data/donnees.txt` — contexte : nombre d'abonnés d'une chaîne Twitch relevé chaque jour (jour 9 perdu) — avec prédictions interpolée (`x = 9`, fiable), extrapolée courte (`x = 22`) et lointaine (`x = 50`, peu fiable, à vérifier sur la vraie chaîne).
- **Exemple 3** : plus proche voisin (Geogebra).
- **Exemple 4** : données massives (Twitch).
- **Exemple 5** : IA qui apprend par renforcement au jeu du bâton (entraînement commenté, table `V(s)` apprise, évaluation, puis jeu contre l'IA).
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
