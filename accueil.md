# PassportQuest — Présentation du projet

[README](README.md) · [Guide utilisateur](utilisateur.md) · [Documentation technique](technique.md) · [Installation](installation.md)

**Version finale : V14 — [Accéder à PassportQuest](https://emmaisk.github.io/Passport-Quest/index.14.html)**

## 1. Contexte et objectifs

PassportQuest est une application web éducative consacrée à la découverte du monde. Le projet s'inscrit dans le cadre d'un travail universitaire de programmation en master Humanités numériques. Il propose d'apprendre et de tester ses connaissances en géographie, en histoire et en géopolitique grâce à des activités interactives.

Le besoin identifié est de rendre l'apprentissage de ces sujets plus accessible et engageant qu'une simple succession de questions. L'application associe donc des quiz, une exploration cartographique et un système de progression personnelle.

Le public visé est constitué des personnes curieuses de découvrir le monde, notamment les étudiants et les amateurs de culture générale. Les différents niveaux permettent de proposer des activités adaptées à plusieurs degrés de connaissance.

## 2. Les fonctionnalités

| Espace | Fonctionnalité | Objectif pédagogique |
| --- | --- | --- |
| Quiz du monde | Questions générales ou par continent | Mobiliser ses connaissances |
| Images mystères | Lieux du monde, monuments et archives historiques | Observer et interpréter des images |
| Pays mystère | Identification d'un pays à partir de trois indices progressifs | Développer le raisonnement par déduction |
| Explorer | Globe 3D, fiches pays, défi de localisation et défi chronométré | Comprendre la répartition géographique des territoires |
| Mini-quiz nationaux | Questions générées à partir de données pays | Approfondir ses connaissances sur une destination |
| Mon passeport | Tampons, visas, distinctions et statistiques | Visualiser sa progression et encourager la régularité |
| Carnet de révision | Questions manquées et territoires à revoir | Apprendre à partir de ses erreurs |

Le site est organisé autour de trois grandes entrées : les modes de quiz, l'exploration du globe et le passeport personnel.

```mermaid
flowchart TD
    A["PassportQuest — Accueil"] --> B["Les modes de quiz"]
    A --> C["Explorer"]
    A --> D["Mon passeport"]
    B --> E["Quiz du monde"]
    B --> F["Images mystères"]
    B --> G["Pays mystère"]
    C --> H["Exploration libre et fiches pays"]
    C --> I["Défi du globe"]
    C --> J["Défi chrono — 2 minutes"]
    H --> K["Mini-quiz nationaux"]
    E --> D
    I --> D
    K --> D
    D --> L["Statistiques"]
    D --> M["Révisions personnalisées"]
```

## 3. Démarche de conception

Le projet a été développé de manière itérative. Les premières versions ont permis de construire un quiz fonctionnel, puis les fonctionnalités et l'interface ont été progressivement enrichies. La conservation des fichiers HTML numérotés permet de comparer les étapes du développement et de revenir à une version antérieure.

| Versions | Évolution principale |
| --- | --- |
| V0 à V2 | Premières interfaces et mise en place du projet web |
| V3 à V5 | Enrichissement des images, des questions et des indices ; ajustements de l'interface |
| V6 | Trois modes de jeu et niveaux de difficulté |
| V7 | Deux univers dans Images mystères : lieux et histoire |
| V8 | Refonte graphique, identité bleu nuit et photographies |
| V9 | Ajout du globe terrestre interactif |
| V10 | Quiz par continent et masquage des noms lors des défis |
| V11 | Fiches pays, progression cartographique sauvegardée |
| V12 | Passeport virtuel et tampons |
| V13 | Mini-quiz nationaux, visas et défi chrono de deux minutes |
| V14 | Accueil final, passeport animé, statistiques et carnet de révision |

```mermaid
flowchart LR
    A["V0–V5 : prototype"] --> B["V6–V8 : quiz et identité visuelle"]
    B --> C["V9–V11 : atlas interactif"]
    C --> D["V12–V13 : collection et chrono"]
    D --> E["V14 : apprentissage personnalisé"]
```

## 4. Choix ergonomiques et pédagogiques

L'interface finale conserve une palette bleu nuit, des photographies de paysages et une typographie éditoriale. Les actions principales sont accessibles depuis la navigation et la page d'accueil. Le passeport adopte un format de carnet à feuilleter afin de répartir les informations sur plusieurs pages.

La progression repose sur des objectifs distincts : réussir un quiz, localiser un territoire ou obtenir un visa national. Les corrections immédiates donnent des explications, tandis que le carnet de révision permet de retravailler les erreurs.

## 5. Périmètre et limites

PassportQuest fonctionne sans compte utilisateur ni serveur applicatif dédié. Les résultats sont conservés dans le navigateur. Les fonctionnalités dépendant de sources externes nécessitent une connexion Internet, notamment les images et le globe.

Les frontières utilisées sont simplifiées : le nombre de territoires sélectionnables dépend de la base cartographique. Les populations sont des estimations issues des données disponibles et ne sont pas actualisées en temps réel. Le site ne prétend pas couvrir de manière exhaustive tous les États et territoires.

## 6. Pour aller plus loin

- [Guide utilisateur](utilisateur.md) : apprendre à utiliser l'application.
- [Documentation technique](technique.md) : comprendre l'architecture, les données et le code.
- [Installation](installation.md) : récupérer, lancer et publier le site.
