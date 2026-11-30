# PassportQuest — Guide utilisateur

[Accueil de la documentation](accueil.md) · [Technique](technique.md) · [Installation](installation.md) · [Jouer à la V14](https://emmaisk.github.io/Passport-Quest/index.14.html)

## 1. Prendre en main le site

Ouvrir la version V14 dans un navigateur récent. Aucun compte n'est nécessaire. La navigation comporte quatre entrées : **Accueil**, **Les modes**, **Explorer** et **Mon passeport**.

Depuis l'accueil, le bouton « Commencer à jouer » mène aux trois quiz classiques. Le bouton « Explorer le monde » donne accès au globe. Les cartes situées sous les quiz permettent également d'ouvrir Explorer et le passeport.

## 2. Jouer aux quiz

### Quiz du monde

1. Sélectionner « Quiz du monde ».
2. Choisir le monde entier ou l'une des six destinations : Europe, Asie, Afrique, Amérique du Nord, Amérique du Sud, Océanie. L'Amérique du Nord inclut ici l'Amérique centrale et les Caraïbes.
3. Choisir un niveau : Facile, Intermédiaire ou Expert.
4. Sélectionner une réponse à chaque question, lire la correction, puis passer à la suivante.
5. Consulter le résultat final. Un score d'au moins 4/5 dans un quiz régional permet d'obtenir son tampon continental.

Les quiz régionaux comprennent cinq questions par niveau. Le quiz mondial utilise ses propres banques de questions. Une bonne réponse rapporte un point.

### Images mystères

Choisir l'univers « Lieux du monde » ou « Histoire & géopolitique », puis un niveau. Une image authentique est présentée avec une question et plusieurs réponses. Les crédits photographiques et la source sont affichés. En cas d'image indisponible, il est possible de passer à la question suivante.

### Pays mystère

Le joueur doit deviner un pays à partir d'indices. Un seul indice apparaît au départ. Le bouton de révélation permet d'en afficher un deuxième, puis un troisième.

| Nombre d'indices utilisés | Points si la réponse est correcte |
| --- | ---: |
| 1 | 3 |
| 2 | 2 |
| 3 | 1 |

Une mauvaise réponse rapporte zéro point. Le score maximal dépend du nombre de questions.

```mermaid
flowchart TD
    A["Choisir un mode"] --> B{"Quiz du monde ou Images mystères ?"}
    B -->|"Quiz du monde"| C["Choisir une destination"]
    B -->|"Images mystères"| D["Choisir un univers"]
    B -->|"Pays mystère"| E["Choisir un niveau"]
    C --> E
    D --> E
    E --> F["Lire la question ou observer les indices"]
    F --> G["Sélectionner une réponse"]
    G --> H["Lire la correction"]
    H --> I{"Dernière question ?"}
    I -->|"Non"| F
    I -->|"Oui"| J["Résultat et récompense éventuelle"]
    J --> K["Rejouer ou réviser ses erreurs"]
```

## 3. Explorer le globe

Le globe se manipule en faisant glisser la souris (ou le doigt sur un écran tactile) et en zoomant. « Recentrer » rétablit la vue initiale. Le chargement peut prendre quelques instants.

| Mode | Fonctionnement |
| --- | --- |
| Exploration libre | Cliquer sur un territoire ou le choisir dans la liste pour consulter sa fiche : capitale, population estimée, superficie, monnaie, langues et continent, selon les données disponibles. |
| Défi du globe | Cliquer sur le territoire demandé. Les noms sont masqués au survol. Chaque territoire correctement retrouvé devient doré et rejoint la collection permanente. |
| Défi chrono | Retrouver le plus de pays possible en deux minutes. Chaque bonne réponse rapporte un point et déclenche le pays suivant. Le record des parties terminées est sauvegardé. |

Dans le défi du globe, un territoire peut être passé pour y revenir plus tard. Les territoires déjà validés ne sont plus proposés. Les compteurs indiquent le nombre de territoires trouvés, le pourcentage du globe complété, le taux de réussite des clics et la série de bonnes réponses.

Le chrono est indépendant de la conquête permanente. Les pays trouvés pendant cette épreuve sont dorés uniquement pour la partie ; ils n'augmentent pas la collection du défi classique. Une partie abandonnée n'enregistre pas de record.

```mermaid
flowchart TD
    A["Explorer"] --> B["Exploration libre"]
    A --> C["Défi du globe"]
    A --> D["Défi chrono"]
    B --> E["Sélectionner un pays"]
    E --> F["Consulter la fiche"]
    F --> G["Mini-quiz"]
    C --> H["Localiser le territoire demandé"]
    H --> I{"Réponse correcte ?"}
    I -->|"Oui"| J["Coloration dorée et progression"]
    I -->|"Non"| K["Réessayer ou passer"]
    K --> H
    D --> L["Démarrer les 120 secondes"]
    L --> M["Trouver un maximum de pays"]
    M --> N["Résultat et record éventuel"]
```

## 4. Obtenir un visa national

Dans l'exploration libre, sélectionner un pays et cliquer sur « Tester mes connaissances ». Le mini-quiz comporte entre trois et cinq questions, lorsque la base fournit suffisamment de données. Les questions portent notamment sur les capitales, monnaies, langues, superficies, régions et frontières.

Un résultat d'au moins 80 % débloque le visa national : par exemple, 4/5 ou 3/3. Les visas sont visibles dans le passeport. Il est possible de rejouer pour améliorer son résultat.

## 5. Utiliser le passeport

Cliquer sur « Mon passeport », puis sur sa couverture ou sur le bouton d'ouverture. Les flèches permettent de parcourir les quatre doubles pages.

| Double page | Contenu |
| --- | --- |
| 1 | Tampons de quiz et tampons du globe |
| 2 | Visas nationaux (pagination si nécessaire) |
| 3 | Distinctions et objectifs |
| 4 | Statistiques et accès au carnet de révision |

Les quinze tampons principaux sont répartis en six tampons de quiz régionaux (80 % de réussite), six tampons de localisation (tous les territoires proposés d'une région), et trois distinctions (10 territoires, 50 territoires, globe complété). Un tampon de quiz peut être amélioré en réussissant une difficulté supérieure. Les visas nationaux constituent une collection supplémentaire.

## 6. Consulter les statistiques et réviser ses erreurs

Dans la dernière double page, le carnet de bord affiche les parties de quiz terminées, le taux de bonnes réponses, le nombre de territoires localisés, le record du chrono, les tampons, les visas et les performances par continent. Les statistiques de réponses sont collectées à partir de la V14.

Le bouton « Réviser mes erreurs » est accessible depuis ce carnet et les résultats des quiz. Il ouvre deux activités :

- Réviser les questions : relire une question manquée, retrouver sa réponse précédente et choisir à nouveau une proposition.
- Réviser les pays : localiser sur le globe les territoires mal identifiés ou passés lors des défis.

Une réponse correcte retire l'erreur du carnet. Une erreur non corrigée reste disponible. Les révisions ne modifient pas les scores ou les tampons déjà obtenus.

```mermaid
flowchart LR
    A["Réponse incorrecte"] --> B["Enregistrement dans le carnet"]
    B --> C["Session de révision"]
    C --> D{"Bonne réponse ?"}
    D -->|"Oui"| E["Retirer l'erreur"]
    D -->|"Non"| B
```

## 7. Sauvegarde et difficultés éventuelles

La collection est sauvegardée localement, sur le navigateur utilisé. Les anciens tampons, visas et progrès du globe compatibles sont récupérés depuis les versions précédentes sur la même origine web. L'ouverture de l'atlas permet de synchroniser la progression cartographique. Les statistiques de quiz ne sont pas reconstituées rétroactivement.

Une actualisation peut restaurer une partie de quiz classique dans le même onglet. Les parties chrono et mini-quiz en cours ne sont pas restaurées de cette façon. Effacer les données du site ou changer de navigateur peut faire perdre la progression.

Si le globe ne se charge pas, vérifier la connexion Internet et la compatibilité WebGL du navigateur, puis réessayer. Les quiz textuels restent indépendants du chargement du globe. Les données manquantes dans une fiche pays sont signalées et peuvent empêcher la génération d'un mini-quiz.
