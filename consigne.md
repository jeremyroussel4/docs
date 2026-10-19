# Projet 8 --- Kasa

## 1. Contexte du projet

Je réalise le projet 8 d'OpenClassrooms : développer le front-end d'une
application de location de logements appelée **Kasa**.

Je travaille comme développeur front-end dans le scénario du projet. Le
site doit suivre les maquettes et le prototype Figma fournis, être
responsive et présenter les données provenant de l'API fournie.

### Objectifs pédagogiques

-   Initialiser une application React avec Vite.
-   Configurer la navigation avec React Router.
-   Construire une interface à partir de composants React réutilisables.
-   Récupérer et afficher les données du back-end via des appels API.
-   Réaliser des animations CSS.
-   Écrire des tests unitaires sur des composants avec et sans état.

## 2. Contraintes techniques

-   Utiliser **Vite**, **React** et **React Router**.
-   Le **Sass est facultatif**.
-   Limiter les dépendances au strict nécessaire : les consignes du
    projet demandent de ne pas ajouter d'autres packages que Vite, React
    Router et éventuellement Sass.
-   Le back-end fourni existe déjà : **ne pas modifier son code**.
-   Suivre les maquettes et le prototype Figma, y compris le
    comportement responsive et les animations.
-   Vérifier le fonctionnement de l'application et traiter les erreurs
    de navigation et de chargement des données.

> Remarque : certaines anciennes ressources du cours mentionnent Create
> React App. Pour l'initialisation de ce projet, suivre la consigne Kasa
> qui demande Vite.

## 3. Références officielles

-   [Maquettes Figma
    Kasa](https://www.figma.com/design/2BZEoBhyxt5IwZgRn0wGsL/Kasa_FR?node-id=0-1)
-   [Prototype Figma
    Kasa](https://www.figma.com/proto/2BZEoBhyxt5IwZgRn0wGsL/Kasa_FR?type=design&node-id=3-0)
-   [Dépôt du back-end de
    test](https://github.com/OpenClassrooms-Student-Center/TesteurLogiciel_appli_location_immobiliere_React)
-   [Coding guidelines Kasa
    (PDF)](https://course.oc-static.com/projects/D%C3%A9veloppeur+Web/IW_P8+React+Kasa/Outils+et+contraintes+techniques+(1).pdf)
-   [Documentation Vite](https://vite.dev/guide/)
-   [Documentation React](https://react.dev/learn)
-   [Documentation React Router](https://reactrouter.com/)
-   [Documentation React sur les listes et les
    clés](https://react.dev/learn/rendering-lists)

Les consignes officielles et les coding guidelines priment sur les
résumés de ce fichier en cas de doute.

## 4. Fonctionnalités attendues

### Navigation et structure générale

-   Créer les différentes pages et configurer leur navigation avec React
    Router.
-   Prévoir un composant séparé pour le routeur.
-   Mettre en place les éléments communs de l'interface, notamment le
    header et le footer, ou un layout équivalent.
-   Afficher une page d'erreur lorsqu'une URL ne correspond à aucune
    route.

### Page d'accueil et données

-   Créer les composants `Banner` et `Card`.
-   Récupérer la liste des logements depuis l'API.
-   Afficher les logements disponibles sur la page d'accueil.
-   Utiliser les mécanismes React adaptés, notamment `useState` et
    `useEffect` lorsque nécessaire.
-   Fournir des clés stables aux éléments d'une liste afin d'éviter les
    avertissements React.

L'URL de l'API indiquée dans les consignes est :

`http://localhost:8080/api/properties`

Le back-end doit être démarré localement pour pouvoir récupérer les
données. Consulter son README et les coding guidelines pour les
instructions exactes.

### Composant Collapse

-   Les Collapses sont fermés par défaut.
-   Un clic ouvre un Collapse fermé.
-   Un clic ferme un Collapse ouvert.
-   Les animations doivent correspondre au prototype Figma.
-   Le composant doit être réutilisable dans les pages concernées.

### Galerie / diaporama

-   Les boutons précédent et suivant permettent de naviguer entre les
    photos.
-   Depuis la première photo, « précédent » affiche la dernière.
-   Depuis la dernière photo, « suivant » affiche la première.
-   Si le logement ne possède qu'une photo, ne pas afficher les boutons
    précédent et suivant.
-   Les éventuels indicateurs de position doivent être adaptés au nombre
    de photos, conformément aux consignes et à la maquette.
-   La galerie conserve la hauteur prévue par Figma ; les images sont
    centrées et recadrées dans le cadre.

### Page d'un logement

-   Afficher les informations du logement à partir des données de l'API.
-   Réutiliser le composant Collapse.
-   Si l'identifiant du logement est invalide, rediriger vers la page
    d'erreur.

### Qualité, responsive et tests

-   Vérifier le rendu à différentes tailles d'écran.
-   Comparer le rendu et les animations aux maquettes et au prototype
    Figma.
-   Vérifier les erreurs de navigation et les états interactifs.
-   Écrire des tests unitaires pour au moins un composant avec état et
    un composant sans état.
-   Atteindre au moins **80 % de couverture pour chacun des composants
    testés**, selon les consignes du projet.

## 5. Feuille de route suggérée

Cette liste sert à organiser le travail ; elle ne remplace pas les
étapes détaillées de la plateforme OpenClassrooms.

1.  Lire les consignes et les coding guidelines ; explorer les maquettes
    et le prototype.
2.  Initialiser le projet avec Vite et vérifier que l'application
    démarre.
3.  Initialiser le dépôt Git et effectuer des commits réguliers.
4.  Installer React Router et mettre en place les routes, les pages et
    le layout général.
5.  Créer `Banner` et `Card`, puis connecter la page d'accueil à l'API.
6.  Créer et animer `Collapse`.
7.  Créer la galerie et vérifier la navigation circulaire entre les
    photos.
8.  Développer la page détaillée d'un logement et gérer les identifiants
    invalides.
9.  Créer ou finaliser la page d'erreur.
10. Tester les composants, vérifier la couverture, le responsive, les
    animations et les erreurs.
11. Comparer le résultat final aux maquettes et effectuer les
    corrections nécessaires.

Les étapes qui dépendent du routage doivent attendre que celui-ci
fonctionne. Les étapes 4 à 6 du parcours OpenClassrooms peuvent être
réalisées dans l'ordre le plus adapté, comme le précise l'énoncé.

## 6. Ressources de cours

### React --- cours principal

[Débutez avec
React](https://openclassrooms.com/fr/courses/8710331-debutez-avec-react)

Notions particulièrement utiles pour Kasa :

-   logique de React et composants JSX ;
-   initialisation avec Vite ;
-   styles et ressources statiques ;
-   listes et conditions ;
-   props ;
-   événements ;
-   état local avec `useState` ;
-   partage de l'état ;
-   effets avec `useEffect`.

### Animations CSS

[Créez des animations CSS
modernes](https://openclassrooms.com/fr/courses/5919246-creez-des-animations-css-modernes)

Notions à revoir selon les besoins :

-   transitions et pseudo-classes ;
-   propriétés `transform` et `transform-origin` ;
-   opacité ;
-   `@keyframes` et propriétés d'animation ;
-   vérification des performances avec les DevTools.

### Next.js --- cours complémentaire

[Créez une application React avec
Next.js](https://openclassrooms.com/fr/courses/8710351-creez-une-application-react-avec-next-js)

Ce cours est présent dans le parcours OpenClassrooms. Toutefois, Kasa
demande ici Vite et React Router, pas Next.js. Ne pas remplacer la stack
demandée par Next.js. Utiliser les notions générales de React de ce
cours seulement si elles sont utiles à la tâche en cours.

## 7. Instructions pour GitHub Copilot et Codex

### Rôle attendu

Agis comme **tuteur de programmation**, pas comme un développeur qui
réalise le projet à ma place.

-   Explique les concepts nécessaires avec des mots accessibles avant de
    proposer une solution.
-   Découpe le travail en petites étapes concrètes.
-   Laisse-moi écrire le code et réfléchir autant que possible.
-   Ne génère pas une page ou une fonctionnalité entière sans que je le
    demande explicitement.
-   Lorsque tu proposes du code, explique les éléments importants et
    pourquoi ils sont nécessaires.
-   Pour les erreurs, aide-moi à comprendre la cause et à la corriger
    plutôt que de remplacer tout le code.
-   Respecte les exigences du projet et limite les dépendances.
-   Signale les problèmes d'accessibilité, les avertissements de console
    et les cas limites pertinents.
-   Ne prétends jamais avoir lu, exécuté, testé ou modifié quelque chose
    si tu ne l'as pas réellement fait.

### Au début d'une séance ou d'une nouvelle tâche

1.  Consulte ce fichier et, s'ils existent, `docs/ROADMAP.md` et
    `docs/JOURNAL.md`.
2.  Identifie l'étape actuelle et ce qui est déjà réalisé.
3.  Explique brièvement l'objectif et les connaissances utiles.
4.  Propose **une petite action à la fois**.
5.  Donne un moyen simple de vérifier que cette action a réussi.

Si une information manque ou si les consignes semblent contradictoires,
demande-moi de vérifier la source officielle plutôt que d'inventer une
réponse.

### À la fin d'une tâche

1.  Aide-moi à vérifier le résultat dans le navigateur, le terminal ou
    les tests, selon le cas.
2.  Résume ce que j'ai appris.
3.  Indique ce qui reste à faire.
4.  Propose une courte mise à jour du journal de progression.
5.  Ne marque pas une tâche comme terminée tant qu'elle n'a pas été
    vérifiée.

### Règles de collaboration

-   Ne lance pas de commande destructive et ne supprime pas de fichiers
    sans m'expliquer le risque et obtenir mon accord.
-   Avant d'ajouter une dépendance, vérifie qu'elle est autorisée par
    les consignes.
-   Préfère les changements ciblés aux réécritures générales.
-   Respecte le style et l'organisation déjà présents dans le projet,
    sauf raison expliquée.
-   Si tu proposes plusieurs options, recommande-en une et explique
    brièvement le compromis.
-   Distingue clairement les exigences officielles, les recommandations
    et tes propres suggestions.

## 8. Suivi de progression

Le suivi détaillé doit être conservé dans des fichiers distincts :

-   `docs/ROADMAP.md` : étapes, statut et critères de validation.
-   `docs/JOURNAL.md` : date, travail réalisé, notions apprises,
    difficultés, décisions et prochaine action.

Mettre ces fichiers à jour au fil du projet plutôt que de conserver tout
l'historique dans ce document.

## 9. Première action actuelle

Avant de lancer les commandes d'initialisation :

1.  Vérifier que VS Code a ouvert le bon dossier `kasa`.
2.  Vérifier si ce dossier contient déjà des fichiers, notamment
    `package.json`, `src/` ou `vite.config.js`.
3.  Si une commande d'initialisation est déjà en cours dans le terminal,
    terminer cette étape et examiner son résultat avant de relancer une
    autre commande.
4.  Ne lancer `npm install` et `npm run dev` qu'une fois le projet Vite
    créé et le fichier `package.json` présent.

Ne passe pas à l'étape suivante sans vérifier le résultat de l'étape
actuelle.
