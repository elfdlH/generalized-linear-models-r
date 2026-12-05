# 📊 Modèles Linéaires Généralisés (GLM) — Travaux Pratiques

Ce dépôt regroupe deux travaux pratiques réalisés en **2025–2026** à l'**INSEA (Rabat)** dans le cadre du module **Modèles Linéaires Généralisés (GLM)**, encadré par **Mme Fadoua BADAOUI**.

---

## 1. 🫀 Régression Logistique — Prédiction du Risque Coronarien (Framingham)

* **Auteure :** EL FADILI Hajar
* **Outil :** R (`MASS`, `ResourceSelection`, `pROC`, `caret`)
* **Dataset :** Framingham Heart Study (4 238 patients, 16 variables)

### Résumé
Modélisation du risque de maladie coronarienne à 10 ans (`TenYearCHD`) sur des données médicales déséquilibrées (~15 % de cas positifs).
* **Méthodologie :** Imputation hybride (médiane/mode), division stratifiée (80/20) et sélection pas-à-pas par critère **Stepwise AIC** retenant 7 facteurs clés (âge, sexe, tabagisme, antécédents d'AVC, cholestérol, pression systolique, glycémie).
* **Validation & Résultats :** Test d'Hosmer-Lemeshow validé ($p = 0,1908$), **AUC = 0,734**, et optimisation du seuil de décision à **0,25** (au lieu de 0,50) pour maximiser la sensibilité médicale et réduire les faux négatifs.

---

## 2. 🚲 Régression de Poisson — Demande de Vélos à Séoul

* **Auteures :** EL FADILI Hajar & OUFKIR Zineb
* **Outil :** Python (`Pandas`, `NumPy`, `Scikit-learn`, `Statsmodels`, `Matplotlib`)
* **Dataset :** Seoul Bike Sharing Demand (8 760 observations horaires, 2017–2018)

### Résumé
Modélisation du nombre horaire de locations de vélos en fonction des conditions météorologiques et temporelles via une approche log-Poisson.
* **Méthodologie :** Filtrage des jours ouvrés, standardisation des variables (`StandardScaler`) et division stratifiée (80/20).
* **Résultats :** Impact majeur de la température ($\times 1,82$), de l'heure ($\times 1,32$) et de l'humidité ($\times 0,68$). Sur la détection des heures de forte affluence ($> 500$ vélos/h), le modèle atteint une **AUC de 0,927**.
