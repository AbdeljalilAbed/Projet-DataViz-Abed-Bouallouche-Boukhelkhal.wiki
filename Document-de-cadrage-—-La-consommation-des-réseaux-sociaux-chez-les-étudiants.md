Projet de data visualisation — Groupe : 07 — Membres : Abed Abdeljalil wassim - Bouallouche Lina - Aissam Eddine Boukhelkhal 
 
## 1. Quel est le problème abordé / à quel besoin répondez-vous ?
 
Les réseaux sociaux occupent une place importante dans le quotidien des étudiants. Ils sont utilisés pour communiquer, se divertir, s'informer ou encore apprendre. Cependant, les habitudes de consommation peuvent varier selon les profils, les plateformes utilisées et les périodes de l'année.
Il est également intéressant de comprendre les liens entre cette consommation et différents aspects de la vie étudiante, notamment le sommeil, le bien-être, la concentration et les études.

Notre projet vise à proposer une visualisation interactive permettant d'explorer les habitudes de consommation des réseaux sociaux chez les étudiants, de comparer différents profils et d'observer les liens entre cette consommation et leur vie quotidienne.
 
Notre projet répond au besoin de **rendre lisible et interactif le lien entre intensité d'usage des réseaux sociaux et bien-être déclaré des étudiants**, afin de permettre à un public non expert de se faire une idée précise, nuancée et appuyée sur les données, plutôt que sur des idées reçues.
 
Question directrice : **« Comment l'usage quotidien des réseaux sociaux se relie-t-il au sommeil, à la santé mentale, aux conflits et à la réussite académique déclarés par les étudiants, et cela varie-t-il selon la plateforme et le profil ? »**
 
---
 
## 2. À qui s'adresse la visualisation, quelles tâches seront effectuées ?
 
### Public cible principal
Notre visualisation s'adresse principalement aux étudiants souhaitant mieux comprendre leurs habitudes de consommation des réseaux sociaux et les comparer à celles d'autres étudiants.

Elle peut également intéresser les enseignants, les associations étudiantes et les services universitaires de prévention et de santé, qui souhaitent mieux comprendre les usages numériques des étudiants.

Le public visé n'étant pas nécessairement expert en informatique ou en statistiques, nous souhaitons proposer des visualisations simples à comprendre et à manipuler.
  
### Trois tâches précises

| **#** | **Tâche** | **Type de tâche (taxonomie dataviz)** | **Question à laquelle on répond** |
|-------|-----------|--------------------------------------|-----------------------------------|
| **T1** | **Explorer et comparer les habitudes de consommation des réseaux sociaux** selon les plateformes et les profils des étudiants | Comparer / classer / explorer | Quels réseaux sociaux les étudiants utilisent-ils le plus et comment leur consommation varie-t-elle selon leur profil ? |
| **T2** | **Analyser la place des réseaux sociaux dans les usages numériques globaux des étudiants** | Comparer / caractériser une distribution | Quelle place occupent les réseaux sociaux dans le temps d'écran global des étudiants ? |
| **T3** | **Explorer les relations entre les usages numériques et la vie quotidienne des étudiants**, notamment le sommeil, le bien-être et la productivité | Corréler / identifier des tendances | Quels liens peut-on observer entre les habitudes numériques des étudiants, leur sommeil, leur bien-être et leurs études ? |

 
### Pourquoi ces tâches ?
 
- Elles correspondent aux **trois questions que se posent naturellement** un étudiant ou un acteur de prévention : *quoi* (quelle plateforme), *combien* (quel volume), *qui* (quel profil).
- Elles sont **réalisables avec les données disponibles** : chaque tâche s'appuie sur des variables présentes (`Most_Used_Platform`, `Avg_Daily_Usage_Hours`, `Sleep_Hours_Per_Night`, `Mental_Health_Score`, `Affects_Academic_Performance`, `Academic_Level`, `Country`…).
- Elles couvrent des tâches **complémentaires** (comparer, détecter une tendance, filtrer/explorer), ce qui justifie des vues et des interactions distinctes.
- Un premier tour d'exploration du jeu de données montre qu'elles ont un **contenu informatif réel** : par exemple, la part d'étudiants déclarant un impact académique passe d'environ 0 % (≤ 3 h/jour) à ~57 % (4–5 h) puis ~97–100 % (> 5 h), et le sommeil moyen passe d'environ 8,2 h à environ 5 h selon les tranches d'usage.
 
---
 
## 3. Sources de données choisies
 
### 3.1 Source principale : `SSMAddiction.csv`
 
| Élément | Détail |
|---------|--------|
| **Contenu** | 705 étudiants, 13 variables, aucune valeur manquante ni doublon détecté |
| **Variables numériques** | `Age` (18–24), `Avg_Daily_Usage_Hours` (1,5–8,5), `Sleep_Hours_Per_Night` (3,8–9,6), `Mental_Health_Score` (4–9), `Conflicts_Over_Social_Media` (0–5), `Addicted_Score` (2–9) |
| **Variables catégorielles** | `Gender` (2), `Academic_Level` (3), `Country` (110), `Most_Used_Platform` (12), `Affects_Academic_Performance` (Oui/Non), `Relationship_Status` (3) |
| **Intérêt principal** | Jeu propre, directement exploitable, combinant usage, bien-être, vie sociale et études ; permet les trois tâches sans fusion obligatoire |
| **Limites identifiées** | voir ci-dessous |
 
**Limites dans le projet :**
 
1. **Données auto-déclarées** : sommeil, usage, santé mentale et « addiction » sont déclarés, donc sujets aux biais de mémoire et de désirabilité sociale.
2. **Pas de dimension temporelle** : photographie à un instant donné, aucune évolution possible.
3. **Pas d'information sur les effectifs de départ** (représentativité, mode de recrutement) : on ne peut pas généraliser à « tous les étudiants ».
 
### 3.2 Source complémentaire : Student Productivity and Digital Distraction Dataset

[Accéder au dataset sur Kaggle](https://www.kaggle.com/datasets/sehaj1104/student-productivity-and-digital-distraction-dataset)

| Élément | Détail |
|---------|--------|
| **Contenu** | 20 000 observations sur les habitudes numériques des étudiants, leur mode de vie et leur productivité |
| **Variables principales** | Temps d'écran, habitudes numériques, mode de vie et productivité |
| **Intérêt principal** | Étudier la présence numérique globale des étudiants afin de mieux comprendre la place qu'occupent les réseaux sociaux dans l'ensemble de leurs usages numériques |
| **Complémentarité avec le jeu principal** | Comparer la consommation des réseaux sociaux aux usages numériques globaux des étudiants et explorer les liens entre le temps d'écran, les distractions numériques et la productivité |
| **Limites identifiées** | Voir ci-dessous |

**Limites dans le projet :**

1. **Différences entre les échantillons** : les deux jeux de données ne concernent pas nécessairement les mêmes profils d'étudiants.
2. **Différences dans les méthodes de collecte** : les indicateurs, les définitions et les unités de mesure peuvent varier entre les sources.
3. **Représentativité** : les observations ne sont pas nécessairement représentatives de l'ensemble de la population étudiante.

**Comparaison avec le jeu principal :**

- Harmonisation des variables communes et des unités de mesure.
- Comparaison du temps consacré aux réseaux sociaux avec le temps consacré à l'ensemble des usages numériques.
- Exploitation séparée des variables spécifiques à chaque jeu de données à travers des visualisations complémentaires.
- Distinction systématique des sources dans les visualisations.

## 3.3 Sources complémentaires : 
 
Nous souhaitons **collecter nos propres données personnelles ainsi que celles de nos amis**, en reprenant la structure du jeu principal (mêmes variables, mêmes échelles) afin de pouvoir les **comparer et les fusionner** avec `SSMAddiction.csv`.
 
| Élément | Détail |
|---------|--------|
| **Intérêt principal** | Ajouter des données **que nous maîtrisons** (protocole, définitions, collecte) et issues de notre entourage ; comparer notre situation à celle de l'échantillon ; donner au projet une dimension concrète et personnelle ; inclure des profils (âge, pays de résidence) que le jeu principal couvre mal |
| **Mode de collecte** | Questionnaire en ligne court (formulaire type Google Forms / Framaforms), reprenant les 12 variables utiles du CSV (âge, genre, niveau d'études, pays, usage quotidien, plateforme principale, sommeil, santé mentale, conflits, score d'addiction, statut relationnel, impact académique) |
| **Limites** | **Échantillon de convenance** (réseau personnel, donc non représentatif et probablement de petite taille) ; **biais de désirabilité** et de proximité (on répond à des proches) ; **hétérogénéité** possible des profils (amis et familles ne sont pas tous étudiants) ; **auto-déclaration** comme pour le jeu principal ; échelles à harmoniser (score d'addiction, santé mentale) |
| **Questions éthiques et RGPD** | Données sensibles (santé mentale, vie personnelle) : **consentement explicite**, participation **volontaire**, collecte **anonyme** (pas de nom, pas d'adresse e-mail, pas de date de naissance exacte), regroupement des pays rares, possibilité de retrait, aucune donnée nominative publiée dans le dépôt public |
 
**Fusion avec le jeu principal :**
- Harmonisation des noms de colonnes et des modalités (mêmes libellés de plateformes, de pays et de niveaux d'études).
- Ajout d'une colonne `Source` (`Kaggle` / `Collecte_perso`) pour **toujours distinguer visuellement** les deux populations dans les graphiques, et ne jamais les mélanger silencieusement.
- Les données collectées servent à **compléter et mettre en perspective**, pas à remplacer le jeu principal.
 
**Autres sources de contexte (optionnelles) :** contours géographiques des pays (GeoJSON / TopoJSON, ex. Natural Earth) pour la carte D3, avec jointure sur le code ISO ; harmonisation des noms de pays (« USA », « UK »…).
 
### 3.4 Fusion et plan de secours
 
- **Fusion** : avec nos données collectées (colonne `Source` pour les distinguer) et avec les contours géographiques (jointure sur le code ISO du pays).
- **Si la collecte auprès de nos proches est insuffisante** (trop peu de réponses) ou jugée inexploitable : on la présente comme une **comparaison qualitative limitée** (ou on l'écarte) et le projet repose sur le jeu principal seul.
- **Données manquantes / inexploitables** : le jeu principal ne contient pas de valeurs manquantes. En cas de problème sur une source complémentaire, **on se limite au jeu principal**, qui suffit à lui seul pour T1, T2 et T3.
- **Pays à faible effectif** : regroupement par **grande région** (Europe, Amérique du Nord, Asie, etc.) ou catégorie « Autres », avec affichage systématique de l'effectif (*n*) et mise en garde visuelle quand *n* est trop faible.
- **Plateformes à faible effectif** : regroupement en « Autres » ou affichage grisé avec avertissement.
- **Si le jeu s'avérait finalement inexploitable** (problème de fiabilité ou de licence) : bascule vers un jeu d'enquête similaire sur Kaggle ou data.gouv.fr sur l'usage des écrans/réseaux chez les jeunes, en conservant les mêmes tâches.
 
---
 
## 4. Travaux connexes et inspirations
 
| # | Travail | Points forts | Ce qui peut être amélioré |
|---|---------|--------------|----------------------------|
| 1 | **Students Social Media Usage Dashboard** (Tableau Public, Snehitha Mekhala) — [lien](https://public.tableau.com/app/profile/snehitha.mekhala/viz/StudentsSocialMediaUsageDashboard/SOCIALMEDIAUSAGE) | Tableau de bord centré sur l'usage des réseaux sociaux chez les étudiants, sur un sujet identique au nôtre ; format dashboard familier pour le public visé ; filtres interactifs propres à Tableau | Le nombre total d'étudiants n'est pas précisé, il serait utile de l'afficher.<br><br>Sur la carte, la signification du Student ID affiché n'est pas claire. Il serait plus pertinent d'afficher le nombre d'étudiants par pays pour mieux interpréter les moyennes.<br><br>Dans le nuage de points, plusieurs points se chevauchent. Ajouter de la transparence permettrait de mieux distinguer les zones de concentration.<br><br>Le score de santé mentale n'est pas expliqué, il faudrait préciser son échelle et son mode de calcul.<br><br>Dans le diagramme circulaire, les valeurs de l'âge et du score d'addiction sont difficiles à interpréter. Il faudrait préciser ce qu'elles représentent. |
| 2 | **Student Social Media Usage, Academic Performance, Sleep and Stress Analysis** (Tableau Public, Karthick V. J.) — [lien](https://public.tableau.com/app/profile/karthick.v.j/viz/StudentSocialMediaUsageAcademicPerformanceSleepandStressAnalysis/Dashboard1) | Met en relation l'usage avec les résultats académiques, le sommeil et le stress, c'est-à-dire des dimensions proches de notre tâche T2 ; approche « analyse » avec plusieurs indicateurs sur un seul tableau de bord | |
| 3 | **Social Media Addiction Dashboard** (application web hébergée sur Posit Connect Cloud) — [lien](https://019ca108-2c5a-f4a9-1093-cdd4a540d77d.share.connect.posit.cloud/) | Reprend explicitement le même jeu de données ; propose des **indicateurs clés** en tête (nombre d'étudiants, usage quotidien moyen, sommeil moyen, score d'addiction moyen), des graphiques sur la plateforme, le niveau d'études par genre, l'addiction face à la santé mentale et au sommeil, le **score moyen par pays**, avec filtres et table des données filtrées ; **avertit** que le jeu est petit et non représentatif et que les effectifs par pays sont minimes | Se limite surtout à des **moyennes** (le score par pays masque les effectifs très faibles malgré l'avertissement) ; pas de **seuil d'usage** mis en évidence ; peu de narration pour guider un public non expert ; peu de liaison visuelle entre les vues (brushing) |
 
## 5. Organisation du groupe
  
### 5.1 Moyens de communication
 
- **Messagerie instantanée** : Discord
- **Issue tracker du dépôt GitHub** : une *issue* par tâche, avec étiquettes (`design`, `D3`, `data`, `doc`), assignation et jalons.
- **Wiki du dépôt** : documentation, décisions de conception, compte rendu de réunions.
- **Pull requests** avec relecture par au moins un autre membre avant fusion dans `main`.
 
### 5.2 Sessions de travail hors séances (jusqu'à la soutenance)
 
| Période | Objectif |
|---------|----------|
| Semaine 1 | Nettoyage et préparation des données (types, regroupements, dictionnaire de données) ; maquettes détaillées |
| Semaine 2 | Premières vues D3 (barres/classement des plateformes, nuage de points usage–sommeil) |
| Semaine 3 | Interactions (filtres liés, infobulles, brushing), vue par profil |
| Semaine 4 | Récit guidé, accessibilité, tests utilisateurs informels, corrections après le *peer-review* |
| Dernière semaine | Finalisation, documentation, répétition de la soutenance |
 
 
### 5.3 Répartition des rôles
 
Les rôles ne sont pas exclusifs : **chaque membre contribue au code et à la conception**.
 
| Rôle (référent) | Responsabilités principales | Membre |
|-----------------|----------------------------|--------|
| **Design / UX** | Maquettes, palette, hiérarchie visuelle, accessibilité | DJALIL |
| **Développement D3** | Architecture du code, composants de graphiques, interactions | LINA |
| **Nettoyage et préparation des données** | Contrôle qualité, regroupements, dictionnaire de données, jointure GeoJSON | AISSAM |
| **Documentation et coordination** | Wiki, suivi des issues, comptes rendus, préparation du peer-review et de la soutenance | ALL |
 
---
 
## 6. Esquisses initiales
L'idée est de construire un tableau de bord composé de trois vues principales.

<img width="1800" height="500" alt="Equisse" src="https://github.com/user-attachments/assets/c7905a9a-3705-4149-ad60-6e6c84c67128" />
<p align="center">
  <img width="45%" alt="Maquette 1" src="https://github.com/user-attachments/assets/45ed3373-7fb5-4c81-832b-df2f3c9b7360" />
  <img width="45%" alt="Maquette 2" src="https://github.com/user-attachments/assets/db12fc0a-715a-4757-b756-f4f45febdf90" />
</p>


## Description des différentes parties

Le dashboard est organisé en **quatre grandes parties complémentaires**, chacune répondant à un objectif précis d'exploration des données. Cette organisation permet de guider progressivement l'utilisateur : comprendre les données, comparer les habitudes d'utilisation, explorer les associations avec le bien-être et identifier les différences entre les profils étudiants.

### Partie 1 — Vue générale : comprendre les données

**Objectif :** offrir une première vision globale de l'échantillon et présenter les principales caractéristiques des étudiants interrogés.

Cette partie constitue le point d'entrée du dashboard. Elle permet de découvrir rapidement les indicateurs essentiels et de comprendre la composition du jeu de données avant de passer aux analyses détaillées.

**Interactions :**

- Survol des indicateurs pour afficher des informations complémentaires.
- Affichage des valeurs exactes et des effectifs.
- Possibilité de sélectionner une catégorie pour accéder à son exploration détaillée.

### Partie 2 — Usage des réseaux sociaux : comparer les habitudes

**Objectif :** comparer les comportements d'utilisation et identifier les différences entre les plateformes sociales.

Cette partie cherche à comprendre quelles plateformes sont les plus utilisées, comment les habitudes varient selon les étudiants et quelles différences existent en matière d'intensité d'utilisation.

**Interactions :**

- Sélection d'une plateforme pour filtrer les données.
- Affichage des valeurs exactes et des effectifs au survol.
- Possibilité de comparer plusieurs plateformes.
- Mise à jour des résultats selon les sélections effectuées.

### Partie 3 — Bien-être étudiant : explorer les associations

**Objectif :** étudier les associations observées entre le temps passé sur les réseaux sociaux, le sommeil, la santé mentale et les performances académiques déclarées.

Cette partie permet d'explorer les tendances présentes dans les données et de mieux comprendre comment les différents indicateurs évoluent ensemble.

**Interactions :**

- Sélection d'une catégorie ou d'une tranche d'utilisation pour explorer les observations correspondantes.
- Filtres par plateforme et profil étudiant.
- Affichage des informations détaillées au survol.
- Actualisation des résultats en fonction des sélections.

### Partie 4 — Profils étudiants : identifier les différences

**Objectif :** explorer les différences entre les groupes d'étudiants selon leurs caractéristiques démographiques et sociales.

Cette partie permet de comparer les habitudes et les indicateurs de bien-être en fonction du genre, du niveau d'études, du pays ou de la région et du statut relationnel.

**Interactions :**

- Filtres par pays ou région, niveau d'études, genre et statut relationnel.
- Sélection d'un groupe pour comparer les différents profils.
- Affichage des effectifs et des indicateurs associés.
- Actualisation des résultats selon les critères sélectionnés.

---

### Organisation générale et interactions du dashboard

Les quatre parties sont accessibles depuis une navigation principale permettant de passer facilement d'une section à l'autre.

Les interactions sont conçues pour relier les différentes parties entre elles : une sélection dans une section peut actualiser les informations affichées dans les autres sections concernées, afin de permettre une exploration progressive et cohérente des données.

| Partie | Objectif principal |
|---|---|
| Vue générale | Comprendre les données |
| Usage des réseaux | Comparer les habitudes |
| Bien-être étudiant | Explorer les associations |
| Profils étudiants | Identifier les différences |


 
### Choix technique provisoire 
 
- **D3.js** (v7) pour les graphiques et interactions ; **HTML/CSS/JavaScript** simple, sans framework lourd.
- Données chargées via `d3.csv` après un script de préparation (regroupements, dictionnaire de données).
- Carte : **TopoJSON** (Natural Earth) avec projection D3.
- Déploiement : **GitHub Pages** depuis le dépôt public.
- Palette accessible (daltonisme) et infobulles clavier-compatibles.
 

 