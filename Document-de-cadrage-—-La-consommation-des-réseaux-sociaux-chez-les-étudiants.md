Projet de data visualisation — Groupe : 07 — Membres : Abed Abdeljalil wassim - Bouallouche Lina - Aissam Eddine Boukhelkhal 
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Document de cadrage — La consommation des réseaux sociaux chez les étudiants</h1>
<blockquote>
<p>Projet de data visualisation (D3.js) — Groupe : <em>[nom du groupe]</em> — Membres : <em>[noms]</em> — Version du <em>[date]</em></p>
</blockquote>
<hr>
<h2>1. Quel est le problème abordé / à quel besoin répondez-vous ?</h2>
<p>Les réseaux sociaux occupent une part importante du quotidien des étudiants : dans notre jeu de données, la moyenne est d'environ <strong>4,9 h par jour</strong>, avec des valeurs allant de 1,5 h à 8,5 h. Les enquêtes et les médias évoquent souvent un lien entre cet usage et le sommeil, la santé mentale, les relations ou les résultats académiques, mais ces liens sont rarement présentés de façon <strong>explorable</strong> : on lit des moyennes ou des corrélations globales, sans pouvoir voir <em>à partir de quel niveau d'usage</em> les effets déclarés apparaissent, ni <em>pour quels profils</em> (plateforme, niveau d'études, pays) ils sont les plus marqués.</p>
<p>Notre projet répond au besoin de <strong>rendre lisible et interactif le lien entre intensité d'usage des réseaux sociaux et bien-être déclaré des étudiants</strong>, afin de permettre à un public non expert de se faire une idée précise, nuancée et appuyée sur les données, plutôt que sur des idées reçues.</p>
<p>Question directrice : <strong>« Comment l'usage quotidien des réseaux sociaux se relie-t-il au sommeil, à la santé mentale, aux conflits et à la réussite académique déclarés par les étudiants, et cela varie-t-il selon la plateforme et le profil ? »</strong></p>
<hr>
<h2>2. À qui s'adresse la visualisation, quelles tâches seront effectuées ?</h2>
<h3>Public cible principal</h3>
<p>Les <strong>étudiants et les acteurs de la vie étudiante</strong> (services de santé universitaire, associations étudiantes, enseignants, équipes de prévention) : des personnes <strong>non expertes en statistiques</strong>, qui veulent comprendre et comparer, pas exécuter des modèles. Public secondaire : le grand public et les journalistes.</p>
<h3>Trois tâches précises</h3>

# | Tâche | Type de tâche (taxonomie dataviz) | Question à laquelle on répond
-- | -- | -- | --
T1 | Comparer les plateformes et identifier celles associées au score d'addiction et au temps d'usage les plus élevés | Comparer / classer | « Quelle plateforme principale est associée aux scores d'addiction les plus forts ? »
T2 | Repérer à partir de quel volume d'usage quotidien le sommeil, la santé mentale et l'impact académique déclaré se dégradent | Identifier une tendance / un seuil, corréler | « Au-delà de combien d'heures par jour observe-t-on une chute du sommeil ou une hausse de l'impact académique ? »
T3 | Identifier les profils les plus touchés (niveau d'études, genre, statut relationnel, pays/région) en filtrant et en croisant les variables | Filtrer / segmenter / explorer | « Quels profils déclarent le plus d'impact sur leurs études, ou le plus de conflits liés aux réseaux ? »


<hr>
<h2>6. Esquisses initiales</h2>
<blockquote>
<p>📎 <em>Insérer ici vos esquisses papier (photo) ou maquettes numériques (Figma, etc.) : <code>![Esquisse 1](images/esquisse-1.jpg)</code>.</em>
Voici des <strong>pistes de conception</strong> (schémas ci-dessous) à traduire en esquisses.</p>
</blockquote>
<h3>Piste A — Tableau de bord à vues coordonnées (exploration libre)</h3>
<pre><code>┌──────────────────────────────────────────────────────────────────────┐
│  Réseaux sociaux &amp; étudiants          [Niveau ▾] [Genre ▾] [Région ▾]│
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
</code></pre>
<p><em>Interaction : le choix d'une plateforme, d'un filtre ou d'une zone sélectionnée met à jour toutes les vues (brushing &amp; linking).</em></p>
<h3>Piste B — Récit guidé (<em>scrollytelling</em>)</h3>
<pre><code> Étape 1  « Combien de temps ? »      → distribution de l'usage quotidien
 Étape 2  « Sur quelles plateformes ? » → classement des plateformes
 Étape 3  « Qu'est-ce que ça change ? » → usage × sommeil / santé mentale
 Étape 4  « Où est le seuil ? »         → % d'impact académique par tranche
 Étape 5  « À vous d'explorer »         → bascule vers le tableau de bord (piste A)
</code></pre>
<h3>Piste C — Coordonnées parallèles</h3>
<p>Un axe par variable (usage, sommeil, santé mentale, conflits, score d'addiction), une ligne par étudiant, coloriée selon la plateforme ou l'impact académique ; sélection d'une plage sur un axe pour isoler un profil. <em>Avantage : vue d'ensemble des relations entre variables ; risque : lisibilité avec 705 lignes (à tester avec transparence, agrégation ou échantillonnage).</em></p>
<h3>Choix technique provisoire (à valider)</h3>
<ul>
<li><strong>D3.js</strong> (v7) pour les graphiques et interactions ; <strong>HTML/CSS/JavaScript</strong> simple, sans framework lourd.</li>
<li>Données chargées via <code>d3.csv</code> après un script de préparation (regroupements, dictionnaire de données).</li>
<li>Carte : <strong>TopoJSON</strong> (Natural Earth) avec projection D3.</li>
<li>Déploiement : <strong>GitHub Pages</strong> depuis le dépôt public.</li>
<li>Palette accessible (daltonisme) et infobulles clavier-compatibles.</li>
</ul>
<h3>Principes de conception retenus</h3>
<ol>
<li><strong>Toujours afficher l'effectif (<em>n</em>)</strong> et signaler les groupes trop petits.</li>
<li><strong>Ne pas suggérer de causalité</strong> : formulations du type « associé à », « déclarent ».</li>
<li><strong>Priorité à la lisibilité</strong> pour un public non expert (légendes explicites, aide à la lecture).</li>
<li><strong>Cohérence des couleurs</strong> entre vues (une couleur = un sens, notamment pour « impact académique oui/non »).</li>
</ol>
<hr>
<p><em>Points soumis à la relecture critique du groupe évaluateur (peer-review) :</em> la pertinence des trois tâches, le traitement des limites du jeu de données (échantillon déséquilibré, corrélations très fortes), et le choix entre vues coordonnées (piste A) et récit guidé (piste B).</p></body></html><!--EndFragment-->
</body>
</html>