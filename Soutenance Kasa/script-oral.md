# Script oral — soutenance Kasa

**Durée visée : 15 minutes.** Les passages entre crochets sont des actions, pas des phrases à réciter. Le rythme suppose une démonstration réelle du site et une courte lecture du code. Les choix techniques et fonctionnalités ci-dessous correspondent au dépôt consulté. Vérifie avant la soutenance que l'API démarre et que le rendu final est conforme aux maquettes.

## 0:00–1:00 — Présenter le projet

Bonjour. Je m'appelle Jeremy Roussel. Je vais vous présenter mon projet Kasa, réalisé dans le cadre du projet 8 de la formation Développeur Web d'OpenClassrooms.

Kasa est une application de location de logements. Mon travail porte sur le front-end : afficher les logements reçus du back-end, permettre de consulter leur détail et reproduire les maquettes de manière responsive.

L'idée du parcours est simple : une personne arrive sur l'accueil, choisit un logement, puis consulte les photos et les informations utiles avant de continuer sa navigation. J'ai donc organisé la présentation comme ce parcours, puis je reviendrai sur les choix de code qui le rendent possible.

Je vais d'abord parcourir l'application, puis expliquer l'organisation du code, les composants React, la navigation et les tests.

## 1:00–6:00 — Parcourir l'application

[Afficher la page d'accueil.]

Voici la page d'accueil. Les logements sont récupérés depuis l'API. Pendant le chargement, un message s'affiche. Si la récupération échoue, un message d'erreur s'affiche. Quand les données arrivent, la page les parcourt et affiche une carte pour chaque logement.

Je commence par l'accueil, car c'est le point de départ du parcours. Les cartes sont construites à partir des données de l'API : le contenu ne vient donc pas d'une liste écrite directement dans la page. Chaque carte correspond à un logement et sert aussi de lien vers sa page de détail.

[Faire défiler la liste puis ouvrir une carte.]

Chaque carte mène à une page de détail. L'identifiant du logement est placé dans l'URL. La page utilise cet identifiant pour retrouver les informations correspondantes.

[Montrer la page de détail et la galerie.]

Sur cette page, on retrouve les informations du logement, l'hôte, les équipements et les photos. La galerie commence par la première photo. Les boutons permettent de passer à la photo suivante ou précédente. La navigation revient au début après la dernière photo, et inversement. S'il n'y a qu'une photo, les boutons ne s'affichent pas.

Je montre les deux sens de navigation pour vérifier le comportement, y compris le retour de la première photo à la dernière. Le compteur indique la position dans la galerie. Les informations textuelles viennent du logement sélectionné ; la page ne doit pas mélanger les données de deux logements.

[Cliquer sur les boutons de la galerie, puis ouvrir et fermer les sections.]

Les sections Description et Équipements sont des composants Collapse réutilisés. Elles sont fermées au départ. Un clic les ouvre ou les referme.

[Revenir à l'accueil, ouvrir À propos, puis simuler une URL de logement inconnue.]

La page À propos réutilise également le composant Collapse. Une URL inconnue mène à la page d'erreur. J'ai aussi prévu les états de chargement et d'échec de l'appel à l'API.

Cette démonstration couvre ainsi le parcours principal, mais aussi quelques cas particuliers : une galerie avec une seule photo, une adresse qui ne correspond à aucune page et un chargement qui peut échouer.

## 6:00–12:00 — Expliquer les choix de code

[Ouvrir `src/main.jsx`, puis `src/router/Router.jsx`.]

Le projet utilise Vite pour démarrer le serveur de développement et construire les fichiers de l'application. React construit l'interface à partir de composants. La logique de navigation est regroupée dans le fichier Router.

Vite est l'outil demandé par les consignes du projet. En développement, il fournit le serveur qui me permet de voir l'application dans le navigateur. La commande de build prépare les fichiers pour qu'ils puissent être servis. React s'occupe de décrire les éléments de l'interface et de les mettre à jour quand les données ou l'état changent.

React Router associe une URL à une page. La route `/` affiche l'accueil, la route `/about` affiche la page À propos, et la route `/housing/:id` affiche un logement. Le symbole `:id` représente une valeur variable. La route finale affiche la page d'erreur si aucune route ne correspond.

Par exemple, deux adresses différentes sous `/housing/` peuvent afficher deux logements différents, car le composant lit la partie variable de l'URL. Les liens des cartes permettent de changer de page sans écrire moi-même un système de navigation. Une route de secours couvre les URL qui ne sont pas prévues.

[Ouvrir `src/pages/Home/Home.jsx` et `src/api/properties.js`.]

La fonction `getProperties` interroge l'API avec `fetch`. Elle vérifie la réponse avant de lire les données. Dans Home, `useEffect` lance la récupération au chargement de la page. `useState` garde la liste, l'état de chargement et l'erreur éventuelle.

Quand les données sont reçues, `map` crée une carte par logement. La clé `property.id` aide React à reconnaître chaque élément de la liste.

Je sépare l'appel à l'API de la page qui l'utilise. De cette façon, Home décrit ce qu'il faut afficher et le fichier API contient la demande de données. Les trois états sont faciles à distinguer : les données sont en cours de chargement, elles sont disponibles, ou une erreur s'est produite.

[Ouvrir `src/components/Collapse/Collapse.jsx`.]

Un composant React est une partie d'interface réutilisable. Ici, Collapse reçoit le titre et le contenu avec des props. Le state `isOpen` garde en mémoire si la section est ouverte. Au clic, le state change et React met à jour l'affichage. L'attribut `aria-expanded` indique aussi l'état du bouton.

Pour résumer la différence : les props viennent du composant qui utilise Collapse et décrivent son contenu. Le state appartient à Collapse et garde son état d'ouverture. Le même composant peut donc recevoir le titre Description à un endroit et le titre Équipements à un autre, tout en gérant chaque interaction.

[Ouvrir `src/components/Gallery/Gallery.jsx`.]

La galerie reçoit les photos et le titre avec ses props. Son state garde l'index de la photo affichée. Pour revenir au début après la dernière photo, le calcul utilise le reste de la division. Le même principe permet de revenir à la dernière photo quand on recule depuis la première.

J'ai séparé la galerie et les sections repliables des pages parce qu'elles ont un comportement autonome et peuvent être réutilisées. Par exemple, Gallery n'a pas besoin de connaître la page d'accueil : elle reçoit seulement les photos et le titre dont elle a besoin.

[Montrer brièvement `src/components`, `src/pages`, `src/api` et `src/router`.]

J'ai séparé les pages, les composants réutilisables, l'appel à l'API et le routeur. Cela permet de retrouver chaque responsabilité plus facilement. Chaque composant d'interface a son propre dossier avec son fichier React et, quand c'est utile, son fichier CSS.

Dans `pages`, je retrouve les grandes vues du site. Dans `components`, je retrouve les morceaux d'interface comme Banner, Card, Collapse et Gallery. Dans `api`, je retrouve la fonction de récupération. Dans `router`, je retrouve les chemins et les pages associées. Cette organisation reste proche des responsabilités visibles dans le projet.

## 12:00–14:00 — Qualité et vérifications

[Ouvrir le dossier `Tests`.]

J'ai des tests unitaires pour Banner, Collapse et Gallery. Les tests de Collapse vérifient son état initial, son ouverture et sa fermeture. Les tests de Gallery vérifient l'image initiale, le passage à la suivante, le retour à la dernière image et le cas d'une seule photo. Banner a aussi plusieurs tests.

J'ai choisi ces composants parce qu'ils sont importants dans l'interface et qu'ils montrent deux types de comportement. Banner affiche les données qui lui sont transmises. Collapse et Gallery ont un état qui change après une interaction. Les tests automatisent ces vérifications de base afin de repérer une régression si le comportement change.

Les consignes demandent de pouvoir expliquer les tests et d'atteindre 80 % de couverture pour les composants concernés. Je peux montrer le rapport de couverture et les résultats de l'exécution. Je vérifie aussi le rendu mobile, les interactions, les animations CSS et l'absence d'erreurs dans la console.

La couverture indique quelles parties du code ont été parcourues par les tests ; elle ne suffit pas, à elle seule, à prouver que tout fonctionne. C'est pour cela que je complète les tests par une vérification manuelle du parcours dans le navigateur. Je montre le résultat réel du rapport plutôt que de donner un chiffre de mémoire.

## 14:00–15:00 — Conclure

Ce projet m'a permis de mettre en pratique React, la navigation avec React Router, la récupération de données depuis une API et les tests de composants.

Les choix principaux sont une organisation par responsabilité, des composants réutilisables et un state local pour les interactions qui changent à l'écran.

J'ai terminé la présentation de l'application et de son code. Je suis prêt à répondre à vos questions.

## Repères pour les 10 minutes d'échange

- **Pourquoi Vite ?** Il sert à lancer le projet en développement et à préparer les fichiers pour la production, conformément à la consigne du projet.
- **À quoi servent les props ?** Elles transmettent des données d'un composant parent à un composant enfant.
- **À quoi sert le state ?** Il mémorise une valeur qui peut changer et déclencher une mise à jour de l'interface.
- **Comment fonctionne la galerie ?** Elle conserve l'index de l'image et le met à jour au clic, avec une navigation circulaire.
- **Pourquoi séparer les fichiers ?** Pour distinguer pages, composants, accès aux données et navigation, et retrouver plus facilement chaque partie.
- **Quels tests sont présents ?** Banner, Collapse et Gallery. Montrer les tests et le rapport réel plutôt que d'annoncer un taux non vérifié.

## Ressources pour s'entraîner

- **Coddy — ton lien pour reprendre les bases** : [Qu’est-ce que React ?](https://coddy.tech/docs/fr/react/what-is-react). Lis une petite partie, puis ferme la page et explique avec tes mots ce qu’est un composant et comment React affiche l’interface.
- **Coddy — parcours React (à faire en premier)** : [cours React en français](https://coddy.tech/landing/fr/react). Va directement aux fondamentaux : composants, JSX, props, state et événements, listes et clés. Dans les notes du projet, ce sont les notions liées à ta soutenance. La section suivante de Coddy aborde Next.js : ce n'est pas la navigation utilisée dans Kasa, qui utilise React Router.
- **Coddy — références React** : [exemples React modifiables](https://coddy.tech/docs/react). Utile pour revoir un concept et essayer un petit exemple.
- **Coddy — JavaScript** : [documentation JavaScript](https://coddy.tech/docs/fr/javascript), à consulter pour revoir fonctions, tableaux, objets et `map`.
- [Cours OpenClassrooms — Débutez avec React](https://openclassrooms.com/fr/courses/8710331-debutez-avec-react) : composants, props, state, événements, `useState` et `useEffect`.
- [Cours OpenClassrooms — Créez des animations CSS modernes](https://openclassrooms.com/fr/courses/5919246-creez-des-animations-css-modernes) : transitions et animations.
- [Cours OpenClassrooms — Concevez un contenu web accessible](https://openclassrooms.com/fr/courses/6691346-concevez-un-contenu-web-accessible) : interactions, boutons et textes alternatifs.
- [Cours OpenClassrooms — Initiez-vous au test et à la qualité logicielle](https://openclassrooms.com/fr/courses/7365096-initiez-vous-au-test-et-a-la-qualite-logicielle) : types de tests et lecture des résultats.
- [Maquettes Kasa sur Figma](https://www.figma.com/design/2BZEoBhyxt5IwZgRn0wGsL/Kasa_FR?node-id=0-1) et [prototype](https://www.figma.com/proto/2BZEoBhyxt5IwZgRn0wGsL/Kasa_FR?type=design&node-id=3-0).
- [Dépôt GitHub du projet](https://github.com/jeremyroussel4/kasa) et dossier local `Tests/` pour revoir le code et les tests.

## Entraînement simple

1. Lire le script une fois à voix haute avec un chronomètre.
2. Refaire la présentation en gardant seulement la carte de progression.
3. S'entraîner à expliquer avec ses propres mots : props, state, route dynamique, galerie et tests.
4. Refaire une dernière fois en cliquant réellement dans l'application.
