# TP : prédire le loyer d'un logement à Dakar

Introduction au Machine Learning · ISE2 2026 · Régression linéaire, Ridge et Lasso

- **Étudiant:** RIRADJIM NGARMOUNDOU TRESOR
- **Numéro TP :** 9159

## Objectif

Il s'agit dans ce TP d'estimer le loyer mensuel d'un logement à Dakar à partir de ses caractéristiques (surface, quartier, distance au centre, état, etc.). On compare trois modèles à savoir la régression linéaire, Ridge et Lasso. Les données sont synthétiques et il y'a 5 000 annonces pour le fichier complet dont 4 000 forment mon échantillon personnel.

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `tp_regression_9159.ipynb` | Notebook exécuté, avec toutes les sorties visibles |
| `rapport_tp_loyers_dakar_9159.docx` | Fiche de réponses complétée |
| `loyers_dakar.csv` | Données de départ (fichier complet, non modifié) |
| `environment.yml` | Liste des paquets de l'environnement conda (facultatif) |

## Environnement

Python 3.11 dans un environnement conda nommé `tp_loyers`. Versions utilisées : pandas 2.3.3, numpy 2.3.5, matplotlib 3.10.0, scikit-learn 1.9.1.

```
conda create -n tp_loyers python=3.11 -y
conda activate tp_loyers
pip install pandas numpy matplotlib scikit-learn jupyter ipykernel
python -m ipykernel install --user --name tp_loyers --display-name "Python 3.11 (tp_loyers)"
```

## Reproduire les résultats

1. Placer `loyers_dakar.csv` et le notebook dans le même dossier.
2. Activer l'environnement : `conda activate tp_loyers`.
3. Lancer `jupyter notebook`, ouvrir `tp_regression_9159.ipynb` et choisir le kernel `Python 3.11 (tp_loyers)`.
4. Faire Kernel → Restart & Run All.

Valeurs de contrôle : premier id `DK-11186` et somme de `nb_pieces` égale à 12 851 (Q1) ; 3 200 lignes d'apprentissage, 800 de test et première ligne de test `DK-60038` (Q11) ; R² = 0,772 pour le modèle linéaire (Q12).

## Méthode

- **Échantillon :** `sample(frac=0.8, random_state=9159)`, sans tri ensuite. `random_state=9159` est utilisé partout.
- **Corrections** (aucune ligne supprimée) : fusion des variantes de quartier (22 libellés, 17 quartiers réels), loyers saisis en FCFA divisés par 1000, surfaces dix fois trop grandes divisées par 10, distances nulles remplacées par la médiane du quartier, année 9999 traitée comme valeur manquante.
- **Variables :** `caution_fcfa` n'est pas utilisée, car elle vaut 2 ou 3 fois le loyer (fuite de données). `id_annonce` et `date_annonce` sont aussi exclues.
- **Préparation :** `meuble` en 0/1, variables indicatrices pour `quartier`, `type_bien` et `agence` (`drop_first`), imputation par la médiane et standardisation, apprises sur l'apprentissage uniquement.
- **Cible :** le loyer est modélisé en milliers de FCFA, puis RMSE et MAE sont convertis en FCFA.
- **Hyperparamètres :** alpha de Ridge et de Lasso choisis par `GridSearchCV` (`cv=5`) avec les grilles de l'énoncé.

## Résultats principaux

| Modèle | R² (test) | RMSE (FCFA) | MAE (FCFA) |
|---|---|---|---|
| Linéaire | 0,772 | 304 000 | 195 000 |
| Ridge (alpha = 1) | 0,772 | 304 000 | 195 000 |
| Lasso (alpha = 0,1) | 0,772 | 304 000 | 195 000 |

- Le Lasso avec alpha = 5 met 10 coefficients à zéro, dont `nb_photos`.
- Estimation du logement proposé à Mermoz : environ 764 000 FCFA par mois avec les trois modèles.
- Bonus : en prédisant le logarithme du loyer, le R² passe de 0,772 à 0,952.
- Modèle recommandé : Ridge (alpha = 1), de même performance que le modèle linéaire avec des coefficients plus stables.
