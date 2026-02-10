# Impact du diplôme sur le revenu par sexe et province (Canada, 2021)

## 📌 Description du projet
Ce projet d’analyse de données vise à étudier la relation entre le **niveau de diplôme** et le **revenu d’emploi** au Canada en 2021, en tenant compte de facteurs sociodémographiques clés tels que le **sexe**, la **province de résidence** et le **type d’emploi** (permanent ou temporaire).

L’objectif principal est de comprendre dans quelle mesure le diplôme influence le revenu et comment cette relation varie selon les caractéristiques individuelles et géographiques.

---

## ❓ Question de recherche
> *Comment le revenu des populations ayant un emploi a-t-il varié en fonction du diplôme obtenu, et dans quelle mesure ce lien est-il influencé par le sexe, la province et le parcours professionnel des individus au Canada en 2021 ?*

---

## 👥 Population étudiée
- Individus **ayant un emploi** (revenu d’emploi strictement positif)
- Personnes âgées de **15 ans et plus**
- Données issues du **Canada (année 2021)**

---

## 📊 Données et variables
Les analyses portent notamment sur les variables suivantes :

### Démographie
- `AGEGRP` : Groupe d’âge  
- `Gender` : Sexe  
- `MarStH` : État matrimonial  

### Identité et diversité
- `BFNMEMB` : Appartenance à une minorité visible  
- `DPGRSUM` : Statut d’incapacité  
- `Citizen` : Citoyenneté  
- `IMMSTAT` : Statut d’immigration  

### Éducation et emploi
- `HDGREE` : Plus haut diplôme obtenu  
- `JOBPERM` : Type d’emploi (permanent / temporaire)  

### Géographie
- `PR` : Province de résidence  

### Variable cible
- `EmpIn` : Revenu d’emploi  

> ⚠️ Le fichier de données original n’est pas inclus dans le dépôt en raison de sa taille.  
> Les étapes de préparation et de nettoyage sont entièrement documentées dans le notebook.

---

## 🧠 Hypothèses analysées
- **H1** : Le revenu moyen d’emploi augmente avec le niveau de diplôme obtenu.  
- **H2** : À diplôme égal, le revenu moyen des hommes est supérieur à celui des femmes.  
- **H3** : Les emplois permanents génèrent des revenus plus élevés que les emplois temporaires.

---

## 🛠️ Méthodologie
1. Chargement et exploration des données  
2. Sélection et nettoyage des variables pertinentes  
3. Analyse statistique descriptive  
4. Comparaisons par diplôme, sexe et province  
5. Visualisation des résultats  
6. Interprétation et discussion des résultats  

---

## 📈 Outils et technologies
- **Python**
- **Jupyter Notebook**
- Librairies principales : `pandas`, `numpy`, `matplotlib`, `seaborn`

---

## 📂 Contenu du dépôt
- `Impact du diplôme sur le revenu par sexe et province.ipynb`  
  → Notebook contenant l’ensemble des analyses et visualisations  
- `Rapport_Final_projet_analyse.pdf`  
  → Rapport final détaillant la méthodologie, les résultats et les conclusions  
- `.gitignore`  
  → Exclusion des fichiers volumineux (datasets)

---

## 📄 Résultats
Les résultats mettent en évidence :
- une relation positive entre le **niveau de diplôme** et le **revenu d’emploi** ;
- des **écarts de revenu selon le sexe**, même à diplôme équivalent ;
- un avantage salarial notable associé aux **emplois permanents** ;
- des **variations provinciales** dans les niveaux de revenu.

Les analyses détaillées et les graphiques sont présentés dans le notebook et synthétisés dans le rapport final.

---

## 👤 Auteur
Projet réalisé dans le cadre d’un cours d’analyse de données.  
**Auteur :** François Xavier  

---

## 📜 Licence
Projet académique – usage éducatif.
