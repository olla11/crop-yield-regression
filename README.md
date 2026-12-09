# Prédiction des rendements agricoles : un score honnête plutôt qu'un score parfait

Prédire le rendement de 10 cultures dans 101 pays (1990 à 2013) à partir de la température, de la pluviométrie et des pesticides, en traquant les biais qui gonflent artificiellement les performances.

## Données
[Crop Yield Prediction Dataset](https://www.kaggle.com/datasets/patelris/crop-yield-prediction-dataset) (Kaggle), fichier `yield_df.csv` : 28 242 lignes. Rendement converti de hg/ha en t/ha.
Le fichier n'est pas inclus : téléchargez-le et placez-le dans `data/`.

## Ce que l'enquête a révélé

**1. Un premier score trop beau pour être vrai.** Avec un découpage aléatoire, une forêt aléatoire obtient un R² de 0,987 et une erreur moyenne (MAE) de 0,35 t/ha.

**2. 53,5 % de doublons.** La même combinaison pays + culture + année apparaît plusieurs fois (une ligne par station de température). Des quasi-copies se retrouvent dans l'entraînement et le test : le modèle se souvient au lieu de prédire. Les doublons ont été fusionnés (moyenne des températures), soit 13 130 lignes.

**3. Validation temporelle.** Entraînement sur 1990 à 2009, test sur 2010 à 2013, comme dans un vrai usage où l'on prédit le futur.

## Résultats (test 2010 à 2013)

| Méthode | MAE (t/ha) | R² |
|---|---|---|
| Moyenne globale | 6,21 | 0,00 |
| « Comme d'habitude » (moyenne par pays et culture) | 1,73 | 0,867 |
| Forêt aléatoire | **1,16** | **0,931** |

La forêt réduit l'erreur de **33 %** par rapport à une prévision fondée sur les rendements habituels de chaque pays.

## Une variable climatique en trompe-l'œil
L'importance par permutation place la pluviométrie parmi les variables les plus influentes. Pourtant, `average_rain_fall_mm_per_year` est une **moyenne fixe par pays** : elle ne varie jamais d'une année à l'autre. Elle sert au modèle à reconnaître le pays, pas à mesurer l'effet de la pluie. La retirer ne dégrade la MAE que de 0,05 t/ha.

**Importance d'une variable ne veut pas dire effet causal.**

## Limites et suite
- Les rendements des tubercules sont pesés frais, ceux des céréales en grain sec : les comparer directement n'a pas de sens agronomique.
- Les pesticides sont en tonnes totales par pays, pas par hectare.
- Pour mesurer l'effet réel du climat, il faut des pluies annuelles (CHIRPS, NASA POWER) : c'est l'objet d'un prochain projet sur le Bénin.

## À quoi ça sert concrètement
Anticiper les rendements d'une campagne pour planifier les approvisionnements, et surtout savoir quand un modèle mérite d'être cru avant de l'utiliser pour décider.

## Reproduire
```bash
git clone https://github.com/olla11/crop-yield-regression.git
cd crop-yield-regression
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```
Puis ouvrez `notebooks/01_regression.ipynb`.