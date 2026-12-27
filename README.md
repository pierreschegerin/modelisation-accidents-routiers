# Modélisation de la sévérité et de la fréquence des accidents routiers

Projet de mathématiques appliquées (1A, ENSIMAG) – équipe 55.

Étude de l'accidentologie routière à partir des bases de l'ONISR (accidents corporels de l'année 2018) : construction de scores de sévérité, modèle linéaire, partitionnement et régression de Poisson.

[Télécharger le rapport](modellineaire/rapport.pdf?raw=true)

## Table des matières

- [Aperçu du projet](#aperçu-du-projet)
- [Arborescence du projet](#arborescence-du-projet)
- [1. Scores de sévérité](#1-scores-de-sévérité)
- [2. Données manquantes et imputation](#2-données-manquantes-et-imputation)
- [3. Modèle linéaire](#3-modèle-linéaire)
- [4. Partitionnement (clustering)](#4-partitionnement-clustering)
- [5. Régression de Poisson](#5-régression-de-poisson)
- [6. Fréquence rapportée au trafic](#6-fréquence-rapportée-au-trafic)
- [Données](#données)

## Aperçu du projet

L'objectif est d'étudier la sévérité et la fréquence des accidents de la route :

- construire plusieurs scores de sévérité (absolu, normalisé, focus sur le nombre de tués, coût sociétal normalisé) ;
- explorer et reconstituer les données manquantes de la base ONISR ;
- déterminer le meilleur modèle linéaire pour prédire un score de sévérité à partir des variables explicatives ;
- rechercher des regroupements spatiaux ou non par des méthodes de partitionnement ;
- modéliser la fréquence des accidents par une régression de Poisson avec une mesure d'exposition ;
- rapporter la fréquence au trafic observé pour estimer un taux d'accidents par véhicule-km et une probabilité d'accident.

## Arborescence du projet

- `Clustering/Partitionnement/` : `Clustering.Rmd` – recodage des variables, k-means et choix du nombre de clusters (coude, silhouette), figures (profils, carte) et export `clusters_k10.csv`
- `frequence/` : `frequence.Rmd` – fréquence des accidents rapportée au trafic et `data/tmja2018.csv` (trafic moyen journalier annuel 2018)
- `modeleLatex/` : sources LaTeX et BibTeX du rapport (`rapport.tex`, `Ref.bib`, parties individuelles) et de la présentation beamer (`modele-beamer.tex`)
- `modellineaire/` :
  - `donnesmanquantes.Rmd` : exploration, imputation et validation des données manquantes
  - `modellineaire.Rmd` : modèles linéaires sur les scores de sévérité
  - `data/` : base nettoyée `ONISR-2018_clean.csv` et clusters `clusters_k10.csv`
- `Régression de Poisson/` : `Régression_de_poisson.rmd` et données par département (population, réseau routier, pistes cyclables, parts modales de transport, âge)
- `.gitignore` : liste des fichiers et dossiers ignorés par Git
- `Fiche_contribution.md` : fiche de suivi des contributions du groupe
- `README.md` : ce fichier
- `S18.md` : sujet du projet
- `ONISR-2018.csv` : base ONISR des accidents corporels 2018
- `description-des-bases-de-donnees-annuelles.pdf` : description des bases de données annuelles de l'ONISR
- `Scores de sévérité.Rmd` : code R Markdown pour le calcul des scores de sévérité
- `Scores-de-sévérité.pdf` : export PDF des résultats sur les scores de sévérité

## 1. Scores de sévérité

À partir de `ONISR-2018.csv`, quatre scores sont construits dans `Scores de sévérité.Rmd` :

- le score absolu : nombre de blessés + nombre de tués + nombre d'hospitalisés ;
- le score normalisé : le score absolu centré-réduit ;
- le score « focus morts » : blessés × 1 + tués × 3 + hospitalisés × 2 ;
- le score de coût sociétal normalisé : coût des victimes (blessés, hospitalisés, tués) centré-réduit.

## 2. Données manquantes et imputation

`modellineaire/donnesmanquantes.Rmd` :

- conversion des faux manquants (`-1`, chaînes vides) en vrais `NA` ;
- visualisation des taux et des profils de valeurs manquantes (`naniar`) ;
- imputation par règles métier puis par le mode (variables qualitatives) ou la médiane (variables numériques) ;
- validation de l'imputation (test de variance, indice de Gini, comparaison des R² et des coefficients avant/après) ;
- export de la base nettoyée `data/ONISR-2018_clean.csv`.

## 3. Modèle linéaire

`modellineaire/modellineaire.Rmd` : pour chacun des quatre scores de sévérité, un modèle linéaire est estimé (`lm`) avec les variables explicatives de l'ONISR (agg, lum, atm, col, plan, surf, prof, hrmn, nb_moto, nb_velo, nb_voiture, nb_camion, catr, int, circ, nbv…). Les modalités sont ensuite affinées : fusion des doublons, remise à niveau des références (`relevel`) et regroupement des modalités non significatives (p > 0,05) dans une modalité « autre », jusqu'à un modèle final pour chaque score (dont le coût sociétal). La multicolinéarité est contrôlée (`vif`) et les hypothèses sur les résidus (normalité, homoscédasticité) sont vérifiées avant l'interprétation. Les 10 clusters issus du partitionnement (`data/clusters_k10.csv`) sont également ajoutés comme variable explicative (`cluster`) dans les modèles du score de sévérité et du coût sociétal.

## 4. Partitionnement (clustering)

`Clustering/Partitionnement/Clustering.Rmd` : recodage des variables qualitatives en groupes cohérents, puis encodage one-hot. Le nombre de clusters est choisi par la méthode du coude puis par la méthode de la silhouette : 10 clusters sont exportés (`clusters_k10.csv`) pour servir de variable explicative dans la régression linéaire, et 5 clusters sont retenus pour l'interprétation. Les clusters sont analysés par leurs effectifs et leurs profils (heatmap), puis cartographiés : répartition géographique des accidents, cluster dominant par département (`departements.geojson`) avec un encart sur l'Île-de-France.

## 5. Régression de Poisson

`Régression de Poisson/Régression_de_poisson.rmd` : les accidents sont agrégés par département puis fusionnés avec les données d'exposition (population), de réseau routier, de transport et de structure par âge. On ajuste un modèle linéaire généralisé poissonnien

$$
\log(\mathbb{E}(N)) = \log(e) + X\beta,
$$

où $N$ est le nombre d'accidents, $e$ la population départementale (utilisée en `offset(log(population_totale))`) et $X$ les variables explicatives. Quatre modèles sont étudiés :

1. réseau routier : autoroutes, routes nationales, routes départementales/communales, pistes cyclables et voies vertes ;
2. le même modèle sans Paris (département 75), pour vérifier la robustesse des résultats ;
3. parts modales de transport des actifs (deux-roues motorisé, vélo, transports en commun, voiture, marche à pied) ;
4. structure par tranche d'âge de la population départementale (`departement_age_2023.csv`).

Des modèles complémentaires testent une transformation logarithmique des variables de trafic (pistes cyclables, autoroutes, routes départementales/communales, nationales, voies vertes) et des parts modales, avec et sans Paris, accompagnés de graphiques de la fréquence en fonction des pistes cyclables.

## 6. Fréquence rapportée au trafic

`frequence/frequence.Rmd` : estimation de la fréquence des accidents corporels sur les autoroutes et routes nationales à partir du trafic moyen journalier annuel (`data/tmja2018.csv`).

- construction de l'exposition en véhicules-km parcourus (TMJA × longueur × 365), par département et par type de route ;
- taux d'accidents pour 100 millions de véhicules-km et modèles de Poisson (trafic en `offset`), puis quasi-Poisson pour tenir compte de la surdispersion ;
- comparaison des autoroutes concédées, des autoroutes non concédées et des routes nationales, avec intervalles de confiance sur les taux ;
- placement de chaque accident sur le tronçon correspondant (PR et mètres après le PR) pour aligner accidents et trafic sur les mêmes portions, puis comparaison des modèles avant et après ce placement ;
- estimation de la probabilité d'être impliqué dans au moins un accident selon les kilomètres parcourus, et comparaison des modèles de Poisson et de binomiale négative ;
- comparaison des accidents observés et prédits par département, regroupés en profils urbain, intermédiaire et rural.

## Données

- `ONISR-2018.csv` : accidents corporels 2018 de l'[ONISR](https://www.onisr.securite-routiere.gouv.fr/) (voir aussi `description-des-bases-de-donnees-annuelles.pdf`)
- `Régression de Poisson/` : population départementale, longueurs de réseau routier, pistes cyclables et voies vertes par département
- Données annexes du sujet : trafic moyen journalier annuel, population par âge, parc automobile
