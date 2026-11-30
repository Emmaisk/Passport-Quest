# PassportQuest — Installation et déploiement

[Accueil](accueil.md) · [Utilisateur](utilisateur.md) · [Technique](technique.md)

## 1. Prérequis

- Un navigateur web récent (Chrome, Firefox, Edge ou Safari).
- JavaScript activé et WebGL disponible pour le globe 3D.
- Une connexion Internet pour les images, les polices, les bibliothèques et les données géographiques.
- Pour un lancement local : Git ou le téléchargement ZIP du dépôt ; Python 3 est une option pour servir les fichiers en HTTP.

Aucune installation de dépendances npm, clé API, base de données, inscription ou compilation n'est nécessaire.

## 2. Accès direct à la version finale

Ouvrir [PassportQuest V14](https://emmaisk.github.io/Passport-Quest/index.14.html).

La version finale est enregistrée dans `index.14.html`. Le fichier `index.html` correspond encore à la V8 ; il faut donc utiliser l'adresse explicite de la V14 pour évaluer le projet. Les versions numérotées précédentes sont conservées pour retracer son évolution.

## 3. Récupérer le projet

### Avec Git

Dans un terminal :

```bash
git clone https://github.com/Emmaisk/Passport-Quest.git
cd Passport-Quest
```

### Sans Git

Sur le [dépôt GitHub](https://github.com/Emmaisk/Passport-Quest), choisir **Code → Download ZIP**, décompresser l'archive puis ouvrir le dossier obtenu.

## 4. Lancer le site localement

Il est possible d'ouvrir directement `index.14.html` dans le navigateur. Toutefois, un serveur HTTP local est recommandé pour un comportement plus proche de GitHub Pages, notamment pour le stockage et les requêtes vers des ressources externes.

Depuis la racine du dossier, avec Python 3 :

```bash
python -m http.server 8000
```

Selon l'installation, utiliser `python3` (macOS ou Linux) ou `py -m http.server 8000` (Windows).

Ouvrir ensuite :

`http://localhost:8000/index.14.html`

Pour arrêter le serveur, revenir au terminal et appuyer sur Ctrl+C.

```mermaid
flowchart TD
    A["Dépôt GitHub Passport-Quest"] --> B["Cloner ou télécharger le ZIP"]
    B --> C["Ouvrir le dossier du projet"]
    C --> D["Lancer un serveur HTTP local"]
    D --> E["Ouvrir localhost:8000/index.14.html"]
    E --> F{"Le site fonctionne ?"}
    F -->|"Oui"| G["Tester les quiz et les fonctionnalités"]
    F -->|"Non"| H["Vérifier le navigateur et la connexion"]
    H --> E
```

## 5. Publier sur GitHub Pages

Le projet est conçu pour un hébergement statique. Pour publier une copie du dépôt ou rétablir sa configuration Pages :

1. Déposer les fichiers à la racine du dépôt GitHub et effectuer un commit sur la branche principale.
2. Ouvrir **Settings → Pages** dans le dépôt.
3. Dans la rubrique Build and deployment, choisir **Deploy from a branch**, sélectionner la branche `main` et le dossier `/ (root)`, puis enregistrer.
4. Après le déploiement, utiliser l'adresse du site suivie de `/index.14.html`.
5. Si la version finale doit devenir la page d'entrée du site, remplacer volontairement le contenu de `index.html` par la V14 après avoir conservé l'ancienne version. Cette étape n'a pas été effectuée dans le cadre de la rédaction de cette documentation.

```mermaid
flowchart LR
    A["Fichiers HTML et Markdown"] --> B["Commit sur main"]
    B --> C["GitHub Pages — racine"]
    C --> D["Déploiement statique"]
    D --> E["URL publique index.14.html"]
    B --> F["Documentation Markdown sur GitHub"]
```

Les diagrammes Mermaid des fichiers Markdown sont destinés à être lus dans l'interface GitHub. Aucune bibliothèque Mermaid n'est nécessaire au fonctionnement du jeu.

## 6. Vérification après installation

Ce scénario de recette permet de vérifier les principales fonctions dans un navigateur réel.

| Test | Résultat attendu |
| --- | --- |
| Ouvrir la V14 | Accueil avec les trois modes de quiz et les accès Explorer / passeport |
| Quiz régional | Sélection du continent et du niveau ; cinq questions, score et correction |
| Images mystères | Image et crédits affichés si la ressource est disponible |
| Pays mystère | Indices progressifs et attribution de 3, 2 ou 1 point pour une bonne réponse |
| Actualiser un quiz classique | Reprise de la question et de l'état de la partie dans le même onglet |
| Globe | Rotation, zoom, sélection d'un territoire |
| Fiche pays | Données disponibles et bouton de mini-quiz si éligible |
| Défi du globe | Noms masqués ; territoire correctement trouvé coloré en doré |
| Chrono | Compte à rebours de deux minutes, score et record éventuel |
| Tampons et visas | Récompenses visibles après un score suffisant |
| Passeport | Ouverture animée et navigation entre quatre doubles pages |
| Statistiques et révision | Une erreur apparaît dans le carnet puis disparaît après correction |
| Fermer et rouvrir le site | Collection locale conservée sur la même origine, si le stockage est autorisé |

## 7. Dépannage

| Problème | Action |
| --- | --- |
| Ancienne version affichée | Vérifier que l'adresse se termine par `index.14.html` ; recharger avec Ctrl+F5 ou Cmd+Shift+R. |
| Globe indisponible | Vérifier Internet, WebGL et l'accès aux CDN ; utiliser le bouton de nouvelle tentative. |
| Images ou fiches incomplètes | Vérifier la connexion et réessayer ; certaines données dépendent de fournisseurs externes. |
| Progression absente | Vérifier que le navigateur et l'origine (domaine, protocole, port) sont identiques et que le stockage local est autorisé. |
| Serveur local inaccessible | Vérifier que le terminal est ouvert, que Python est installé et que le port 8000 est disponible. |

Une installation sur localhost ne partage pas automatiquement le stockage de GitHub Pages. Effacer les données du site entraîne la perte des sauvegardes correspondantes.

## 8. Maintenance

Pour modifier l'application, travailler sur une copie de la version finale et conserver les anciennes versions. Mettre à jour les documents si le fonctionnement, les dépendances ou les règles de jeu changent.

La documentation de référence est disponible à la racine : [accueil.md](accueil.md), [utilisateur.md](utilisateur.md), [technique.md](technique.md) et [installation.md](installation.md).
