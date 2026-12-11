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
 
**Limites dans le projet :**
 
1. **Données auto-déclarées** : sommeil, usage, santé mentale et « addiction » sont déclarés, donc sujets aux biais de mémoire et de désirabilité sociale.
2. **Corrélation ≠ causalité** : les corrélations sont très fortes (ex. ≈ −0,95 entre `Mental_Health_Score` et `Addicted_Score`, ≈ +0,83 entre usage et `Addicted_Score`). Ces valeurs sont inhabituellement élevées pour des données d'enquête : nous devons présenter ces résultats comme des **associations observées dans cet échantillon**, sans affirmer d'effet causal, et nous interroger sur la méthode de collecte (échantillon possiblement construit ou lissé).
3. **Échantillon déséquilibré** :
   - `Academic_Level` : 27 lycéens seulement (contre 353 en licence et 325 en master) ;
   - `Country` : 110 pays mais **79 pays avec moins de 5 étudiants** ; seuls l'Inde (53), les États-Unis (40) et le Canada (34) dépassent 30 ;
   - `Most_Used_Platform` : YouTube (10), VKontakte, LINE, KakaoTalk (12 chacune) ont de très petits effectifs, face à Instagram (249) et TikTok (154).
4. **Variables à faible granularité** : `Mental_Health_Score` et `Addicted_Score` sont des entiers sur des échelles courtes (dont la définition exacte, sens et échelle, est à confirmer auprès de la source) ; `Affects_Academic_Performance` est binaire.
5. **Pas de dimension temporelle** : photographie à un instant donné, aucune évolution possible.
6. **Pas d'information sur les effectifs de départ** (représentativité, mode de recrutement) : on ne peut pas généraliser à « tous les étudiants ».
 
## 3.2 Sources complémentaires : nos propres données et celles de nos proches
 
Nous souhaitons **collecter nos propres données personnelles ainsi que celles de nos amis et de nos familles**, en reprenant la structure du jeu principal (mêmes variables, mêmes échelles) afin de pouvoir les **comparer et les fusionner** avec `SSMAddiction.csv`.
 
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
 
### 3.3 Fusion et plan de secours
 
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
| 1 | **Students Social Media Usage Dashboard** (Tableau Public, Snehitha Mekhala) — [lien](https://public.tableau.com/app/profile/snehitha.mekhala/viz/StudentsSocialMediaUsageDashboard/SOCIALMEDIAUSAGE) | Tableau de bord centré sur l'usage des réseaux sociaux chez les étudiants, sur un sujet identique au nôtre ; format dashboard familier pour le public visé ; filtres interactifs propres à Tableau | *[À compléter après examen détaillé par le groupe]* Pistes à vérifier : explication des limites de l'échantillon, mise en avant d'un seuil d'usage, lecture guidée pour un public non expert, accessibilité des couleurs |
| 2 | **Student Social Media Usage, Academic Performance, Sleep and Stress Analysis** (Tableau Public, Karthick V. J.) — [lien](https://public.tableau.com/app/profile/karthick.v.j/viz/StudentSocialMediaUsageAcademicPerformanceSleepandStressAnalysis/Dashboard1) | Met en relation l'usage avec les résultats académiques, le sommeil et le stress, c'est-à-dire des dimensions proches de notre tâche T2 ; approche « analyse » avec plusieurs indicateurs sur un seul tableau de bord | *[À compléter après examen détaillé par le groupe]* Pistes à vérifier : prudence sur la causalité, affichage des effectifs, vues liées entre elles, récit guidé |
| 3 | **Social Media Addiction Dashboard** (application web hébergée sur Posit Connect Cloud) — [lien](https://019ca108-2c5a-f4a9-1093-cdd4a540d77d.share.connect.posit.cloud/) | Reprend explicitement le même jeu de données ; propose des **indicateurs clés** en tête (nombre d'étudiants, usage quotidien moyen, sommeil moyen, score d'addiction moyen), des graphiques sur la plateforme, le niveau d'études par genre, l'addiction face à la santé mentale et au sommeil, le **score moyen par pays**, avec filtres et table des données filtrées ; **avertit** que le jeu est petit et non représentatif et que les effectifs par pays sont minimes | Se limite surtout à des **moyennes** (le score par pays masque les effectifs très faibles malgré l'avertissement) ; pas de **seuil d'usage** mis en évidence ; peu de narration pour guider un public non expert ; peu de liaison visuelle entre les vues (brushing) |
 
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
 

 