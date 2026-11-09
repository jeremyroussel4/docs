## 2026-11-09 — Kasa : tests unitaires

**Fait**
- Installé Vitest, Testing Library et l'environnement `jsdom`.
- Créé les tests de `Banner`, composant sans état.
- Créé les tests de `Collapse`, composant avec état.
- Ajouté les commandes `npm run test` et `npm run test:coverage`.
- Documenté les tests dans le README du frontend.

**Vérifié**
- 5 tests passent.
- La couverture atteint 100 % pour les composants testés.
- Le lint et le build passent.

**Suite**
- L'étape 9 est terminée. Préparer l'étape 10 : refaire le parcours
  principal, vérifier les derniers éléments et préparer la livraison.

## 2026-11-09 — Kasa : galerie et fiche logement

**Fait**
- Relié les cartes à la route dynamique `/housing/:id`.
- Récupéré le logement correspondant depuis l'API avec `useParams()`,
  `useEffect()` et `find()`.
- Créé la galerie avec navigation circulaire, compteur et boutons
  masqués lorsqu'il n'y a qu'une seule photo.
- Ajouté les informations du logement, l'hôte, la note, les tags et les
  deux `Collapse` de la fiche.
- Redirigé les identifiants invalides vers la page d'erreur.
- Ajouté une ouverture progressive des `Collapse` avec CSS.

**Vérifié**
- `npm run lint` passe.
- `npm run build` passe.

**À retenir**
- `useParams()` lit une valeur dynamique de l'URL.
- `find()` sélectionne le logement demandé.
- Le modulo `%` permet une navigation circulaire.
- `transition` rend l'ouverture du `Collapse` progressive.

**Suite**
- Vérifier le rendu et les interactions dans le navigateur, puis
  préparer les tests unitaires.

## 2026-11-06 — Kasa : page À propos et composant Collapse

**Fait**
- Réorganisé les styles pour rapprocher chaque fichier CSS du composant ou de la page concernée.
- Créé la route `/about` et la page À propos.
- Ajouté l'image `banner-about.jpg` à la bannière grâce à une prop `image`.
- Créé le composant réutilisable `Collapse`.
- Utilisé `useState(false)` pour fermer chaque Collapse par défaut.
- Utilisé un setter fonctionnel pour inverser l'état avec `setIsOpen((previous) => !previous)`.
- Utilisé `children` pour transmettre le contenu placé entre les balises de `Collapse`.
- Affiché les quatre sections Fiabilité, Respect, Service et Sécurité avec `map()` et une `key` stable.
- Ajouté un bouton accessible avec `type="button"` et `aria-expanded`.
- Ajouté le chevron CSS, sa rotation et les styles responsive desktop/mobile.
- Remplacé les textes de travail par les textes fournis pour la page À propos.

**Vérifié**
- Le build frontend passe avec `npm run build`.
- Le lint passe avec `npm run lint`.
- Chaque Collapse est fermé au départ et peut être ouvert ou fermé au clic.

**À retenir**
- `Collapse` gère son propre état local.
- `title` représente le titre de la barre et `children` représente son contenu.
- `map()` permet de réutiliser le même composant pour les quatre sections.
- Le bouton est préférable à un élément non interactif pour une commande au clavier.

**Suite**
- Étudier puis créer la galerie d'images de la page détail.

## 2026-11-05 — Kasa : comprendre une mise en ligne avec GitHub Pages

**Fait**
- Examiné la possibilité de publier le frontend Kasa avec GitHub Pages.
- Identifié le dépôt frontend `jeremyroussel4/kasa`.
- Compris que GitHub Pages héberge les fichiers construits du frontend, mais ne lance pas automatiquement le backend.
- Compris que l'URL `http://localhost:8080/api/properties` ne peut fonctionner que sur l'ordinateur qui lance localement le backend.
- Identifié la nécessité d'un hébergement public séparé pour l'API et d'une configuration CORS adaptée.

**À retenir**
- Le frontend React et le backend sont deux applications distinctes.
- Le dépôt GitHub du backend contient son code ; il ne constitue pas à lui seul un serveur accessible en ligne.
- Une application publiée ne doit pas appeler `localhost` pour accéder à une API distante.

**Suite**
- Reprendre l'étape 4 avec le composant `Collapse`.

## 2026-11-05 — Kasa : finalisation de la page d'accueil

**Fait**
- Récupéré les logements depuis l'API locale avec `getProperties()`.
- Géré le chargement et les erreurs avec `useState` et `useEffect`.
- Créé la bannière d'accueil avec son image de fond et son voile sombre.
- Créé les cartes réutilisables affichant l'image et le titre de chaque logement.
- Utilisé `key={property.id}` pour identifier chaque carte dans `map()`.
- Adapté la page aux maquettes desktop et mobile : grille de trois cartes sur desktop et une carte par ligne sur mobile.
- Intégré le logo dans le header et le footer, ainsi que la navigation et le pied de page responsive.
- Remplacé les styles de démonstration Vite par les styles globaux et Kasa.

**Vérifié**
- Le build frontend passe avec `npm run build`.
- Le lint passe avec `npm run lint`.
- L'image, le titre et les données de chaque logement sont rendus depuis l'API.

**À retenir**
- `Home` orchestre les données et délègue l'affichage à `Banner` et `Card`.
- `Card` reçoit un logement avec la prop `property`.
- `map()` construit la liste des composants et `key` donne à React un identifiant stable.

**Suite**
- Reprendre l'étape 4 avec le composant `Collapse`.

## 2026-11-04 — Kasa : routage de base

**Fait**
- Installé `react-router-dom` dans le frontend Kasa.
- Créé un routeur séparé dans `src/router/Router.jsx`.
- Relié `App.jsx` au routeur.
- Ajouté les routes `/`, `/housing/:id` et `*`.
- Ajouté un `Header` et un `Footer` communs.

**À retenir**
- `Route` associe une URL à un composant.
- `:id` représente un paramètre dynamique.
- `Link` permet de naviguer sans recharger toute l'application.
- `useParams()` permettra de récupérer l'identifiant du logement.

**Vérifié**
- `/` fonctionne.
- `/housing/test` fonctionne.
- Une URL inconnue affiche la page d'erreur.
- Le frontend Kasa utilise son propre serveur.

**Suite**
- Vérifier les liens du Header et de la page d'erreur.
- Commencer l'étape 3 : `Banner`, `Card` et API.

## 2026-11-01 — JavaScript : fonctions, boucles et FizzBuzz

Fait

- Exercices sur `isValid` (admin toujours valide, user avec `qweasd`, puis `return false`) et `sumOfEvens` ; le `return` de la somme doit être après la boucle.
    
- FizzBuzz : tester 3 et 7 ensemble d’abord, puis les multiples séparément et renvoyer `String(int)` sinon. Boucler de 1 à `num` avec `fizzbuzz(i)` ; « Almost Fizz » concerne un nombre contenant 3, divisible ni par 3 ni par 7 (`String(int).includes('3')`). À retenir
    
- Dire simplement : « Je teste chaque valeur dans la boucle, dans l’ordre des conditions, puis je renvoie le résultat correspondant. » »## 2026-10-30 — Certification React et profils professionnels

**Fait**
- Terminé le parcours « React — Les fondamentaux » sur Coddy et obtenu le certificat. Ajouté la certification et son lien de vérification à mon profil OpenClassrooms.
- Mis à jour mes profils LinkedIn et France Travail pour mettre en avant ma formation de Testeur Logiciel, mes compétences QA et web, mes projets et mes dépôts GitHub. Sur France Travail, supprimé les compétences sans lien avec mon parcours actuel.
- Préparé un nouveau CV d’une page orienté QA junior, avec mes projets OpenClassrooms, mon expérience socio-éducative, ma formation et le certificat Coddy.

**À retenir**
- Le certificat Coddy est consultable en ligne et mes réalisations GitHub sont regroupées pour faciliter leur consultation.

**Suite**
- Ajouter le lien LinkedIn au profil GitHub et aux réalisations France Travail.


## 2026-10-28 — React : lecture des composants et structure de l’application

**Fait**
- Travaillé la lecture du code dans l’ordre où il est écrit, en reprenant l’exemple d’une fonction `Header` puis du composant `App` qui l’utilise.
- Revu le vocabulaire précis pour décrire une fonction, un composant, `return`, une balise HTML et `export default`.
- Vérifié la cohérence du lexique afin que les explications permettent de reconnaître directement les éléments du code.
- Inspecté l’exercice « Commencer avec react » sur StackBlitz : le bouton était présent dans `src/App.jsx`, mais `src/main.jsx` affichait `MyComponent`, qui rendait « Hello OpenClassrooms 👋 ».

**À retenir**
- Il faut suivre les instructions dans leur ordre et nommer les éléments comme ils apparaissent dans le code.
- `main.jsx` choisit le composant affiché dans la page ; pour afficher le bouton de `App.jsx`, il faut rendre `<App />`.

**Suite**
- Commencer l’étude des états React avec `useState`.

## 2026-10-29 — React : états, `useState` et rendu conditionnel

**Fait**
- Commencé la séance avec les états React et `useState` : `useState(0)` reçoit la valeur initiale et renvoie la valeur d’état actuelle ainsi que son setter.
- Revu que chaque appel à `useState` possède son état et son setter indépendants ; un setter associé au mauvais état peut rester syntaxiquement valide tout en donnant un résultat incorrect.
- Revu la règle de ne pas réaffecter directement une constante d’état : on demande une mise à jour avec le setter.
- Relié les événements au rendu : une fonction fléchée dans `onClick` s’exécute au clic ; l’appel direct du setter pendant le rendu est une erreur classique.
- Étudié l’état booléen comme interrupteur (`isOpen`), l’inversion avec `!` et le rendu conditionnel avec `null`.
- Terminé un exercice Coddy sur les tâches : filtrage avec `filter`, affichage avec `map`, `key` basée sur l’identifiant, et badge conditionnel avec `&&`.
- Ajouté au lexique les notions de liste filtrée, de `key` stable et de l’opérateur `%`, en énonçant les exemples de code.
- Harmonisé `docs/Lexique.md` avec les définitions fournies : explication de `useState` dans l’ordre du code, états indépendants, booléen et rendu conditionnel. Ajouté une entrée lexicale autonome pour `null` et réparé la phrase abîmée dans « Hook React ».
- Consolidé la méthode de verbalisation : suivre le code ligne par ligne, nommer les éléments tels qu’ils sont écrits (`Header`, `App`, `h1`, `div`, `return`, `export default`) et distinguer la déclaration d’une fonction de son rôle de composant.
- Conservé les explications déjà cohérentes sur les props, `children` et les fonctions de rappel.

**À retenir**
- `useState(0)` passe `0` comme valeur initiale ; `count` est la valeur actuelle et `setCount` demande sa mise à jour.
- `setCats` met à jour `cats` et `setDogs` met à jour `dogs`.
- `null` dans le JSX indique à React de ne rien afficher à cet endroit.
- Le point d’entrée détermine quel composant est affiché : ici, `main.jsx` doit rendre `<App />` pour montrer le bouton défini dans `App.jsx`.

**Suite**
- Modifier `src/main.jsx` dans StackBlitz pour rendre `<App />`, puis vérifier l’aperçu.
- Continuer les exercices sur `useState`, les événements et le rendu conditionnel.

## État actuel — 26 octobre 2026

- **Projet :** poursuite de l'apprentissage de React avec l'exercice `la-maison-jungle`.
- **Étape actuelle :** interagir avec les composants grâce aux événements et à `useState`.
- **Progression :** exercice sur `CareScale` et `Footer` terminé.

## 2026-10-26 — React : événements, état et formulaires contrôlés

**Fait**
- Ajouté un `onClick` dans `CareScale` pour afficher le niveau de soin d'une plante.
- Utilisé `careType` pour distinguer l'eau et la lumière.
- Utilisé `scaleValue` pour traduire `1`, `2` et `3` en `peu`, `modérément` et `beaucoup`.
- Compris qu'une fonction comme `handleClick` peut être déclarée dans un composant et appelée par un événement.
- Compris la différence entre le JavaScript placé dans une fonction et le JSX retourné par le composant.
- Ajouté un champ e-mail contrôlé dans `Footer` avec `value`, `onChange` et `useState`.
- Utilisé `onBlur` pour vérifier que l'adresse saisie contient `@` lorsque l'utilisateur quitte le champ.
- Observé la propagation d'un clic : un clic sur `CareScale` peut aussi déclencher le `onClick` de `PlantItem`.

**À retenir**
- `onClick={handleClick}` transmet une fonction à React ; `onClick={handleClick()}` l'exécuterait immédiatement.
- Pour transmettre une valeur, on utilise une fonction fléchée, par exemple `onClick={() => handleClick(name)}`.
- `onChange` met à jour la valeur d'un champ, tandis que `onBlur` se déclenche quand le champ perd le focus.
- Un composant contrôlé garde la valeur du champ dans l'état React.

**Suite**
- Continuer le cours React et pratiquer les événements avec d'autres composants.
- Revenir progressivement vers les fonctionnalités du projet Kasa.

## État actuel — 24 octobre 2026

- **Projet :** poursuite de l'apprentissage de React avec l'exercice `la-maison-jungle`.
- **Étape actuelle :** comprendre le JSX, les composants, les props et la composition de composants.
- **Notion approfondie :** comprendre le rôle de `children` lorsqu'un composant est placé entre les balises d'un autre composant.

## 2026-10-24 — React : JSX, composants, props et `children`

**Fait**
- Revu la différence entre du HTML et du JSX dans un composant React.
- Compris que `Greeting` est une fonction qui reçoit des props et retourne du JSX.
- Compris que `name` est une prop classique transmise avec `<Greeting name="pipi de Chat" />`.
- Compris que `children` est une prop spéciale qui contient tout ce qui est placé entre `<Banner>` et `</Banner>`.
- Compris que placer `<Greeting />` à l'intérieur de `<Banner>` en fait un élément de `children`.
- Revu la déstructuration des props avec `({ children })` et `({ name })`.
- Compris que `className` en JSX correspond à `class` en HTML et qu'une classe CSS doit être définie dans un fichier CSS.
- Observé que deux éléments ayant la même classe peuvent avoir une apparence différente si leurs balises HTML sont différentes, par exemple `<h1>` et `<p>`.
- Revu les exports et les imports de `Banner` et `Greeting`.

**À retenir**
- Un composant React est une fonction JavaScript qui retourne du JSX.
- Les props sont des informations transmises par un composant parent à un composant enfant.
- `children` permet à un composant parent d'afficher le contenu placé à l'intérieur de ses balises.
- `className="lmj-title"` utilise directement la valeur `"lmj-title"`, tandis que `className={className}` utilise la valeur d'une variable.
- `Banner` et `Greeting` peuvent être définis dans le même fichier tout en restant deux composants distincts.

**Suite**
- Continuer les exercices React sur les événements et `useState`.
- Poursuivre la construction de `la-maison-jungle` avant de commencer le développement fonctionnel de Kasa.

## État actuel — 23 octobre 2026

- **Projet :** poursuite de l'apprentissage React avant le développement fonctionnel de Kasa.
- **Exercice local :** création de `la-maison-jungle` avec Vite dans `/Users/jeremy/developement/Exercices`.
- **Vérifications :** dépendances installées ; `npm run lint` et `npm run build` réussissent.
- **Étape actuelle :** comprendre les composants réutilisables, les props, les listes et le rendu conditionnel.

## 2026-10-23 — React : projet Vite et composants réutilisables

**Fait**
- Créé un projet React local avec `npm create vite@latest la-maison-jungle -- --template react`.
- Installé les dépendances avec `npm install`.
- Remplacé l'écran de démonstration Vite par un composant `Banner` affichant « 🌿 La maison jungle ».
- Organisé les composants dans `src/components`, notamment `Banner`, `Cart`, `ShoppingList`, `PlantItem` et `CareScale`.
- Affiché le panier avec trois prix et un total de 33 €.
- Affiché les plantes depuis `plantList` avec `map()`, et regroupé les catégories avec `reduce()`.
- Compris `CareScale` : ses props `scaleValue` et `careType` déterminent le nombre et le type d'icônes affichées pour l'eau ou la lumière.
- Appris à lancer le rendu en direct avec `npm run dev` et l'adresse locale `http://localhost:5173`.

**À retenir**
- Vite fournit le serveur de développement et le build de production d'un projet React.
- Les props permettent de transmettre des données à un composant réutilisable.
- `map()` génère plusieurs éléments à partir d'un tableau ; chaque élément rendu doit avoir une `key`.
- Un ternaire et une comparaison permettent de faire du rendu conditionnel.

**Suite**
- Continuer les exercices du cours sur les événements et `useState`.
- Remplacer progressivement l'alerte de `PlantItem` par une interaction avec le panier.

## État actuel — 22 octobre 2026

- **Projet :** Projet 8 OpenClassrooms — Kasa.
- **Frontend :** Vite + React dans `front/` ; dépôt public `jeremyroussel4/kasa`, branche `main`.
- **Backend :** dépôt de test OpenClassrooms dans `back/` ; l’API `/api/properties` a répondu sur `http://localhost:8080`.
- **Documentation :** dépôt privé `jeremyroussel4/docs` dans le coffre Obsidian iCloud « Kasa — Notes de projet », également ouvert dans VS Code.
- **Étape actuelle :** suivre le cours React avant de commencer le développement fonctionnel de Kasa.

## 2026-10-22 — React : composants, JSX et exercice

**Fait**
- Lu le chapitre « Écrivez du code modulaire avec les composants en JSX ».
- Avancé l’exercice StackBlitz P1C3 : transformé le nom de la boutique en majuscules, composé `Banner` avec `Header` et `Description`, puis créé `Cart` avec trois plantes, leurs prix et un total de 33 €.
- Passé en revue les questions du quiz « Comprendre les principes de React ».

**À retenir**
- Une interface React se construit en assemblant des composants réutilisables ; un composant peut en afficher d’autres.
- Les accolades `{}` dans le JSX affichent une valeur ou le résultat d’une expression JavaScript.
- Une constante (`const`) peut garder un prix ou un total calculé à partir d’autres valeurs.
- Plusieurs éléments côte à côte doivent être regroupés dans un parent, par exemple un Fragment `<>...</>`.

**Suite**
- Vérifier dans l’aperçu StackBlitz que la bannière, le panier, les trois prix et le total de 33 € s’affichent.
- Terminer le quiz, puis commencer « Créez votre premier projet React avec Vite ».

## 2026-10-21 — React et documentation iCloud

**Fait**
- Exploré le projet d’exercice StackBlitz et son aperçu dans le navigateur.
- Enrichi `docs/lexique.md` avec StackBlitz, Vite, React, ReactDOM, JSX, `index.html` et `main.jsx`. Le commit du lexique sur `main` a été confirmé.
- Copié le dépôt `docs`, avec son historique Git, dans le coffre iCloud ; ajouté ce dossier à VS Code et supprimé l’ancienne copie locale.

**À retenir**
- StackBlitz fournit un éditeur et un aperçu de l’application.
- `index.html` charge `src/main.jsx`, qui importe les composants et les affiche dans `#root`.
- iCloud synchronise les fichiers ; Git garde leur historique. VS Code peut ouvrir plusieurs dépôts. Un commit enregistre les changements, puis un push les envoie au dépôt distant.

**Suite**
- Vérifier la synchronisation du coffre sur l’iPhone.
- Continuer le cours React et consigner les notions utiles.

## 2026-10-21 — Exercice React
- Forké l’exercice StackBlitz pour conserver ma propre version et pouvoir le reprendre plus tard.
- Créé un composant `Header` qui affiche le titre « La maison jungle » dans une balise `<h1>`, puis affiché ce composant dans la page.
- Vérifié que l’affichage simple sur fond blanc correspond à l’exercice ; le style viendra ensuite.

**À retenir**
- React permet de construire une page avec des morceaux séparés en composants, par exemple une carte de logement.
- `createRoot` relie React à la zone `#root` de la page HTML ; `render` y affiche le composant.
- Une bibliothèque est une boîte à outils qu’on appelle quand on en a besoin ; un framework donne davantage de cadre à l’application. React est généralement présenté comme une bibliothèque pour construire l’interface.
- Ajouté au lexique les notions de composant React et de balise `<h1>`.

## 2026-10-19 — Mise en place initiale

**Fait**
- Initialisé le frontend avec Vite et React, installé les dépendances et récupéré le backend de test OpenClassrooms dans un dossier séparé.
- Organisé le projet en `front/`, `back/` et `docs/`, puis initialisé Git pour le frontend.
- Créé le dépôt GitHub public `jeremyroussel4/kasa` pour le frontend, protégé `.env` avec `front/.gitignore` et rédigé le README.

**Vérifié pendant cette séance**
- `npm run build` réussissait dans `front/` ; le backend répondait à `/api/properties` sur `http://localhost:8080`.
- Les commits étaient attribués à Jeremy Roussel sans co-auteur Copilot ; `node_modules/` et `dist/` étaient ignorés.

**À retenir**
- Premiers repères sur Vite, React, npm, Git/GitHub, `.gitignore` et la séparation frontend/backend/documentation.

**Décisions**
- Le dépôt public `kasa` contient le frontend ; le backend de test reste séparé.
- Les commits sont attribués à Jeremy Roussel, sans co-auteur Copilot.

---

*Pour chaque nouvelle séance : ajouter une date, puis quelques lignes sur ce qui a été fait, appris et prévu.*
