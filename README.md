# Modèles Statistiques en Santé

## Association entre la consommation de sucres et les symptômes dépressifs

**Master 2 Mathématiques et Applications**  
**Parcours Simulation Numérique pour la Santé (SNS)**  
Université de Rennes

**Auteur :** Beining SAN

---

**Accès rapide au projet**

[📄 Consulter le notebook en ligne](https://beiningsan.github.io/Modeles-Statistiques-en-Sante/Projet_biostat_SAN_Beining.html) | [💻 Code source R Markdown](Projet_biostat_SAN_Beining.Rmd)

---

## 1. Objectif du projet

L'objectif de ce projet est d'étudier l'association entre la consommation
de sucres totaux et la sévérité des symptômes dépressifs chez les adultes,
à partir des données de l'enquête américaine NHANES 2017-2018.

## 2. Données

Les données proviennent de trois tables NHANES :

| Table | Description |
|:------|:------------|
| DEMO_J | Données démographiques |
| DPQ_J | Questionnaire sur les symptômes dépressifs (PHQ-9) |
| DR1TOT_J | Apports alimentaires du premier jour |

Après nettoyage, l'échantillon comprend **4 538 participants** âgés
de 20 ans ou plus.

## 3. Méthodes statistiques

- Préparation et nettoyage des données
- Construction du score PHQ-9
- Statistiques descriptives
- Régression logistique multinomiale
- Estimation des Relative Risk Ratios (RRR)
- Calcul des intervalles de confiance à 95 %
- Prédiction des probabilités selon différents profils

Deux modèles sont comparés, l'un non ajusté et l'autre ajusté sur
l'âge, le sexe, le niveau d'éducation et l'apport énergétique total.

## 4. Résultats principaux

| Symptômes dépressifs | Effectif | Pourcentage |
|:---------------------|---------:|------------:|
| Minimaux | 3 374 | 74,3 % |
| Légers | 762 | 16,8 % |
| Modérés à sévères | 402 | 8,9 % |

Après ajustement, une consommation plus élevée de sucres totaux est
associée à des symptômes dépressifs modérés à sévères.

Aucune association statistiquement significative n'est observée pour
les symptômes légers.

## 5. Environnement de travail

- R
- RStudio
- R Markdown

### Packages utilisés

- `nhanesA`
- `dplyr`
- `VGAM`
- `knitr`

## 6. Fichiers du projet

| Fichier | Description |
|:--------|:------------|
| [Notebook R Markdown](Projet_biostat_SAN_Beining.Rmd) | Code source et analyse statistique |
| [Version HTML](https://beiningsan.github.io/Modeles-Statistiques-en-Sante/Projet_biostat_SAN_Beining.html) | Consultation en ligne du notebook avec les résultats et les graphiques |

## 7. Références

- [NHANES 2017-2018](https://wwwn.cdc.gov/nchs/nhanes/continuousnhanes/default.aspx?BeginYear=2017)
- Zhang et al. (2024). Association between dietary sugar intake and depression in US adults. *BMC Psychiatry*.
  



