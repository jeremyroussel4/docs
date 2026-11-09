# ROADMAP --- Projet Kasa (OpenClassrooms, projet 8)

> Objectif : avancer progressivement, vérifier chaque étape et garder le
> contrôle du code.
>
> **Statuts :** `À faire` · `En cours` · `À vérifier` · `Terminé`
>
> Ne marque une tâche comme terminée qu'après avoir vérifié le résultat.

## 0. Préparation et compréhension

-   [x] Lire l'énoncé complet du projet et les coding guidelines.
-   [x] Parcourir les maquettes Figma et le prototype ; repérer les
    pages, composants, états et animations.
-   [x] Vérifier la structure du dossier `kasa` et déterminer si Vite a
    déjà été initialisé.
-   [x] Vérifier que `consigne.md`, `AGENTS.md` et
    `.github/copilot-instructions.md` sont à la racine / aux
    emplacements attendus.
-   [x] Noter les questions à poser au mentor.

**Critères de validation** - Je peux expliquer les principales
fonctionnalités demandées. - Je sais si le projet Vite existe déjà et je
ne relance pas l'initialisation à l'aveugle.

## 1. Initialiser l'application avec Vite

-   [x] Vérifier le dossier courant et son contenu avant d'exécuter une
    commande.
-   [x] Initialiser React avec Vite si ce n'est pas déjà fait.
-   [x] Installer les dépendances avec `npm install` lorsque
    `package.json` existe.
-   [x] Lancer l'application avec `npm run dev`.
-   [x] Ouvrir l'adresse locale indiquée dans le terminal et vérifier
    que la page s'affiche.
-   [x] Examiner le code généré et identifier `src/`, `main.jsx`,
    `App.jsx` et `index.html`.
-   [x] Initialiser Git et vérifier les fichiers ignorés.
-   [x] Créer un premier commit lorsque le projet fonctionne.

**Critères de validation** - L'application Vite/React démarre sans
erreur bloquante. - La structure du projet est comprise. - Le dépôt Git
est initialisé et l'état de départ est sauvegardé.

## 2. Installer React Router et créer la structure des pages

-   [x] Installer React Router conformément à la documentation et aux
    contraintes du projet.
-   [x] Créer un composant dédié au routage.
-   [x] Identifier et créer les pages nécessaires : accueil, détail d'un
    logement et erreur.
-   [x] Mettre en place le header, le footer et le layout commun.
-   [x] Définir les routes de l'application.
-   [x] Prévoir la gestion des URL qui ne correspondent à aucune route.
-   [x] Vérifier les liens et la navigation dans le navigateur.

**Critères de validation** - Chaque route prévue s'affiche. - Les
éléments communs restent cohérents entre les pages. - Une URL inconnue
mène à la page d'erreur.

## 3. Créer la page d'accueil et afficher les logements

-   [x] Étudier les données renvoyées par l'API.
-   [x] Comprendre comment démarrer le backend fourni, à partir de son
    README et des coding guidelines.
-   [x] Vérifier que `http://localhost:8080/api/properties` renvoie les
    données attendues.
-   [x] Mettre en place la récupération des données depuis le front-end.
-   [x] Gérer les états nécessaires, notamment le chargement et les
    erreurs si pertinent.
-   [x] Créer le composant `Banner`.
-   [x] Créer le composant `Card`.
-   [x] Afficher les cartes à partir des données de l'API.
-   [x] Vérifier que les listes utilisent des clés React adaptées.
-   [x] Comparer la page d'accueil aux maquettes Figma.

**Critères de validation** - Les logements sont récupérés et affichés
depuis l'API locale. - Les cartes n'entraînent pas d'avertissement React
lié aux clés. - La page respecte la maquette aux tailles d'écran
pertinentes.

## 4. Créer le composant Collapse

-   [x] Repérer le comportement et l'animation attendus dans le
    prototype Figma.
-   [x] Créer un composant réutilisable.
-   [x] Faire en sorte qu'il soit fermé par défaut.
-   [x] Implémenter l'ouverture et la fermeture au clic.
-   [x] Ajouter les animations CSS attendues.
-   [x] Vérifier le comportement au clavier et les attributs
    d'accessibilité pertinents.

**Critères de validation** - Le Collapse commence fermé. - Un clic
l'ouvre ; un autre clic le ferme. - L'animation et le rendu sont
conformes au prototype.

## 5. Créer la galerie / le diaporama

-   [x] Étudier la maquette et le prototype de la galerie.
-   [x] Créer un composant réutilisable pour les photos d'un logement.
-   [x] Afficher la photo correspondant à l'état courant.
-   [x] Implémenter les boutons précédent et suivant.
-   [x] Vérifier la navigation circulaire : précédent depuis la première
    photo affiche la dernière, et suivant depuis la dernière affiche la
    première.
-   [x] Masquer les commandes de navigation lorsqu'il n'y a qu'une seule
    photo.
-   [x] Respecter la hauteur de galerie prévue ; centrer et recadrer les
    images.
-   [x] Vérifier les indicateurs de position selon les consignes et la
    maquette.

**Critères de validation** - La galerie fonctionne à ses deux extrémités
sans erreur. - Le cas d'une seule photo est correctement géré. - Le
rendu respecte la maquette.

## 6. Créer la page de détail d'un logement

-   [x] Récupérer les informations du logement à partir de son
    identifiant et de l'API.
-   [x] Afficher les informations prévues dans la maquette.
-   [x] Intégrer la galerie.
-   [x] Réutiliser le composant Collapse pour les sections concernées.
-   [x] Relier les cartes de la page d'accueil à la page de détail
    correspondante.
-   [x] Gérer le cas d'un identifiant de logement invalide et rediriger
    vers la page d'erreur.

**Critères de validation** - Cliquer sur une carte ouvre le bon
logement. - Les informations affichées correspondent aux données de
l'API. - Un identifiant invalide mène à la page d'erreur.

## 7. Finaliser la page d'erreur et la navigation

-   [x] Vérifier le design de la page d'erreur.
-   [x] Tester une URL inconnue.
-   [x] Tester un identifiant de logement inexistant.
-   [x] Vérifier les liens de retour vers l'accueil.
-   [x] Vérifier les comportements de navigation dans les cas limites.

**Critères de validation** - Les erreurs de route et d'identifiant sont
gérées conformément aux consignes. - L'utilisateur peut revenir à
l'accueil.

## 8. Responsive, animations et finitions

-   [x] Comparer les pages aux maquettes Figma.
-   [x] Vérifier les principales tailles d'écran et corriger les
    débordements.
-   [x] Comparer les animations CSS au prototype.
-   [x] Vérifier les états des boutons, Collapse et galerie.
-   [x] Vérifier les erreurs et avertissements dans la console.
-   [x] Vérifier l'accessibilité de base : structure des titres, textes
    alternatifs, focus et commandes utilisables au clavier.
-   [x] Corriger les détails visuels restants.

**Critères de validation** - Le rendu est cohérent avec les maquettes
sur les tailles d'écran pertinentes. - Les interactions et animations
attendues fonctionnent. - Aucune erreur ou alerte importante n'est
laissée sans explication.

**Choix technique** - Sass a été étudié comme ressource complémentaire,
mais n'est pas utilisé dans Kasa car il est facultatif. Le projet
conserve du CSS classique organisé par composant.

## 9. Tests unitaires

-   [x] Lire les consignes de test du projet et choisir les outils
    compatibles avec les dépendances autorisées.
-   [x] Identifier au moins un composant avec état et un composant sans
    état à tester.
-   [x] Écrire des tests pour le rendu et les comportements pertinents.
-   [x] Tester les cas limites importants.
-   [x] Exécuter les tests et corriger les échecs.
-   [x] Vérifier une couverture d'au moins 80 % pour chacun des
    composants testés, conformément à l'énoncé.

**Critères de validation** - Les tests passent. - Un composant avec état
et un composant sans état sont couverts. - Chaque composant testé
atteint au moins 80 % de couverture.

## 10. Vérification finale et livraison

-   [ ] Refaire le parcours principal dans le navigateur.
-   [ ] Vérifier les routes, l'API, les pages d'erreur, la galerie et
    les Collapse.
-   [ ] Vérifier le responsive et les animations.
-   [x] Relancer les tests et contrôler la couverture.
-   [x] Vérifier l'état Git, le dépôt distant et les derniers commits.
-   [ ] Vérifier les consignes de remise du projet sur OpenClassrooms.

**Critères de validation** - Le projet fonctionne, les tests passent et
les exigences de l'énoncé ont été vérifiées. - Le dépôt contient les
changements attendus et l'historique est compréhensible.

------------------------------------------------------------------------

## État actuel du projet

-   **Étape actuelle :** vérification finale dans le navigateur et
    préparation de la livraison.
-   **Dernière étape vérifiée :** tests, couverture à 100 %, lint, build,
    état Git, dépôt distant configuré et derniers commits contrôlés.
-   **Prochaine action :** refaire le parcours principal dans le
    navigateur, puis vérifier les consignes de remise.
-   **Blocages / questions :** aucun blocage identifié.

## Règle de mise à jour

Après chaque séance, mettre à jour uniquement les cases et les notes
réellement vérifiées. Ajouter dans `docs/JOURNAL.md` un bref résumé de
ce qui a été fait, de ce qui a été appris et de la prochaine action. Ne
pas marquer une étape comme terminée sur la seule base d'un code écrit :
vérifier son fonctionnement.
