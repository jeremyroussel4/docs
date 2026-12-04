# Veille technique — Menu Maker by Qwenta

## But

Garder une trace courte des sources qui nous aident à choisir et justifier les solutions dans les spécifications techniques. Une piste notée ici n’est pas encore une décision.

## Ce que demande le scénario

- Suivre deux axes : les technologies du projet et le développement web.
- Retenir 5 à 10 sources pour chaque axe et varier les types de supports.
- Utiliser la veille pour remplir « Solution », « Description de la solution » et « Justification » dans les spécifications techniques.
- Fournir un PDF de captures d’écran du système Feedly.

## Sources suivies dans Feedly

Une source suivie est une publication ou un flux Feedly. Les pages et articles précis consultés sont notés plus bas; ils ne sont pas recomptés comme de nouveaux flux.
**À vérifier :** cette liste recense six sources par axe, tandis que le [journal](JOURNAL.md) indique que cinq sources par axe ont été ajoutées lors de la configuration initiale de Feedly. Vérifier l’inventaire réel des flux avant de présenter les six comme tous abonnés.

### Axe 1 — Technologies associées au projet

Exemples : React, Vue.js, SQL / NoSQL.

| Source suivie | Support | Lien | Sujet suivi |
|---|---|---|---|
| React Blog | Blog | [react.dev/blog](https://react.dev/blog) | React et son actualité |
| Next.js Blog | Blog | [nextjs.org/blog](https://nextjs.org/blog) | Next.js |
| PostgreSQL news | Actualités | [postgresql.org/about/news](https://www.postgresql.org/about/news/) | PostgreSQL / SQL |
| Prisma Blog | Blog | [prisma.io/blog](https://www.prisma.io/blog) | Prisma et accès aux données |
| MongoDB Blog | Blog | [mongodb.com/company/blog](https://www.mongodb.com/company/blog) | MongoDB / NoSQL |
| Grafikart.fr | Tutoriels et actualités | [grafikart.fr](https://grafikart.fr/) | Développement web, contenus en français |

**Progression :** 6 sources suivies — dans la fourchette de 5 à 10 demandée.

### Axe 2 — Développement web

Exemples : bibliothèques et frameworks, accessibilité, sécurité.

| Source suivie | Support | Lien | Sujet suivi |
|---|---|---|---|
| W3C — Blog | Blog | [w3.org/blog](https://www.w3.org/blog/) | Standards et accessibilité web |
| MDN Blog | Blog | [developer.mozilla.org/en-US/blog](https://developer.mozilla.org/en-US/blog/) | Développement web et plateforme web |
| web.dev — Blog | Blog | [web.dev/blog](https://web.dev/blog) | Bonnes pratiques web |
| PortSwigger Blog | Blog | [portswigger.net/blog](https://portswigger.net/blog) | Sécurité web |
| Chrome for Developers | Blog | [developer.chrome.com/blog](https://developer.chrome.com/blog) | Navigateurs et outils web |
| Alsacréations — Actualités | Actualités | [alsacreations.com](https://www.alsacreations.com/home/) | Développement web et accessibilité, en français |

**Progression :** 6 sources suivies — dans la fourchette de 5 à 10 demandée.

## Sources consultées et résultats utiles

Pour chaque source consultée, noter l’idée utile et sa limite. Cela permet de ne pas confondre une information vérifiée avec une conclusion générale.

| Date | Besoin ou question | Référence | Résultat utile | Limite / conclusion permise |
|---|---|---|---|---|
| 04/12/2026 | React — état de l’interface | [S01] | React fournit des Hooks intégrés, dont `useState` et `useReducer`, pour gérer l’état dans les composants. | Présente les possibilités de React; ne prouve pas qu’il est préférable à Vue.js ou au JavaScript/DOM. |
| 04/12/2026 | React — valeurs saisies | [S02] | `useState` peut mémoriser une valeur saisie et déclencher la mise à jour de l’interface. | Informe sur une interaction; ne couvre ni l’enregistrement des données ni le choix du framework. |
| 04/12/2026 | React — logique d’état plus complexe | [S03] | `useReducer` regroupe la logique de mise à jour d’un état dans une fonction. | À étudier seulement si les règles du formulaire ou du menu le justifient. |
| 04/12/2026 | React — référence vers un champ | [S04] | `useRef` permet de référencer un élément du DOM, par exemple un champ. | Peut servir au focus; ne rend pas à lui seul une modale accessible. |
| 04/12/2026 | Formulaire React | [S05] | Bibliothèque séparée de React qui propose un Hook pour gérer les champs et la validation d’un formulaire. | Option à comparer à un formulaire géré avec React seul; ce n’est pas un Hook intégré à React. |
| 04/12/2026 | Liste de plats répétée | [S06] | La bibliothèque propose `useFieldArray` pour gérer des champs ajoutés ou retirés dynamiquement. | Peut correspondre à une liste de plats; ne justifie pas à elle seule le choix de React face à Vue.js. |
| 04/12/2026 | Technologies front-end utilisées | [S07] | Dans l’enquête Stack Overflow 2026, parmi les répondants ayant fait du développement approfondi sur des technologies web dans l’année : React 41,5 %, Vue.js 17,2 %, Angular 16 %, Svelte 7,8 %. Next.js est à 20,6 %. | Enquête déclarative auprès des répondants, pas mesure de la part de tous les sites web. Indice de diffusion, pas critère suffisant pour choisir. Next.js est à traiter à part, car c’est un framework fondé sur React. |
| 04/12/2026 | Panorama des frameworks front-end JavaScript | [S08] | State of JavaScript 2025 compare les frameworks front-end comme React, Vue.js, Angular et Svelte, et suit l’usage, l’intérêt et la satisfaction. | Enquête auprès de la communauté JavaScript; elle décrit les réponses des participants, pas tous les projets web ni le meilleur choix pour Menu Maker. |
| 04/12/2026 | React et frameworks d’application | [S09] | La documentation React recommande de démarrer une nouvelle application avec un framework et cite notamment Next.js et React Router. | Recommandation générale de l’équipe React; il faut encore vérifier si ces fonctions répondent au périmètre et aux contraintes de Menu Maker. |
| 04/12/2026 | Vue.js pour une application | [S10] | La documentation Vue distingue Options API et Composition API; elle recommande Composition API avec composants monofichiers pour les applications complètes. | Informe sur une manière d’organiser un projet Vue, pas sur sa supériorité face aux autres options. |
| 04/12/2026 | Angular | [S11] | La documentation officielle présente Angular comme un framework web comprenant notamment composants et outils intégrés. | Présentation du produit par son éditeur; il reste à vérifier si son périmètre convient à ce projet. |
| 04/12/2026 | Manipuler le DOM sans framework | [S12] | MDN montre comment écouter des événements et créer, ajouter ou supprimer des éléments HTML avec les API du DOM. | Prouve que l’approche sans framework peut réaliser ces interactions; ne mesure pas l’effort nécessaire pour garder l’interface et les données synchronisées. |
| 04/12/2026 | Réagir aux saisies et changements d’interface avec React | [S13] | React décrit l’interface selon l’état d’un composant et la met à jour en réponse aux actions; la page oppose cette approche à des manipulations impératives du DOM. | Étaye une manière de gérer les interactions; ne compare pas le coût global avec Vue.js. |
| 04/12/2026 | Afficher des collections avec React | [S14] | React montre comment produire des éléments d’interface depuis un tableau avec `map()` et filtrer les données avec `filter()`. | Utile pour les catégories, plats et menus; l’affichage ne fournit pas à lui seul une persistance. |
| 04/12/2026 | Ajouter, modifier et supprimer des tableaux d’état React | [S15] | La documentation montre les opérations sur des tableaux d’état avec des mises à jour immuables, notamment `map()` et `filter()`. | Éclaire la logique d’une liste modifiable; ne traite pas la sauvegarde côté serveur. |
| 04/12/2026 | Lier les champs de formulaire avec Vue.js | [S16] | La directive `v-model` synchronise l’état JavaScript avec les champs de formulaire usuels. | Simplifie le câblage des champs; ne définit pas les règles métier, la validation complète ni l’accessibilité d’une modale. |
| 04/12/2026 | Afficher des collections avec Vue.js | [S17] | La directive `v-for` affiche une collection à partir d’un tableau. | Utile pour les listes de catégories, plats et menus; la documentation ne compare pas Vue à React et ne couvre pas la persistance. |
| 04/12/2026 | État partagé avec Vue.js | [S18] | La documentation Vue recommande Pinia pour les nouvelles applications qui ont besoin d’un état partagé entre plusieurs vues; des mécanismes plus simples peuvent suffire pour une petite application. | Pinia gère l’état de l’application côté client; il ne remplace ni une API ni la sauvegarde persistante dans une base de données. |
| 04/12/2026 | Navigation dans une application Vue | [S19] | Vue Router est le routeur officiellement pris en charge par Vue et recommandé pour la plupart des SPA. | Gère la navigation côté interface; ne met pas en place l’authentification serveur ni la persistance des menus. |
| 04/12/2026 | Échanges entre l’interface et un serveur | [S20] | L’API Fetch permet au JavaScript du navigateur d’envoyer des requêtes HTTP et de lire les réponses du serveur, notamment en JSON. | Fetch est un mécanisme de communication; il ne crée ni l’API, ni ses règles d’accès, ni la base de données. |
| 04/12/2026 | Exécuter JavaScript côté serveur | [S21] | Node.js est un environnement d’exécution JavaScript côté serveur; la documentation explique qu’il permet aux développeurs JavaScript front-end d’écrire aussi du code serveur. | Node.js est un environnement d’exécution, pas un framework d’API ni une base de données. |
| 04/12/2026 | Créer des routes d’API avec Express | [S22] | Le guide Express montre comment déclarer des routes qui reçoivent des requêtes et renvoient des réponses depuis une application Node.js. | Exemple minimal d’apprentissage; ne suffit pas à définir l’architecture, l’authentification ou la sécurité de production. |
| 04/12/2026 | Relier des données entre tables | [S23] | PostgreSQL montre comment les clés étrangères maintiennent l’intégrité des relations entre tables. | Étaye le choix d’un modèle relationnel si les liens compte, menu, catégorie et plat sont confirmés; ne constitue pas un schéma complet du projet. |
| 04/12/2026 | Accéder à PostgreSQL depuis une application JavaScript | [S24] | Le guide Prisma présente la création d’un projet Node.js avec PostgreSQL et l’exécution de requêtes avec Prisma ORM. | Montre une intégration possible; ne prouve pas que Prisma soit nécessaire ni préférable aux requêtes SQL directes. |
| 04/12/2026 | Construire une application complète avec Vue.js | [S25] | La documentation Nuxt présente un framework Vue pour créer des applications web complètes, avec des routes de serveur et d’API dans le dossier `server/`. | Option plus intégrée que Vue SPA + API séparée; ajoute l’apprentissage et les choix propres à Nuxt. À comparer au périmètre et aux connaissances visées. |
| 04/12/2026 | Comprendre les bases du back-end avant de choisir une stack | [S38] | Le cours présente les notions communes aux langages back-end : logique, données, fichiers, erreurs et lecture de code, à l’aide de pseudo-code. | Ressource de formation généraliste, sans comparaison de technologies ni réponse au besoin d’architecture de Menu Maker. |
| 04/12/2026 | Relier les besoins de Menu Maker à un cours back-end concret | [S39] | Le cours Node.js/Express/MongoDB couvre routes, API REST, opérations CRUD, authentification et téléversement d’images. Ces thèmes recoupent la sauvegarde des menus, les comptes et les photos si celles-ci sont confirmées. | Le cours utilise MongoDB; cela ne justifie pas de le choisir pour le projet. Il ne compare pas Express à Nuxt, NestJS ou un service géré et ne prouve pas qu’une solution soit la meilleure en production. |
| 04/12/2026 | Évaluer l’apprentissage de NestJS | [S40] | Le cours présente Node.js, npm, l’architecture NestJS, la création de routes et les premières notions de sécurisation d’API. Il demande déjà des bases en TypeScript et API REST. | Le plan du cours indique les sujets abordés, pas le niveau réel requis pour Menu Maker ni un avantage par rapport à Express. Garder TypeScript et les concepts de NestJS dans le coût d’apprentissage à comparer. |
| 04/12/2026 | Repérer d’autres stacks back-end dans le catalogue OpenClassrooms | [S41] | Le cours de découverte cite Java, Python et .NET C#, avec un aperçu du marché junior français, des cultures d’équipe et du quotidien de développement. | C’est une ressource d’orientation de 30 minutes, pas une comparaison technique appliquée au projet Menu Maker. |
| 04/12/2026 | Examiner Java et Spring Boot pour une API | [S42] | Le cours back-end Java couvre MVC, Spring Boot, Spring Data JPA, une API REST et la connexion de pages web fournies. | Il demande déjà des bases en Java, POO et Maven. Il montre une piste réalisable avec Java, pas un avantage par rapport à Node.js pour ce projet. |
| 04/12/2026 | Examiner Python, Django et Django REST Framework | [S43] | Le cours présente l’organisation d’une application Django, son ORM et la création/documentation d’une API REST avec Django REST Framework. | Il suppose des bases en Python, POO et HTTP. Le programme ne compare pas Django à Express, Nuxt ou NestJS. |
| 04/12/2026 | Examiner .NET C# et ASP.NET Core | [S44] | Le cours couvre MVC, ASP.NET Core, Entity Framework Core, une API REST et le raccordement à un front-end fourni. | Il demande des bases en C# et POO. Il indique le contenu de formation, sans démontrer une meilleure adéquation à Menu Maker. |
| 04/12/2026 | Examiner PHP et Symfony pour une API REST | [S45] | Le cours Symfony aborde API REST, CRUD, validation, authentification JWT, documentation et API Platform. | Le cours, mis à jour en janvier 2025, est de niveau difficile et demande un cours Symfony préalable. Cela représente une nouvelle stack PHP à apprendre. |
| 04/12/2026 | Vérifier si OpenClassrooms enseigne Node.js avec PostgreSQL | [S46] | Le cours configure l’environnement avec Node.js, npm, Docker et PostgreSQL; il propose notamment de déployer PostgreSQL avec Docker et de lancer une application Node.js. | Le programme ne mentionne pas Express et ne montre pas à lui seul comment une API Express échange avec PostgreSQL. Il complète le cours Express + MongoDB [S39], sans constituer un cours sur la combinaison Express + PostgreSQL. |
| 04/12/2026 | Trouver un appui OpenClassrooms pour la modélisation et le SQL relationnels | [S47] | Le cours aborde la modélisation relationnelle, les clés primaires et étrangères, les associations, les jointures et des requêtes SQL. | Le cours est générique SQL et utilise SQLiteStudio; il ne se concentre pas sur PostgreSQL ni sur l’accès à une base depuis Express. |
| 04/12/2026 | Définir une cible d’accessibilité | [S48] | WCAG 2.2 fournit des critères pour rendre le contenu perceptible, utilisable, compréhensible et robuste. | Une cible AA doit guider la conception et les tests; cette référence ne prouve pas une conformité du produit ni une certification. |
| 04/12/2026 | Sécuriser une API Express en production | [S49] | Express recommande notamment HTTPS, des en-têtes de sécurité, des cookies sûrs, une protection contre les tentatives répétées et des dépendances maintenues. | Ces mesures constituent une base; elles ne remplacent pas la conception de l’authentification, des autorisations et de l’hébergement. |
| 04/12/2026 | Concevoir l’authentification | [S50] | OWASP décrit des pratiques de vérification, de gestion des erreurs, de limitation des tentatives et de protection des sessions. | Le guide est général et ne choisit ni fournisseur d’e-mail ni durée d’expiration pour le lien de connexion du projet. |
| 04/12/2026 | Encadrer l’envoi des photos | [S51] | OWASP recommande de limiter les formats et tailles, de contrôler le contenu côté serveur, de générer des noms de stockage sûrs et de restreindre les envois aux utilisateurs autorisés. | Les formats, la taille maximale et le lieu de stockage dépendent des besoins photo encore à confirmer. |
| 04/12/2026 | Prévoir les sauvegardes de la base | [S52] | La documentation PostgreSQL décrit plusieurs méthodes de sauvegarde et de restauration; la restauration doit être testée. | Elle ne fixe pas les objectifs de reprise, la fréquence ni la durée de conservation propres au projet. |
| 04/12/2026 | Réduire les risques liés à Node.js | [S53] | Le guide Node.js recense des pratiques de sécurité pour les applications et leurs dépendances. | Ces recommandations ne déterminent pas le fournisseur d’hébergement, la supervision ni les responsabilités de maintenance du projet. |

## À reporter dans les spécifications techniques

**Décision front-end : Vue.js 3 est retenu pour Menu Maker**, après examen des 16 user stories P1 à P3 et comparaison avec React. JavaScript/DOM reste une approche de référence, mais n’est pas retenue comme solution principale. Angular et Svelte apparaissent dans les enquêtes de popularité; ils ne sont pas étudiés davantage, car le besoin est de trancher entre React et Vue.js.

| Besoin du projet | Pistes comparées | Solution proposée | Justification et sources | État |
|---|---|---|---|---|
| Construire l’interface interactive de l’ensemble des besoins web (16 user stories P1 à P3) | React, Vue.js | Vue.js 3 | Les besoins récurrents sont les formulaires, les listes modifiables et l’aperçu réactif. `v-model`, `v-for`, Vue Router et Pinia couvrent ces motifs dans l’écosystème Vue [S16][S17][S18][S19]. React peut également répondre à tous ces besoins [S13][S14][S15], mais aucune fonctionnalité du projet n’exige un avantage propre à React. Vue est retenu pour l’adéquation directe de son modèle déclaratif aux interactions dominantes du produit, sans prétendre qu’il soit globalement supérieur. | Choix front-end retenu |

### Comparaison des besoins front-end

La décision porte sur les **16 user stories** recensées, et pas seulement sur les quatre cas comparés en détail dans le [comparatif Excel](outputs/01a23b5b-a0e4-7803-997c-f3ba3ac64d51/Comparatif_front-end_Menu_Maker.xlsx) : **F03 Catégorie de plat**, **F04 Création de plat**, **F05 Style de menu** et **F08 Menus précédents**. Le reste du périmètre a aussi été vérifié dans les cartes :

- **Pages et navigation :** landing, tarifs, mentions légales, dashboard et lien de commande d’impression.
- **Compte :** connexion, déconnexion et modification des informations utilisateur.
- **Création et gestion des menus :** catégories, plats, menus précédents et branding du restaurateur.
- **Personnalisation et diffusion :** style du menu, export PDF, Deliveroo et partage Instagram.

Les quatre exemples ci-dessous illustrent les interactions les plus riches; les autres besoins sont des pages de contenu, des formulaires ou des actions qui ne changent pas le choix entre React et Vue.js.

| Besoin | JavaScript + DOM (approche de référence, sans framework) | React | Vue.js |
|---|---|---|---|
| F03 — Créer et sélectionner des catégories | Faisable avec les API DOM, mais la création des éléments et la synchronisation de la sélection sont à écrire explicitement [S12]. | L’état du composant et le rendu de collections permettent de refléter les changements de catégorie [S13][S14]. | `v-for` affiche les catégories et `v-model` peut relier la sélection à l’état [S16][S17]. |
| F04 — Saisir plusieurs plats et leurs champs | Faisable; les événements, les éléments répétés et leur mise à jour restent à relier explicitement [S12]. | Les champs peuvent réagir à l’état, et les tableaux d’état peuvent être ajoutés ou mis à jour [S13][S15]. | `v-model` relie les champs à l’état; `v-for` permet de répéter les formulaires de plats [S16][S17]. |
| F05 — Voir le menu et actualiser son style | Faisable en mettant à jour le DOM à chaque changement; il faut maintenir soi-même la cohérence entre choix et aperçu [S12]. | L’interface peut être décrite à partir de l’état et réagir aux saisies [S13]. | Les liaisons de données et la réactivité permettent de refléter les choix dans l’aperçu [S16]. |
| F08 — Lister, modifier et supprimer des menus précédents | Faisable, mais la liste DOM et les données doivent être actualisées ensemble [S12]. | Les listes issues de tableaux et leurs mises à jour immuables conviennent à l’affichage et aux changements de la liste [S14][S15]. | `v-for` affiche la liste; les changements de l’état réactif peuvent la refléter [S17]. |

**Décision : Vue.js 3 est retenu pour le front-end de Menu Maker.** Les fonctions P1 à P3 reposent surtout sur des interfaces réactives pilotées par des données : formulaire de connexion, saisie de plats, listes de catégories et de menus, aperçu et personnalisation. `v-model` et `v-for` correspondent directement à ces motifs; Vue Router et Pinia sont disponibles pour la navigation et l’état partagé si l’application en a besoin [S16][S17][S18][S19]. React peut aussi les réaliser avec son état et le rendu de listes [S13][S14][S15], mais le projet ne présente pas de besoin qui impose React. Le choix de Vue est donc un choix d’adéquation au modèle d’interaction dominant, pas une affirmation de supériorité générale.

**Limites de la comparaison :** les sources décrivent les mécanismes des éditeurs ou de MDN; elles ne mesurent pas le temps de développement et ne départagent pas objectivement les deux frameworks. L’authentification, la persistance, l’API, l’upload des photos, la génération du PDF, l’accessibilité des modales et les intégrations Deliveroo/Instagram doivent être étudiés comme des solutions distinctes. Ils ne changent pas le choix du framework front-end.

### Compléments pour le tableau I des spécifications

| Besoin | Proposition front-end et limites | Sources |
|---|---|---|
| Créer et consulter un menu | Composants Vue et état réactif; Router/Pinia seulement si navigation ou état partagé le nécessitent. La sauvegarde persistante exige une API. | [S18][S19][S20] |
| Créer des plats | `v-model` relie les champs et `v-for` affiche la liste. Une photo peut être transmise avec `FormData`; validation et stockage restent à définir côté API. | [S16][S17][S33] |
| Gérer les catégories | `v-for` affiche les catégories et `v-model` relie la sélection; le nombre, l’ajout et la modification restent à confirmer avec le PO. | [S16][S17] |
| Personnaliser le menu | L’état réactif pilote les choix de couleur et de typographie ainsi que l’aperçu. Le logo nécessite un flux de fichier séparé; formats et portée restent à préciser. | [S16][S32][S33] |
| Diffuser et imprimer | `html2pdf.js` est une piste de génération PDF côté client; sauts de page et longs menus sont à tester. L’API Meta vise les comptes professionnels et ne prend pas en charge les Stories; impression et parcours Deliveroo restent à préciser. | [S34][S35] |
| Gérer les comptes | Vue affiche le formulaire, mais l’authentification, les sessions et la persistance relèvent du service/API, pas du framework front-end. | [S16][S20] |
| Compatibilité | Conserver le périmètre du PDF (Chrome, Safari et Firefox sur ordinateur) et vérifier les parcours dans les navigateurs ciblés; Vue seul ne remplace pas ces tests. | Besoin du PDF fonctionnel |
| Accessibilité | Prévoir des contrôles HTML sémantiques et utilisables au clavier; une boîte de dialogue doit gérer correctement le focus et sa fermeture. Tester au clavier et avec un lecteur d’écran. | [S36][S37] |

Ces propositions décrivent une manière de construire l’interface Vue, sans figer les règles métier, les API ni les choix back-end.

### Relier Vue.js au back-end

La page Coddy Vue ouverte pour le projet présente d’abord l’état de la Composition API, les formulaires, les listes, les composants et les composables, puis Vue Router et Pinia pour les applications à plusieurs vues. Cela forme le côté interface du projet; cela ne choisit pas à lui seul le serveur ou la base de données.

Pour Menu Maker, les parcours de connexion, la création et la consultation des menus précédents supposent que les données soient associées à un compte et enregistrées au-delà de l’état temporaire d’une page. L’interface Vue peut envoyer des requêtes HTTP à une API, puis le serveur vérifie les demandes, applique les règles et lit ou modifie la base [S20]. Pinia peut partager l’état nécessaire entre les vues, mais ne remplace pas l’enregistrement serveur [S18].

| Statut | Assemblage possible | Intérêt pour le projet | Limite à vérifier |
|---|---|---|---|
| Retenu — front-end et API séparés | Vue 3, API Node.js + Express; PostgreSQL; Prisma en option | Sépare l’interface, l’API et les données; réutilise JavaScript. Les relations comptes, menus, catégories et plats peuvent être modélisées en SQL [S21][S22][S23][S24]. Vue Router ou Pinia ne seront ajoutés que si le besoin le justifie. | Il faut apprendre et organiser deux parties de l’application ainsi que leurs échanges HTTP. |
| Alternative non retenue — application Vue avec Nuxt | Nuxt pour l’interface et ses routes serveur/API; PostgreSQL; Prisma en option | Garde Vue et peut réunir pages et endpoints de serveur dans un même projet [S25]. | Ajoute Nuxt et son fonctionnement serveur à apprendre; la séparation front/API est la piste retenue pour le projet. |

**Décision validée par l’utilisateur le 04/12/2026 :** l’option A est retenue pour Menu Maker : **Vue.js 3 + API REST Node.js/Express + PostgreSQL**. Le produit est limité à un site commun de création et de gestion de menus, avec publication en ligne ou impression. Chaque compte gère ses menus; aucun rôle d’équipe ni partage entre restaurants n’est nécessaire. PostgreSQL relie simplement comptes, menus, catégories et plats [S20][S21][S22][S23][S28]. Prisma reste facultatif [S24]. Nuxt, Supabase et NestJS ne sont pas retenus.

**Règle de périmètre :** la publication se fait par lien public ou export/impression. Les actions Deliveroo et Instagram restent des liens ou exports simples, sans intégration API. Les images déjà prévues dans les user stories peuvent être stockées avec le service de fichiers managé de l’hébergeur; aucun système de stockage ni de partage avancé n’est ajouté.

### Comparaison et justification du choix back-end

Le sondage Stack Overflow 2026 mesure les technologies déclarées par les répondants (n = 10 281) comme utilisées dans leur travail de développement au cours de l’année précédente. Il classe Node.js à 46,4 %, Express à 15,6 %, NestJS à 5,8 % et Nuxt.js à 4,4 % parmi les technologies web recensées [S26]. Ces chiffres ne sont pas des parts de marché des sites en production. Ils mélangent aussi plusieurs catégories : Node.js est un environnement d’exécution JavaScript côté serveur, Express et NestJS sont des frameworks de serveur, tandis que Nuxt est un framework Vue pouvant inclure du code serveur [S21][S28][S29][S30]. L’enquête State of JavaScript 2025 décrit Express comme le framework back-end le plus utilisé de son enquête, avec NestJS en progression [S27]. Hors de l’écosystème JavaScript, ASP.NET Core (19,9 %) et FastAPI (18,5 %) apparaissent aussi avant Express dans la même enquête; ils impliqueraient d’explorer respectivement l’écosystème .NET ou Python [S26].

| Piste | Usage observé | Intérêt pour Menu Maker et l’apprentissage | Limite / statut |
|---|---|---|---|
| Node.js + Express | Express reste le framework serveur JavaScript le plus utilisé dans l’enquête State of JavaScript; le sondage Stack Overflow 2026 le situe à 15,6 % des répondants [S26][S27]. | Permet de comprendre séparément les routes de l’API, les requêtes du front Vue et le traitement serveur, en restant en JavaScript [S21][S28]. Le cours OpenClassrooms propose un exemple qui couvre API REST, CRUD, authentification et fichiers [S39], thèmes proches des besoins probables. | Express fournit le routage et les middlewares, mais il faudra choisir et assembler les outils pour l’authentification, la validation et la base. Le cours utilise MongoDB, pas PostgreSQL [S39]. **Solution retenue**; la combinaison Express + PostgreSQL devra être apprise à partir de ressources complémentaires [S46][S47]. |
| Nuxt (Vue avec routes serveur) | 4,4 % des répondants au sondage Stack Overflow 2026 ont déclaré utiliser Nuxt.js [S26]. | Garde l’écosystème Vue et permet de créer des routes d’API dans `server/api` [S30]. Peut regrouper interface et endpoints serveur dans un projet. | Ajoute les conventions serveur et l’architecture Nuxt à apprendre. **Alternative cohérente à comparer** si l’intégration Vue prime sur la séparation pédagogique. |
| NestJS | 5,8 % des répondants au sondage Stack Overflow 2026 ont déclaré l’utiliser; State of JavaScript indique une progression de Nest [S26][S27]. | Fournit une organisation plus guidée autour de contrôleurs, services et modules; le cours OpenClassrooms présente l’architecture, les routes et la sécurisation d’une API [S29][S40]. | Le cours demande déjà des bases en TypeScript et API REST [S40]. La structure apporte davantage de notions à apprendre. **À garder en comparaison secondaire**, sauf si l’objectif devient d’étudier une architecture serveur plus structurée. |
| Supabase (service back-end géré) | Le sondage Stack Overflow 2026 le recense comme technologie de base de données (7,7 % des répondants) et de cloud (6,9 %); ces rubriques mesurent des usages différents [S26]. | Son guide Vue combine PostgreSQL, authentification et stockage de fichiers, fonctionnalités proches des comptes et des photos éventuellement confirmées [S31]. | Ce n’est pas un framework serveur comparable à Express/Nuxt : une partie de l’infrastructure est gérée par le service. Il faut étudier les règles d’accès et la sécurité des données utilisateur. **Option de simplification**, mais elle enseigne moins la construction d’une API complète. |

**Repère de formation OpenClassrooms :** le cours généraliste [S38] peut servir à revoir les bases sans choisir de langage. Pour appliquer ces notions au projet, [S39] est le plus directement aligné sur les besoins potentiels d’API, de comptes et de fichiers; [S40] donne un aperçu d’une alternative plus structurée avec NestJS. Ces cours éclairent les contenus à apprendre et les fonctionnalités couvertes. Ils ne constituent pas une comparaison indépendante de qualité ou d’usage professionnel, et le cours Express ne tranche pas le choix MongoDB/PostgreSQL.

**Autres stacks repérées dans le catalogue OpenClassrooms :** ces cours donnent des pistes de formation pour créer une API, mais ils ne suffisent pas à comparer objectivement la qualité des frameworks ni leur adéquation au projet. Ils impliquent aussi d’apprendre un autre langage que JavaScript.

| Stack et cours | Contenu annoncé | Prérequis signalés | Intérêt / limite pour la comparaison |
|---|---|---|---|
| Java + Spring Boot [S42] | Création d’une API REST et raccordement à des pages web. | Bases en Java. | Parcours pertinent pour apprendre une API REST, mais il faut déjà connaître Java et étudier un nouvel écosystème. |
| Python + Django REST Framework [S43] | Création et sécurisation d’une API. | Bases en Python. | Aborde explicitement la sécurité de l’API; suppose des bases en Python, qui reste à apprendre pour ce projet. |
| C# + ASP.NET Core [S44] | Création d’une API REST et raccordement à un front-end fourni. | Bases en C#. | Le raccordement au front est abordé, mais le cours s’appuie sur un front-end fourni et sur des bases en C#. |
| PHP + Symfony [S45] | API REST, opérations CRUD, validation et authentification. | Cours avancé; expérience préalable de Symfony demandée. | Couvre plusieurs besoins serveur, mais son prérequis Symfony le rend moins adapté comme première piste d’apprentissage si cette expérience manque. |

Le cours d’orientation d’OpenClassrooms compare aussi Java, Python et .NET C# [S41]. Ces quatre stacks restent un panorama d’alternatives; leur présence dans le catalogue ne justifie pas de les ajouter automatiquement à la comparaison finale, qui doit rester centrée sur les objectifs d’apprentissage et les besoins confirmés de Menu Maker.

**Réponse à la question Express + PostgreSQL :** parmi les cours consultés, je n’ai pas trouvé de cours qui associe explicitement les deux. OpenClassrooms enseigne Express avec MongoDB [S39], et enseigne séparément l’environnement Node.js + PostgreSQL avec Docker [S46]. Le cours SQL peut aider à comprendre les relations et les requêtes [S47], mais n’est pas spécifique à PostgreSQL. Il est donc possible d’étudier ces deux briques ensemble à partir de ressources distinctes, sans prétendre qu’OpenClassrooms propose un tutoriel complet sur cette combinaison.

**Justification de PostgreSQL :** comptes, menus, catégories et plats comportent des liens qui se prêtent à un modèle relationnel; les clés étrangères permettent de préserver l’intégrité de ces relations [S23]. Le SQL relationnel est également couvert par des ressources de formation, même si elles ne constituent pas un cours complet sur Express + PostgreSQL [S46][S47]. La popularité observée dans l’enquête Stack Overflow 2026 (57,9 % des répondants) est un indice de diffusion, pas la raison principale du choix [S26]. Le fournisseur d’hébergement et l’ORM restent indépendants de ce choix; Prisma n’est pas obligatoire [S24].

**Décision de stack retenue :** **Vue.js 3 + API REST Node.js/Express + PostgreSQL**. Ce choix répond aux besoins de formulaires, de listes interactives, de comptes et de menus persistants; il réutilise JavaScript pour le front-end et le serveur, sépare l’interface de la logique métier et s’appuie sur un modèle relationnel pour les données liées [S16][S17][S20][S21][S22][S23][S28]. La décision est fondée sur l’adéquation au projet et à l’objectif d’apprentissage, pas uniquement sur les statistiques d’usage [S26][S27]. Nuxt, Supabase et NestJS restent des alternatives non retenues dans cette proposition.

**Organisation de l’API — proposition :** Express n’impose pas MVC. Pour garder le projet lisible, on peut séparer les routes, les contrôleurs HTTP, les services contenant les règles métier et la couche d’accès à PostgreSQL; l’API renvoie des réponses JSON au front-end. Cette organisation en couches reste une proposition de conception, non une exigence du scénario [S22][S28].

**Limite de la formation :** le cours OpenClassrooms le plus proche couvre Express avec MongoDB [S39], tandis que Node.js et PostgreSQL sont abordés séparément [S46][S47]. Cela ne change pas la décision du projet : les sources consultées étayent les briques, mais il faudra apprendre leur assemblage Express + PostgreSQL à partir de références complémentaires.

## Comment nous en servir

1. Partir d’un besoin des spécifications fonctionnelles, d’une user story ou de la maquette.
2. Comparer un petit nombre de pistes de la même catégorie pour ce besoin.
3. Ajouter la source à la bibliographie avec le prochain numéro libre, puis noter ici ce qu’elle montre et ses limites.
4. Après discussion, reporter la proposition et les références correspondantes dans les spécifications techniques.

Ce fichier est un carnet de suivi. Les livrables demandés restent les spécifications techniques, le Kanban, les captures Feedly et la présentation à Soufiane.

## Bibliographie — index des sources

Les numéros restent stables. Dans les spécifications techniques, on peut citer une référence sous la forme `[S07]`; la notice complète reste ici.

| Réf. | Organisation / titre | Type | Lien | Consultée le |
|---|---|---|---|---|
| S01 | React — Built-in React Hooks | Documentation officielle | [react.dev/reference/react/hooks](https://react.dev/reference/react/hooks) | 04/12/2026 |
| S02 | React — useState | Documentation officielle | [react.dev/reference/react/useState](https://react.dev/reference/react/useState) | 04/12/2026 |
| S03 | React — useReducer | Documentation officielle | [react.dev/reference/react/useReducer](https://react.dev/reference/react/useReducer) | 04/12/2026 |
| S04 | React — useRef | Documentation officielle | [react.dev/reference/react/useRef](https://react.dev/reference/react/useRef) | 04/12/2026 |
| S05 | React Hook Form — useForm | Documentation officielle de la bibliothèque | [react-hook-form.com/docs/useform](https://react-hook-form.com/docs/useform) | 04/12/2026 |
| S06 | React Hook Form — API (useFieldArray) | Documentation officielle de la bibliothèque | [react-hook-form.com/docs](https://react-hook-form.com/docs) | 04/12/2026 |
| S07 | Stack Overflow — Developer Survey 2026, Web frameworks and technologies | Enquête développeurs et données | [survey.stackoverflow.co/2026/technology/data](https://survey.stackoverflow.co/2026/technology/data) | 04/12/2026 |
| S08 | State of JavaScript 2025 — Front-end Frameworks | Enquête développeurs | [2025.stateofjs.com/en-US/libraries/front-end-frameworks](https://2025.stateofjs.com/en-US/libraries/front-end-frameworks/) | 04/12/2026 |
| S09 | React — Creating a React App | Documentation officielle | [react.dev/learn/creating-a-react-app](https://react.dev/learn/creating-a-react-app) | 04/12/2026 |
| S10 | Vue.js — Introduction | Documentation officielle | [vuejs.org/guide/introduction](https://vuejs.org/guide/introduction) | 04/12/2026 |
| S11 | Angular — What is Angular? | Documentation officielle | [angular.dev/overview](https://angular.dev/overview) | 04/12/2026 |
| S12 | MDN — DOM scripting introduction | Documentation de référence | [developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/DOM_scripting](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/DOM_scripting) | 04/12/2026 |
| S13 | React — Reacting to Input with State | Documentation officielle | [react.dev/learn/reacting-to-input-with-state](https://react.dev/learn/reacting-to-input-with-state) | 04/12/2026 |
| S14 | React — Rendering Lists | Documentation officielle | [react.dev/learn/rendering-lists](https://react.dev/learn/rendering-lists) | 04/12/2026 |
| S15 | React — Updating Arrays in State | Documentation officielle | [react.dev/learn/updating-arrays-in-state](https://react.dev/learn/updating-arrays-in-state) | 04/12/2026 |
| S16 | Vue.js — Form Input Bindings | Documentation officielle | [vuejs.org/guide/essentials/forms](https://vuejs.org/guide/essentials/forms) | 04/12/2026 |
| S17 | Vue.js — List Rendering | Documentation officielle | [vuejs.org/guide/essentials/list](https://vuejs.org/guide/essentials/list) | 04/12/2026 |
| S18 | Vue.js — State Management | Documentation officielle | [vuejs.org/guide/scaling-up/state-management](https://vuejs.org/guide/scaling-up/state-management.html) | 04/12/2026 |
| S19 | Vue.js — Routing | Documentation officielle | [vuejs.org/guide/scaling-up/routing](https://vuejs.org/guide/scaling-up/routing.html) | 04/12/2026 |
| S20 | MDN — Using the Fetch API | Documentation de référence | [developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) | 04/12/2026 |
| S21 | Node.js — Introduction to Node.js | Documentation officielle | [nodejs.org/learn/getting-started/introduction-to-nodejs](https://nodejs.org/learn/getting-started/introduction-to-nodejs) | 04/12/2026 |
| S22 | Express — Hello world example | Documentation officielle | [expressjs.com/en/starter/hello-world](https://expressjs.com/en/starter/hello-world/) | 04/12/2026 |
| S23 | PostgreSQL — Foreign Keys | Documentation officielle | [postgresql.org/docs/current/tutorial-fk](https://www.postgresql.org/docs/current/tutorial-fk.html) | 04/12/2026 |
| S24 | Prisma ORM — PostgreSQL quickstart | Documentation officielle | [prisma.io/docs/prisma-orm/quickstart/postgresql](https://www.prisma.io/docs/prisma-orm/quickstart/postgresql) | 04/12/2026 |
| S25 | Nuxt — Introduction | Documentation officielle du projet | [github.com/nuxt/nuxt/docs/1.getting-started/01.introduction](https://github.com/nuxt/nuxt/blob/main/docs/1.getting-started/01.introduction.md) | 04/12/2026 |
| S26 | Stack Overflow — Developer Survey 2026, technologies web et bases de données | Enquête développeurs et données | [survey.stackoverflow.co/2026/technology/data](https://survey.stackoverflow.co/2026/technology/data) | 04/12/2026 |
| S27 | State of JavaScript 2025 — Back-end Frameworks | Enquête développeurs | [2025.stateofjs.com/en-US/libraries/back-end-frameworks](https://2025.stateofjs.com/en-US/libraries/back-end-frameworks/) | 04/12/2026 |
| S28 | Express — Using middleware et routing | Documentation officielle | [expressjs.com/en/guide/using-middleware](https://expressjs.com/en/guide/using-middleware/) | 04/12/2026 |
| S29 | NestJS — First steps | Documentation officielle | [docs.nestjs.com/first-steps](https://docs.nestjs.com/first-steps) | 04/12/2026 |
| S30 | Nuxt — Server directory | Documentation officielle | [nuxt.com/docs/4.x/directory-structure/server](https://nuxt.com/docs/4.x/directory-structure/server) | 04/12/2026 |
| S31 | Supabase — Vue quickstart | Documentation officielle | [supabase.com/docs/guides/getting-started/quickstarts/vue](https://supabase.com/docs/guides/getting-started/quickstarts/vue) | 04/12/2026 |
| S32 | Vue.js — Class and Style Bindings | Documentation officielle | [vuejs.org/guide/essentials/class-and-style](https://vuejs.org/guide/essentials/class-and-style.html) | 04/12/2026 |
| S33 | MDN — Using FormData Objects | Documentation de référence | [developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest_API/Using_FormData_Objects](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest_API/Using_FormData_Objects) | 04/12/2026 |
| S34 | html2pdf.js — README | Documentation du projet | [github.com/eKoopmans/html2pdf.js](https://github.com/eKoopmans/html2pdf.js/blob/main/README.md) | 04/12/2026 |
| S35 | Meta — Instagram Content Publishing | Documentation officielle | [developers.facebook.com/docs/instagram-platform/content-publishing](https://developers.facebook.com/docs/instagram-platform/content-publishing/) | 04/12/2026 |
| S36 | MDN — The dialog element | Documentation de référence | [developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog) | 04/12/2026 |
| S37 | MDN — Keyboard accessible | Documentation de référence | [developer.mozilla.org/en-US/docs/Web/Accessibility/Guides/Understanding_WCAG/Keyboard](https://developer.mozilla.org/en-US/docs/Web/Accessibility/Guides/Understanding_WCAG/Keyboard) | 04/12/2026 |
| S38 | OpenClassrooms — Apprenez les fondamentaux de la programmation back-end | Cours en libre accès | [openclassrooms.com/fr/courses/9137901-apprenez-les-fondamentaux-de-la-programmation-back-end](https://openclassrooms.com/fr/courses/9137901-apprenez-les-fondamentaux-de-la-programmation-back-end) | 04/12/2026 |
| S39 | OpenClassrooms — Passez au Full Stack avec Node.js, Express et MongoDB | Cours en libre accès | [openclassrooms.com/fr/courses/6390246-passez-au-full-stack-avec-node-js-express-et-mongodb](https://openclassrooms.com/fr/courses/6390246-passez-au-full-stack-avec-node-js-express-et-mongodb) | 04/12/2026 |
| S40 | OpenClassrooms — Construisez un backend avec Node.js et NestJS | Cours en libre accès | [openclassrooms.com/fr/courses/8972111-construisez-un-backend-avec-node-js-et-nestjs](https://openclassrooms.com/fr/courses/8972111-construisez-un-backend-avec-node-js-et-nestjs) | 04/12/2026 |
| S41 | OpenClassrooms — Découvrez les stacks de développement back-end | Cours en libre accès | [openclassrooms.com/fr/courses/9154291-decouvrez-les-stacks-de-developpement-back-end](https://openclassrooms.com/fr/courses/9154291-decouvrez-les-stacks-de-developpement-back-end) | 04/12/2026 |
| S42 | OpenClassrooms — Écrivez du code back-end en Java | Cours en libre accès | [openclassrooms.com/fr/courses/9162046-ecrivez-du-code-back-end-en-java](https://openclassrooms.com/fr/courses/9162046-ecrivez-du-code-back-end-en-java) | 04/12/2026 |
| S43 | OpenClassrooms — Écrivez du code back-end en Python | Cours en libre accès | [openclassrooms.com/fr/courses/9162066-ecrivez-du-code-back-end-en-python](https://openclassrooms.com/fr/courses/9162066-ecrivez-du-code-back-end-en-python) | 04/12/2026 |
| S44 | OpenClassrooms — Écrivez du code back-end en .NET C# | Cours en libre accès | [openclassrooms.com/fr/courses/9162086-ecrivez-du-code-back-end-en-net-c](https://openclassrooms.com/fr/courses/9162086-ecrivez-du-code-back-end-en-net-c) | 04/12/2026 |
| S45 | OpenClassrooms — Construisez une API REST avec Symfony | Cours en libre accès | [openclassrooms.com/fr/courses/7709361-construisez-une-api-rest-avec-symfony](https://openclassrooms.com/fr/courses/7709361-construisez-une-api-rest-avec-symfony) | 04/12/2026 |
| S46 | OpenClassrooms — Configurez votre environnement de développement | Cours en libre accès | [openclassrooms.com/fr/courses/9167686-configurez-votre-environnement-de-developpement](https://openclassrooms.com/fr/courses/9167686-configurez-votre-environnement-de-developpement) | 04/12/2026 |
| S47 | OpenClassrooms — Requêtez une base de données avec SQL | Cours en libre accès | [openclassrooms.com/fr/courses/7818671-requetez-une-base-de-donnees-avec-sql](https://openclassrooms.com/fr/courses/7818671-requetez-une-base-de-donnees-avec-sql) | 04/12/2026 |
| S48 | W3C — Web Content Accessibility Guidelines (WCAG) 2.2 | Norme officielle | [w3.org/TR/WCAG22](https://www.w3.org/TR/WCAG22/) | 04/12/2026 |
| S49 | Express — Production Best Practices: Security | Documentation officielle | [expressjs.com/en/advanced/best-practice-security](https://expressjs.com/en/advanced/best-practice-security/) | 04/12/2026 |
| S50 | OWASP — Authentication Cheat Sheet | Guide de sécurité | [cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) | 04/12/2026 |
| S51 | OWASP — File Upload Cheat Sheet | Guide de sécurité | [cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) | 04/12/2026 |
| S52 | PostgreSQL — Backup and Restore | Documentation officielle | [postgresql.org/docs/current/backup.html](https://www.postgresql.org/docs/current/backup.html) | 04/12/2026 |
| S53 | Node.js — Security Best Practices | Documentation officielle | [nodejs.org/en/learn/getting-started/security-best-practices](https://nodejs.org/en/learn/getting-started/security-best-practices) | 04/12/2026 |
