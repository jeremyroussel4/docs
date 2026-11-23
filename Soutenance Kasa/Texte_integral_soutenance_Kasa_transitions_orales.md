# Soutenance Kasa — texte intégral avec transitions orales

**À lire le jour de la soutenance.** Les phrases normales sont destinées au jury. Les indications entre crochets sont des consignes pour vous : elles ne sont pas à lire. Chaque changement de diapositive ou d'écran est précédé d'une phrase orale. Il ne doit pas y avoir de changement d'écran silencieux.

---

## Introduction

[ÉCRAN : afficher le PowerPoint — diapositive 1, couverture.]

Bonjour, je m'appelle Jérémy Roussel. Je suis en formation chez OpenClassrooms.

[TRANSITION ORALE : pendant cette phrase, passer à la diapositive 2.]

Je vais vous présenter le projet Kasa, une application de location de logements.

Mon travail porte sur le front-end : afficher les logements récupérés depuis le back-end, permettre à l'utilisateur de consulter les détails d'un logement et reproduire les maquettes fournies.

Le projet utilise React, Vite et React Router.

[TRANSITION ORALE : pendant cette phrase, passer à la diapositive 3.]

Pour commencer, je vais vous présenter le parcours que peut suivre un utilisateur sur le site, avant de revenir sur le fonctionnement du code.

[TRANSITION ORALE : pendant cette phrase, passer à la diapositive 4.]

Je vais donc vous montrer directement le site, en partant de la page d'accueil et en ouvrant ensuite une fiche logement.

[ÉCRAN : masquer le PowerPoint et afficher le navigateur sur la page d'accueil de Kasa.]

## Présentation du site

[ÉCRAN : navigateur — page d'accueil de Kasa. Le PowerPoint reste masqué pendant cette démonstration.]

Voici la page d'accueil. On retrouve les différents logements proposés. Je vais ouvrir un logement pour vous montrer le parcours.

[ACTION : cliquer sur une carte de logement.]

On arrive sur la page de détail. On retrouve les informations du logement et ses photos.

[ACTION : montrer la galerie et cliquer une fois sur « Suivant », puis éventuellement sur « Précédent ».]

La galerie affiche une photo à la fois. Les boutons permettent de passer à la photo suivante ou précédente. La navigation est circulaire : après la dernière photo, on revient à la première.

[ACTION : ouvrir « Description », puis « Équipements ».]

On retrouve aussi les sections Description et Équipements. Elles sont fermées au départ et un clic permet de les ouvrir ou de les refermer.

Le même composant est également utilisé sur la page À propos.

[ÉCRAN : réafficher le PowerPoint sur la diapositive 5 — Partie 2, « Comprendre le fonctionnement ».]

Je viens de vous montrer le parcours côté utilisateur. Je vais maintenant passer de l'interface au code pour expliquer comment j'ai construit cette application et comment les différentes parties communiquent entre elles.

[TRANSITION ORALE : pendant cette phrase, passer à la diapositive 6.]

Je vais commencer par l'organisation du projet et la récupération des logements, puis je présenterai les composants et la navigation.

[ÉCRAN : masquer le PowerPoint et afficher VS Code sur le dossier `front/`.]

## Organisation du projet et Vite

Le projet est initialisé avec Vite. Vite me permet de lancer le serveur de développement et de préparer les fichiers pour le build.

Le point d'entrée de React est `main.jsx`. J'ai organisé le code en plusieurs dossiers selon leur rôle : les pages, les composants, les appels à l'API et le routeur.

[ÉCRAN : VS Code — montrer l'arborescence de `src/`, puis ouvrir `src/api/properties.js`.]

## Récupérer et afficher les logements

J'ai séparé la partie qui communique avec l'API dans un fichier à part.

Dans `properties.js`, la fonction `getProperties` utilise `fetch` pour demander les logements au serveur. Elle vérifie d'abord si la réponse est correcte, puis `response.json()` permet de récupérer les données.

[ÉCRAN : ouvrir `src/pages/Home/Home.jsx`. Montrer les appels à `useState`, puis `useEffect`, puis le `map`.]

Dans le composant Home, `useState` conserve les éléments dans `properties`. Il y a aussi un état pour le chargement et un autre pour l'erreur éventuelle.

Au départ, la liste est vide et le chargement est à `true`, parce que les données ne sont pas encore arrivées.

Ici, `useEffect` sert à lancer `getProperties` au chargement du composant.

Quand les données arrivent, `setProperties` met à jour la liste. Si la récupération échoue, le `catch` indique qu'il y a une erreur. Le `finally` permet de terminer le chargement dans les deux cas.

Ensuite, `map` parcourt les logements et crée une carte pour chacun d'entre eux.

La propriété `key` utilise l'identifiant du logement. Elle permet à React de reconnaître les différents éléments de la liste.

La séparation est donc assez simple : le fichier API récupère les données, et Home s'occupe de les afficher.

[ACTION : montrer brièvement `src/components/Card/Card.jsx`.]

La carte reçoit le logement avec la prop `property`. Elle peut ainsi afficher les informations de ce logement et proposer un lien vers sa fiche.

[ÉCRAN : ouvrir `src/components/Collapse/Collapse.jsx`.]

## Composants, props et état avec Collapse

Un composant est une partie de l'interface.

Ici, Collapse reçoit deux props : `title` et `children`.

`title` correspond au titre de la section. `children` récupère le contenu, par exemple le paragraphe transmis par le composant parent entre les balises de Collapse.

[ÉCRAN : montrer `useState(false)`.]

Au départ, `isOpen` vaut `false`, donc le Collapse est fermé.

[ÉCRAN : montrer le `onClick` et le setter fonctionnel.]

Quand l'utilisateur clique sur le bouton, le setter inverse l'état précédent : si c'était `false`, cela devient `true`, et inversement.

[ÉCRAN : montrer le ternaire qui ajoute `collapse--open`, puis ouvrir `Collapse.css`.]

Le ternaire ajoute la classe `collapse--open` quand le composant est ouvert. Ensuite, le CSS utilise cette classe pour modifier l'apparence.

Le composant Collapse est utilisé sur la fiche logement et sur la page À propos. On garde le même fonctionnement, mais on lui transmet un titre et un contenu différents.

[ÉCRAN : si cela est utile, montrer dans `About.jsx` que `map` associe chaque contenu à son titre et crée un Collapse pour chaque section.]

## La galerie

[ÉCRAN : ouvrir `src/components/Gallery/Gallery.jsx`. Montrer les props `pictures` et `title`, puis `currentIndex`.]

La galerie reçoit deux props : `pictures`, qui contient les photos, et `title`, qui sert notamment au texte alternatif de l'image.

Elle possède un state appelé `currentIndex`, qui commence à zéro. Cela signifie que la première photo est affichée au départ.

[ÉCRAN : montrer les fonctions de navigation.]

Quand on clique sur suivant ou précédent, on modifie cet index.

Le calcul utilise le modulo pour permettre de revenir au début ou à la fin du tableau. C'est ce qui permet la navigation circulaire.

[ÉCRAN : montrer l'image, le compteur et la condition `pictures.length > 1`.]

L'image affichée dépend de l'index. Le compteur indique la position dans la galerie. Et s'il n'y a qu'une seule photo, les boutons précédent et suivant ne sont pas affichés.

## La navigation avec React Router

[ÉCRAN : ouvrir `src/router/Router.jsx` et montrer les routes.]

La navigation entre les pages est gérée avec React Router. J'ai regroupé les routes dans un seul fichier.

La route `/` correspond à l'accueil, `/about` à la page À propos et `/housing/:id` à la page de détail d'un logement.

Le `:id` représente une valeur variable dans l'adresse.

[ÉCRAN : ouvrir `src/pages/Housing/Housing.jsx` et montrer `useParams`, `find` et `<Navigate>`.]

Dans Housing, `useParams` récupère l'ID présent dans l'URL pour le comparer aux identifiants des logements dans `properties`.

`find` permet de retrouver le logement correspondant. Si l'ID n'est pas trouvé, j'active un état `notFound`, puis je retourne `<Navigate to="/error" replace />`. Cette redirection remplace l'adresse invalide dans l'historique.

Au démarrage du composant, `property` vaut `null`, car les données ne sont pas encore disponibles. J'ajoute donc une garde qui affiche rien tant que le logement n'a pas été trouvé. Cela évite notamment d'essayer d'accéder à `property.pictures` avant la fin de la récupération.

Lorsque l'identifiant change, `useEffect` réinitialise aussi les états `loading`, `error`, `notFound` et `property` avant de relancer la requête. Ainsi, chaque nouvelle recherche repart d'un état propre et ne conserve pas temporairement les données ou l'erreur précédentes.

La route `*` permet aussi d'afficher la page d'erreur lorsqu'une adresse ne correspond à aucune route prévue.

## Les tests

[TRANSITION ORALE : avant de revenir au PowerPoint, dire cette phrase.]

Après avoir expliqué comment le site récupère et affiche les données, et comment ses composants fonctionnent, je vais vous montrer comment j'ai vérifié certains de ces composants avec des tests.

[ÉCRAN : réafficher le PowerPoint sur la diapositive 7 — « Vérifier l'application ».]

J'ai mis en place des tests unitaires pour plusieurs composants : Banner, Collapse et Gallery.

Je vais prendre la galerie comme exemple, parce que ses tests permettent de vérifier à la fois l'affichage initial, les changements de photo et le cas où il n'y a qu'une seule image.

[ÉCRAN : masquer le PowerPoint, revenir à VS Code et ouvrir `Tests/Gallery.test.jsx`.]

`render` permet d'afficher le composant Gallery dans l'environnement de test, avec des photos et un titre.

`getByRole` permet de rechercher un élément selon son rôle. Ici, on recherche l'image avec le nom accessible « Un logement ».

Avec `expect`, on vérifie que l'image possède bien l'attribut `src` correspondant à la première photo. On vérifie aussi que le compteur affiche `1/2`.

[ÉCRAN : montrer le test avec `fireEvent.click`.]

Dans un autre test, `fireEvent.click` simule un clic sur le bouton suivant. On vérifie ensuite que l'image affichée correspond bien à la photo suivante.

Un autre test vérifie le retour à la dernière photo lorsqu'on clique sur précédent depuis la première.

[ÉCRAN : montrer le test `queryByRole`.]

Enfin, `queryByRole` permet de rechercher un élément sans provoquer d'erreur s'il est absent. Ici, on vérifie que les boutons ne sont pas présents lorsqu'il n'y a qu'une seule photo.

[ACTION : afficher le terminal dans le dossier `front/` et lancer `npm run test`.]

Le lancement des tests permet de vérifier que les scénarios prévus passent bien.

[ACTION : si le rapport est prêt et que le temps le permet, lancer `npm run test:coverage`. Ne pas annoncer de chiffre sans avoir vérifié le résultat actuel.]

Le rapport de couverture permet de voir quelles parties du code sont parcourues par les tests. Les consignes demandent au moins 80 % de couverture pour chaque composant testé. 

J’ai aussi créé un test pour Housing : avec un identifiant inexistant, je vérifie que l’application affiche bien la page 404.

## Animations CSS et responsive

[ÉCRAN : dans VS Code, ouvrir `src/components/Collapse/Collapse.css` et montrer les règles du chevron, du contenu et les transitions.]

Le Collapse a deux animations visibles : la flèche tourne et le contenu apparaît progressivement.

La classe `collapse--open` permet au CSS de reconnaître que le Collapse est ouvert. Les transitions rendent le changement progressif.

[ÉCRAN : montrer la media query.]

J'ai également adapté l'affichage aux différentes tailles d'écran. Je vérifie le rendu sur desktop et sur mobile pour voir si les éléments restent lisibles et bien positionnés.

[TRANSITION ORALE : avant de revenir au navigateur, dire cette phrase.]

Je vais maintenant revenir au site pour vous montrer le résultat de ces adaptations sur l'affichage, puis vérifier rapidement le comportement général de l'application.

[ÉCRAN : revenir au navigateur. Le PowerPoint reste masqué.]

[ACTION : réduire la largeur du navigateur ou utiliser le mode responsive des outils de développement. Montrer brièvement la page d'accueil ou la fiche logement. Vérifier la console.]

Je vérifie aussi la console pour repérer les erreurs ou les avertissements, ainsi que le comportement général des interactions.

## Conclusion

[TRANSITION ORALE : avant de réafficher le PowerPoint, dire cette phrase.]

Je vous ai présenté le parcours utilisateur, puis les principales parties du code et les vérifications effectuées. 

[ÉCRAN : réafficher le PowerPoint sur la diapositive 8 — Conclusion.]

Pour conclure, ce projet m'a permis de mettre en pratique React, la création de composants, la gestion des états, la récupération de données depuis une API et la navigation avec React Router.

J'ai appris à organiser le code en séparant les pages, les composants, l'API et le routeur.

J'ai aussi travaillé sur les interactions, les animations, le responsive et les tests.

Voilà pour la présentation de mon projet Kasa. Merci pour votre écoute.

[ACTION : rester sur la diapositive 8. Laisser le jury commencer les questions.]

---

## Réponse préparée si le jury demande comment les tests ont été réalisés

J'ai utilisé Copilot comme aide pour mettre en place certains tests. Je les ai ensuite repris pour comprendre ce qu'ils vérifient et je peux expliquer les scénarios présents.

## Petit rappel avant la soutenance

- Vérifier que le backend démarre et que l'API répond.
- Ouvrir la page d'accueil dans le navigateur et préparer une fiche logement.
- Ouvrir VS Code sur le dossier `front/` et préparer les fichiers dans l'ordre de la présentation.
- Vérifier que `npm run test` passe.
- Relancer `npm run test:coverage` si un chiffre de couverture doit être annoncé.
- Vérifier le rendu mobile, les animations du Collapse et la console.
- Garder le PowerPoint comme repère visuel : le masquer pendant les démonstrations du site et du code.
