# PassportQuest — Documentation technique

[Accueil](accueil.md) · [Utilisateur](utilisateur.md) · [Installation](installation.md) · [Code source V14](index.14.html)

## 1. Architecture générale

PassportQuest V14 est une application web monopage statique. Le fichier `index.14.html` rassemble les trois couches : structure HTML, styles CSS et logique JavaScript. Il n'y a pas de framework applicatif, de serveur métier, de base de données distante pour les joueurs ni de compilation préalable.

La navigation ne recharge pas une nouvelle page HTML : la fonction `showScreen(name)` masque et affiche les sections du document en modifiant leur attribut `hidden`. Le code s'appuie sur le DOM et les événements du navigateur.

```mermaid
flowchart TD
    U["Utilisateur"] --> UI["Interface HTML et CSS"]
    UI --> JS["JavaScript — contrôleurs et événements"]
    JS --> Q["Moteur de quiz"]
    JS --> A["Atlas Globe.gl"]
    JS --> P["Passeport et carnet de bord"]
    Q --> B["Banques de questions intégrées"]
    Q --> W["API MediaWiki / Wikimedia Commons"]
    A --> N["Frontières GeoJSON — Natural Earth"]
    A --> C["Catalogue Countries — JSON"]
    A --> G["Globe.gl / WebGL"]
    Q --> S["sessionStorage — partie classique"]
    Q --> L["localStorage — apprentissage"]
    A --> L
    P <--> L
    H["GitHub Pages — hébergement statique"] --> UI
```

## 2. Technologies et ressources externes

| Technologie / ressource | Rôle |
| --- | --- |
| HTML5 | Structure des écrans, formulaires de sélection, boutons |
| CSS3 | Grilles, responsive design, transitions et animations du passeport |
| JavaScript natif | Événements, scores, navigation, manipulation du DOM, requêtes asynchrones |
| [Globe.gl](https://github.com/vasturiano/globe.gl) | Rendu 3D interactif ; version 2.46.2 chargée par CDN jsDelivr à l'ouverture de l'atlas |
| [Natural Earth](https://www.naturalearthdata.com/) | Géométries des territoires, données cartographiques et estimations démographiques selon le fichier chargé |
| [Countries – mledoze](https://github.com/mledoze/countries) | Catalogue JSON : capitales, monnaies, langues, superficies, noms, frontières |
| [API Wikimedia Commons](https://commons.wikimedia.org/w/api.php) | Récupération d'images, miniatures et métadonnées d'attribution |
| [Google Fonts](https://fonts.google.com/) | DM Sans et Playfair Display |
| Web Storage | Conservation locale des parties et de la progression |
| GitHub Pages | Publication du site statique |

Les visuels de l'interface utilisent aussi des ressources photographiques Unsplash, Wikimedia Commons et des images de la Terre. Les crédits du site sont indiqués dans le pied de page. Les images des quiz sont accompagnées des métadonnées disponibles (auteur, licence et source).

## 3. Organisation du code

| Élément | Responsabilité |
| --- | --- |
| `screens`, `showScreen()` | Navigation entre accueil, sélection régionale, difficulté, quiz, résultat, atlas, passeport et révision |
| `REGION_DATA`, `regionalBank()`, `questionBank()` | Banques de questions et sélection selon le mode et le niveau |
| `startQuiz()`, `showQuestion()`, `showAnswer()`, `nextQuestion()`, `showResults()` | Cycle d'une partie de quiz classique |
| `loadPhotos()` | Requête MediaWiki et association des images aux questions |
| `saveGame()`, `restoreGame()` | Persistance et restauration d'une partie classique |
| Bloc atlas (fonction auto-exécutée) | Chargement différé du globe, interaction, fiches, défis et mini-quiz |
| `miniQuestions()`, `renderMini()`, `nextMini()` | Génération et déroulement d'un quiz national |
| `awardPassportQuiz()`, `recordCountryVisa()`, `recordAtlasSnapshot()` | Récompenses et synchronisation du passeport |
| `renderPassport()`, `showBookPage()`, `renderVisaPages()` | Affichage et navigation du carnet |
| `logQuizAnswer()`, `renderPassportStats()`, `renderReviewQuestion()` | Statistiques, mémorisation et révision des erreurs |

### Moteur de quiz

Les questions textuelles sont des objets JavaScript comprenant généralement une catégorie, un énoncé, un tableau de réponses, l'index de la réponse correcte et une explication. Pays mystère contient également un tableau d'indices. Les questions photographiques sont enrichies des URL et métadonnées obtenues via l'API.

La banque régionale contient 90 questions : six régions, trois difficultés, cinq questions par combinaison. Le moteur mélange l'ordre des questions ; les propositions des questions régionales sont également mélangées en recalculant l'index correct.

```mermaid
sequenceDiagram
    actor J as Joueur
    participant UI as Interface
    participant Q as Moteur de quiz
    participant S as Web Storage
    J->>UI: Choisit le mode et la difficulté
    UI->>Q: startQuiz()
    Q->>Q: Sélection et mélange des questions
    Q-->>UI: showQuestion()
    J->>UI: Sélectionne une réponse
    UI->>Q: showAnswer(index)
    Q->>Q: Vérifie la réponse et actualise le score
    Q->>S: Enregistre la réponse et la partie
    Q-->>UI: Affiche la correction
    J->>UI: Question suivante
    alt Fin du quiz
        Q->>Q: showResults()
        Q->>S: Statistiques et tampon éventuel
        Q-->>UI: Résultat final
    else Partie en cours
        Q-->>UI: Question suivante
    end
```

## 4. Atlas et échanges de données

Le globe n'est chargé que lorsque l'utilisateur ouvre Explorer. `loadScript()` charge Globe.gl, `getData()` récupère les géométries via plusieurs URL de secours, et `loadCatalog()` récupère le catalogue Countries en parallèle. Les données géographiques sont associées au catalogue par codes ISO à deux ou trois lettres, puis par nom normalisé si nécessaire.

Chaque territoire dispose d'une clé utilisée pour le suivi des validations. Les polygones sont recolorés selon le mode et la progression. Le nombre de territoires du défi est calculé à partir des géométries disponibles et filtrées, et non fixé à 195 pays. L'Antarctique et certaines terres sont écartés de la collection. Les frontières sont simplifiées.

Les mini-quiz sont générés en sélectionnant des propriétés renseignées du catalogue, en construisant trois distracteurs distincts et en mélangeant les réponses. Ils comportent trois à cinq questions lorsque les données le permettent.

```mermaid
sequenceDiagram
    actor J as Joueur
    participant A as Atlas
    participant CDN as CDN Globe.gl
    participant N as Source GeoJSON
    participant C as Catalogue Countries
    J->>A: Ouvre Explorer
    par Chargement du moteur 3D
        A->>CDN: Charger Globe.gl
        CDN-->>A: Bibliothèque JavaScript
    and Chargement géographique
        A->>N: Récupérer les frontières
        N-->>A: FeatureCollection GeoJSON
    and Informations pays
        A->>C: Récupérer countries.json
        C-->>A: Catalogue JSON
    end
    A-->>J: Globe interactif
    J->>A: Sélectionne un territoire
    A->>A: Recherche par code ISO ou nom
    A-->>J: Fiche pays ou données indisponibles
```

Le chrono utilise une échéance absolue calculée par `Date.now() + DURATION * 1000` avec `DURATION = 120`. Une minuterie actualise l'affichage. Les bonnes réponses ajoutent un territoire à un ensemble de réussites propre à la partie. Le score correspond à la taille de cet ensemble. Les résultats du chrono ne sont pas ajoutés à la conquête permanente.

## 5. Modèle de données et sauvegarde

Les données personnelles de progression ne sont pas envoyées à un serveur applicatif. Elles sont stockées dans le navigateur sous forme de JSON.

| Stockage | Clé V14 | Contenu |
| --- | --- | --- |
| sessionStorage | `passportquest_v14_active_game` | Mode, niveau, région, questions, index, score, réponse et état de fin |
| localStorage | `passportquest_atlas_v14` | Territoires validés, tentatives, réussites, série et cible en cours |
| localStorage | `passportquest_v14_atlas_snapshot` | Totaux de progression et répartition régionale |
| localStorage | `passportquest_v14_quiz_stamps` | Tampons régionaux, meilleure difficulté obtenue et date |
| localStorage | `passportquest_v14_country_visas` | Nom du territoire, meilleur résultat enregistré et date |
| localStorage | `passportquest_v14_chrono_best` | Meilleur score du chrono |
| localStorage | `passportquest_v14_learning` | Compteurs, résultats régionaux, questions manquées et territoires à revoir |

```mermaid
flowchart TD
    A["Réponse à un quiz"] --> B["logQuizAnswer"]
    B --> C["Compteurs de réponses et réussites"]
    B --> D{"Réponse correcte ?"}
    D -->|"Non"| E["Ajouter ou actualiser une erreur"]
    D -->|"Oui"| F["Retirer l'erreur correspondante"]
    G["Fin de quiz"] --> H["Compteur des parties terminées"]
    G --> I["Tampon ou visa éventuel"]
    C --> L["localStorage"]
    E --> L
    F --> L
    H --> L
    I --> L
    L --> P["Passeport et carnet de révision"]
```

Les statistiques du carnet sont calculées à partir des réponses enregistrées depuis la V14. Le taux de réussite est le rapport entre réponses correctes et réponses enregistrées, indépendamment des points supplémentaires de Pays mystère. Les révisions ne sont pas comptabilisées comme de nouvelles parties de quiz. Les anciennes collections compatibles sont lues via des clés de versions précédentes puis sauvegardées dans les clés V14. Les statistiques historiques de quiz ne peuvent pas être reconstituées.

## 6. Fiabilité, limites et tests

Le chargement différé de Globe.gl limite l'impact d'une indisponibilité de l'atlas sur les quiz. Les requêtes cartographiques utilisent plusieurs sources de secours et des délais d'attente. Le code prévoit des messages en cas de données ou d'images manquantes. Les écritures Web Storage sont entourées de traitements d'erreurs.

Les limites actuelles sont l'absence de synchronisation entre appareils, la dépendance aux ressources externes et la résolution cartographique. Les données et scores locaux ne sont pas conçus pour un classement compétitif sécurisé. Les populations sont des estimations, non des mesures en direct. Les requêtes aux fournisseurs externes sont inhérentes au chargement des ressources.

Lors de la création de la V14, la syntaxe JavaScript, les références aux éléments HTML, la conservation des banques de questions et la durée du chrono ont été vérifiées. La navigation du passeport, les compteurs et le traitement des erreurs ont aussi été testés avec un DOM et des données simulés. Ces contrôles ne remplacent pas une recette complète dans un navigateur réel avec WebGL et les API en ligne.

Voir le [guide d'installation](installation.md) pour le scénario de vérification manuelle.
