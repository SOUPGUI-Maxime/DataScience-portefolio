# Analyse Exploratoire des Données (EDA) — Airbnb New York

## À propos du projet
Ce projet consiste à nettoyer et analyser un fichier de **102 599 annonces Airbnb à New York** afin de comprendre comment le marché fonctionne (où se trouvent les logements, quels types sont proposés, comment les prix sont fixés, qui sont les hôtes) et de préparer un jeu de données fiable.

Tout le projet a été réalisé en Python avec trois bibliothèques : **Pandas**, **NumPy** et **Matplotlib**.

---

## Les étapes réalisées dans le notebook

### 1. Découverte et vérification des données
* Lecture du fichier brut `Airbnb_Open_Data.csv` (102 599 lignes et 26 colonnes).
* Vérification des types de données, des valeurs manquantes et des lignes en double.
* Repérage des premiers problèmes : prix enregistrés comme du texte avec le symbole `$`, fautes de frappe dans les noms de quartiers, et valeurs impossibles (comme des durées de séjour négatives).

### 2. Nettoyage des données
* **Suppression des doublons :** 541 lignes strictement identiques ont été supprimées.
* **Suppression des colonnes inutiles :** retrait de `license` (vide à 99,99 %), `country` et `country_code` (toutes les annonces sont aux États-Unis), ainsi que `house_rules` (texte libre rempli à moins de 50 %, après avoir gardé l'information utile dans une colonne oui/non).
* **Uniformisation des colonnes :** passage de tous les noms de colonnes en minuscules avec des tirets bas (`snake_case`).
* **Conversion des formats :** transformation de `price` et `service_fee` en nombres, et de `last_review` au format date.
* **Correction des erreurs :**
  * Correction des fautes de frappe dans les arrondissements (`brookln` → `Brooklyn`, `manhatan` → `Manhattan`).
  * Remplacement des nuits minimum négatives par la valeur médiane et limitation à 365 jours maximum.
  * Limitation de la disponibilité annuelle (`availability_365`) entre 0 et 365 jours.
* **Traitement des valeurs manquantes :** remplacement des frais de service manquants en utilisant la règle exacte du fichier (`service_fee` = 20 % de `price`), et remplissage des rares valeurs manquantes restantes par la médiane.

### 3. Création de nouvelles variables et sauvegarde
* Ajout de `total_price` (prix de la nuit + frais de service).
* Ajout de `host_type` pour distinguer les hôtes ayant une seule annonce (`Single listing`) de ceux qui en gèrent plusieurs (`Multi-listings`).
* Ajout de `has_reviews`, `has_house_rules` et `last_review_year`.
* Sauvegarde du fichier propre final (`airbnb_cleaned.csv`, **102 005 lignes**) dans le dossier `data/processed/`.

### 4. Analyse et graphiques
* **Étude variable par variable :** distribution des prix, des notes, de la disponibilité annuelle et répartition par quartier et type de logement.
* **Croisement des données :** comparaison des prix selon les quartiers et types de logements, matrice de corrélation, comparaison entre particuliers et multi-loueurs.
* **Cartes et évolution dans le temps :** carte des annonces à New York grâce aux coordonnées GPS (`lat`, `long`) et évolution du nombre d'avis par année.

---

## Ce que l'analyse a révélé

* **Concentration géographique :** Manhattan (42,7 %) et Brooklyn (40,8 %) regroupent plus de **83 %** des annonces de la ville.
* **Types de logements :** Les logements entiers (~52 %) et les chambres privées (~45 %) représentent la quasi-totalité du marché.
* **Règle des frais de service :** Les frais de service valent systématiquement **20 %** du prix de la nuit.
* **Comportement des hôtes :** Les hôtes qui possèdent plusieurs annonces gardent leurs logements disponibles beaucoup plus longtemps dans l'année que les particuliers.
* **Particularité importante du fichier :** Contrairement à la réalité du marché new-yorkais, les prix (médiane autour de 625 $) et les années de construction (2003–2022) sont répartis de façon presque identique dans tous les quartiers. Cela montre qu'une partie de ce dataset public a été générée artificiellement.

---

## Structure du dossier
```text
├── data/
│   ├── raw/
│   │   └── Airbnb_Open_Data.csv      # Données brutes d'origine
│   └── processed/
│       └── airbnb_cleaned.csv        # Données nettoyées prêtes à l'emploi
├── notebooks/
│   └── airbnb_open_data_eda.ipynb    # Notebook complet avec le code et les graphiques
└── README.md