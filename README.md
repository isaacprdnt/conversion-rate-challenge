# Conversion Rate Challenge 📈

## Contexte
Compétition de type Kaggle organisée par datascienceweekly.org. L'objectif est 
de prédire si un visiteur du site va s'abonner à la newsletter, à partir de 
quelques variables comportementales et démographiques.

## Problématique
Peut-on identifier, parmi les visiteurs d'un site, ceux qui sont susceptibles 
de convertir — et quels leviers activer pour améliorer ce taux ?

## Stack
`Python` | `Pandas` | `Scikit-Learn` | `Plotly`

## Workflow
1. **EDA & Preprocessing** — Exploration, nettoyage, encodage, normalisation, 
   gestion du déséquilibre des classes (3.2% de convertis)
2. **Modélisation** — Baseline Logistic Regression + Random Forest + 
   Gradient Boosting + LR balanced
3. **Sélection du modèle** — Comparaison par F1-score, analyse overfitting
4. **Inférence** — Prédictions sur données test exportées en `.csv`
5. **Recommandations business** — Leviers actionnables identifiés via 
   l'analyse des coefficients

## Résultats

| Modèle | F1 Train | F1 Test |
|---|---|---|
| LR Baseline ✅ | 0.7643 | 0.7591 |
| Random Forest | 0.8053 | 0.7401 |
| LR Balanced | 0.5118 | 0.5116 |
| Gradient Boosting | 0.8053 | 0.7374 |

**Modèle retenu : Logistic Regression baseline** — meilleur F1 test et 
meilleure généralisation (écart train/test : 0.0052).

## Insights clés
- 🌍 Les visiteurs allemands, britanniques et américains convertissent 
  significativement plus que les visiteurs chinois
- 📄 `total_pages_visited` est le levier le plus actionnable
- 👤 Les nouveaux utilisateurs convertissent moins → onboarding dédié recommandé

## Tags
`MACHINE LEARNING` | `CLASSIFICATION` | `F1-SCORE` | `DÉSÉQUILIBRE DES CLASSES`
