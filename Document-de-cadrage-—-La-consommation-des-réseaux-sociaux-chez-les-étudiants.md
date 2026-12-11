Projet de data visualisation — Groupe : 07 — Membres : Abed Abdeljalil wassim - Bouallouche Lina - Aissam Eddine Boukhelkhal 
 
## 1. Quel est le problème abordé / à quel besoin répondez-vous ?
 
Les réseaux sociaux occupent une part importante du quotidien des étudiants : dans notre jeu de données, la moyenne est d'environ **4,9 h par jour**, avec des valeurs allant de 1,5 h à 8,5 h. Les enquêtes et les médias évoquent souvent un lien entre cet usage et le sommeil, la santé mentale, les relations ou les résultats académiques, mais ces liens sont rarement présentés de façon **explorable** : on lit des moyennes ou des corrélations globales, sans pouvoir voir *à partir de quel niveau d'usage* les effets déclarés apparaissent, ni *pour quels profils* (plateforme, niveau d'études, pays) ils sont les plus marqués.
 
Notre projet répond au besoin de **rendre lisible et interactif le lien entre intensité d'usage des réseaux sociaux et bien-être déclaré des étudiants**, afin de permettre à un public non expert de se faire une idée précise, nuancée et appuyée sur les données, plutôt que sur des idées reçues.
 
Question directrice : **« Comment l'usage quotidien des réseaux sociaux se relie-t-il au sommeil, à la santé mentale, aux conflits et à la réussite académique déclarés par les étudiants, et cela varie-t-il selon la plateforme et le profil ? »**
 
---
 
## 2. À qui s'adresse la visualisation, quelles tâches seront effectuées ?
 
### Public cible principal
 
Les **étudiants et les acteurs de la vie étudiante** (services de santé universitaire, associations étudiantes, enseignants, équipes de prévention) : des personnes **non expertes en statistiques**, qui veulent comprendre et comparer, pas exécuter des modèles. Public secondaire : le grand public et les journalistes.
 
### Trois tâches précises
 
| # | Tâche | Type de tâche (taxonomie dataviz) | Question à laquelle on répond |
|---|-------|-----------------------------------|-------------------------------|
| **T1** | **Comparer les plateformes** et identifier celles associées au score d'addiction et au temps d'usage les plus élevés | Comparer / classer | « Quelle plateforme principale est associée aux scores d'addiction les plus forts ? » |
| **T2** | **Repérer à partir de quel volume d'usage quotidien** le sommeil, la santé mentale et l'impact académique déclaré se dégradent | Identifier une tendance / un seuil, corréler | « Au-delà de combien d'heures par jour observe-t-on une chute du sommeil ou une hausse de l'impact académique ? » |
| **T3** | **Identifier les profils les plus touchés** (niveau d'études, genre, statut relationnel, pays/région) en filtrant et en croisant les variables | Filtrer / segmenter / explorer | « Quels profils déclarent le plus d'impact sur leurs études, ou le plus de conflits liés aux réseaux ? » |
 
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
 
**Limites à documenter honnêtement dans le projet :**
 
1. **Données auto-déclarées** : sommeil, usage, santé mentale et « addiction » sont déclarés, donc sujets aux biais de mémoire et de désirabilité sociale.
2. **Corrélation ≠ causalité** : les corrélations sont très fortes (ex. ≈ −0,95 entre `Mental_Health_Score` et `Addicted_Score`, ≈ +0,83 entre usage et `Addicted_Score`). Ces valeurs sont inhabituellement élevées pour des données d'enquête : nous devons présenter ces résultats comme des **associations observées dans cet échantillon**, sans affirmer d'effet causal, et nous interroger sur la méthode de collecte (échantillon possiblement construit ou lissé).
3. **Échantillon déséquilibré** :
   - `Academic_Level` : 27 lycéens seulement (contre 353 en licence et 325 en master) ;
   - `Country` : 110 pays mais **79 pays avec moins de 5 étudiants** ; seuls l'Inde (53), les États-Unis (40) et le Canada (34) dépassent 30 ;
   - `Most_Used_Platform` : YouTube (10), VKontakte, LINE, KakaoTalk (12 chacune) ont de très petits effectifs, face à Instagram (249) et TikTok (154).
4. **Variables à faible granularité** : `Mental_Health_Score` et `Addicted_Score` sont des entiers sur des échelles courtes (dont la définition exacte, sens et échelle, est à confirmer auprès de la source) ; `Affects_Academic_Performance` est binaire.
5. **Pas de dimension temporelle** : photographie à un instant donné, aucune évolution possible.
6. **Pas d'information sur les effectifs de départ** (représentativité, mode de recrutement) : on ne peut pas généraliser à « tous les étudiants ».
 
### 3.2 Sources complémentaires envisagées (optionnelles)
 
| Source | Intérêt | Limites |
|--------|---------|---------|
| **Our World in Data — temps passé sur les réseaux sociaux par pays** (à vérifier lors de la phase de collecte) | Donne un contexte national pour situer l'échantillon (ex. comparer l'usage moyen des étudiants du jeu à la moyenne nationale) | Population générale, pas étudiante ; définitions et années variables selon les pays |
| **GeoJSON / TopoJSON des pays** (ex. Natural Earth) | Nécessaire pour une carte du monde dans D3 | Harmonisation des noms de pays (« USA », « UK »…) avec les codes ISO à faire à la main |
 
### 3.3 Fusion et plan de secours
 
- **Fusion** : uniquement avec les contours géographiques (jointure sur le code ISO du pays) et, si le temps le permet, avec la source de contexte national.
- **Données manquantes / inexploitables** : le jeu principal ne contient pas de valeurs manquantes. En cas de problème sur une source complémentaire, **on se limite au jeu principal**, qui suffit à lui seul pour T1, T2 et T3.
- **Pays à faible effectif** : regroupement par **grande région** (Europe, Amérique du Nord, Asie, etc.) ou catégorie « Autres », avec affichage systématique de l'effectif (*n*) et mise en garde visuelle quand *n* est trop faible.
- **Plateformes à faible effectif** : regroupement en « Autres » ou affichage grisé avec avertissement.
- **Si le jeu s'avérait finalement inexploitable** (problème de fiabilité ou de licence) : bascule vers un jeu d'enquête similaire sur Kaggle ou data.gouv.fr sur l'usage des écrans/réseaux chez les jeunes, en conservant les mêmes tâches.
 
---
 
## 4. Travaux connexes et inspirations
 
> ⚠️ *À compléter / vérifier par le groupe : liens, dates et captures d'écran au moment de la rédaction finale du Wiki.*
 
| # | Travail | Points forts | Ce qui peut être amélioré |
|---|---------|--------------|----------------------------|
| 1 | **Jeu de données Kaggle « Students' Social Media Addiction »** (la source de notre CSV) et ses notebooks associés | Jeu propre, nombreuses analyses exploratoires déjà publiées (histogrammes, matrices de corrélation, boîtes à moustaches) | Visualisations **statiques**, peu de narration, rarement de mise en garde sur l'échantillon et la causalité ; pas d'interaction pour explorer les profils |
| 2 | **Our World in Data — pages sur l'usage des réseaux sociaux** | Graphiques interactifs très lisibles, sources et méthodologie explicites, sélection de pays, bonne accessibilité | Population générale et non étudiante ; peu d'indicateurs de bien-être croisés avec l'usage |
| 3 | **Pew Research Center — « Teens, Social Media and Technology »** | Enquête de référence sur un grand échantillon, résultats présentés avec marges d'erreur et comparaisons par groupe démographique | Visualisations surtout en barres statiques ; peu d'exploration libre ; centré sur les adolescents américains |
| 4 | **Andreassen et al. (2012), échelle de Bergen d'addiction aux réseaux sociaux (BSMAS)** — article scientifique | Référence pour mesurer l'« addiction » de façon standardisée, ce qui aide à interpréter correctement notre `Addicted_Score` | Article textuel, sans visualisation ; mesure via questionnaire, ce qui renforce la nécessité de rester prudent sur la notion d'addiction |
| 5 | **Galerie D3 / Observable — coordonnées parallèles, *beeswarm*, *small multiples*** (inspiration technique) | Montrent comment comparer plusieurs variables et plusieurs groupes sur un même écran, avec brushing et liaison entre vues | Souvent des démonstrations techniques sans contexte ni message ; accessibilité (daltonisme, clavier) rarement traitée |
 
**Ce que nous en retenons :** des vues **coordonnées** (brushing/filtrage lié) plutôt que des graphiques isolés, un **affichage systématique des effectifs et des limites**, et un **récit guidé** en plus de l'exploration libre.
 
---
 
## 5. Organisation du groupe
 
> *À adapter avec les noms et les choix réels du groupe.*
 
### 5.1 Moyens de communication
 
- **Messagerie instantanée** : *[Discord / WhatsApp / Teams]* pour les échanges quotidiens.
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
 
*Rythme proposé : 1 session de groupe de 2 h par semaine + points de synchronisation courts en ligne.*
 
### 5.3 Répartition des rôles
 
Les rôles ne sont pas exclusifs : **chaque membre contribue au code et à la conception**.
 
| Rôle (référent) | Responsabilités principales | Membre |
|-----------------|----------------------------|--------|
| **Design / UX** | Maquettes, palette, hiérarchie visuelle, accessibilité | *[nom]* |
| **Développement D3** | Architecture du code, composants de graphiques, interactions | *[nom]* |
| **Nettoyage et préparation des données** | Contrôle qualité, regroupements, dictionnaire de données, jointure GeoJSON | *[nom]* |
| **Documentation et coordination** | Wiki, suivi des issues, comptes rendus, préparation du peer-review et de la soutenance | *[nom]* |
 
---
 
## 6. Esquisses initiales
 
> 📎 *Insérer ici vos esquisses papier (photo) ou maquettes numériques (Figma, etc.) : `![Esquisse 1](images/esquisse-1.jpg)`.*
> Voici des **pistes de conception** (schémas ci-dessous) à traduire en esquisses.
 
### Piste A — Tableau de bord à vues coordonnées (exploration libre)
 
```
┌──────────────────────────────────────────────────────────────────────┐
│  Réseaux sociaux & étudiants          [Niveau ▾] [Genre ▾] [Région ▾]│
├───────────────────────────┬──────────────────────────────────────────┤
│ (T1) Classement           │ (T2) Nuage de points                     │
│ des plateformes           │ Usage (h/jour) × Sommeil (h)             │
│ ▇▇▇▇▇▇▇▇ WhatsApp         │   couleur = impact académique (oui/non)  │
│ ▇▇▇▇▇▇▇  Snapchat         │   ·· ·:·:. . .  ← sélection par brushing │
│ ▇▇▇▇▇▇   TikTok           │                                          │
│ ▇▇▇▇▇    Instagram        │  + courbe : % d'impact académique        │
│ (barre = score d'addiction│    par tranche d'usage                   │
│  moyen ; n affiché)       │                                          │
├───────────────────────────┴──────────────────────────────────────────┤
│ (T3) Profils : carte du monde (ou barres par région) + comparaison   │
│ par niveau d'études / statut relationnel                             │
└──────────────────────────────────────────────────────────────────────┘
```
*Interaction : le choix d'une plateforme, d'un filtre ou d'une zone sélectionnée met à jour toutes les vues (brushing & linking).*
 
### Piste B — Récit guidé (*scrollytelling*)
 
```
 Étape 1  « Combien de temps ? »      → distribution de l'usage quotidien
 Étape 2  « Sur quelles plateformes ? » → classement des plateformes
 Étape 3  « Qu'est-ce que ça change ? » → usage × sommeil / santé mentale
 Étape 4  « Où est le seuil ? »         → % d'impact académique par tranche
 Étape 5  « À vous d'explorer »         → bascule vers le tableau de bord (piste A)
```
 
### Piste C — Coordonnées parallèles
 
Un axe par variable (usage, sommeil, santé mentale, conflits, score d'addiction), une ligne par étudiant, coloriée selon la plateforme ou l'impact académique ; sélection d'une plage sur un axe pour isoler un profil. *Avantage : vue d'ensemble des relations entre variables ; risque : lisibilité avec 705 lignes (à tester avec transparence, agrégation ou échantillonnage).*
 
### Choix technique provisoire (à valider)
 
- **D3.js** (v7) pour les graphiques et interactions ; **HTML/CSS/JavaScript** simple, sans framework lourd.
- Données chargées via `d3.csv` après un script de préparation (regroupements, dictionnaire de données).
- Carte : **TopoJSON** (Natural Earth) avec projection D3.
- Déploiement : **GitHub Pages** depuis le dépôt public.
- Palette accessible (daltonisme) et infobulles clavier-compatibles.
 
### Principes de conception retenus
 
1. **Toujours afficher l'effectif (*n*)** et signaler les groupes trop petits.
2. **Ne pas suggérer de causalité** : formulations du type « associé à », « déclarent ».
3. **Priorité à la lisibilité** pour un public non expert (légendes explicites, aide à la lecture).
4. **Cohérence des couleurs** entre vues (une couleur = un sens, notamment pour « impact académique oui/non »).
 
---
 
*Points soumis à la relecture critique du groupe évaluateur (peer-review) :* la pertinence des trois tâches, le traitement des limites du jeu de données (échantillon déséquilibré, corrélations très fortes), et le choix entre vues coordonnées (piste A) et récit guidé (piste B).
 