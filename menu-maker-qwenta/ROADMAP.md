# ROADMAP — Menu Maker by Qwenta (projet OpenClassrooms 9)

> Cette feuille de route suit les six étapes du [scénario OpenClassrooms](scenario.md). Les cases restent à cocher après vérification du travail.
>
> **Cadre du projet :** c’est un exercice de préparation et de planification, pas de développement du site. Les recherches servent à proposer et justifier des choix technologiques ; le Kanban organise les tâches du développement futur, qui ne sont pas à réaliser dans ce projet.
>
> **Statuts :** À faire · En cours · À vérifier · Terminé

## Livrables attendus

- [ ] **Spécifications techniques** du Menu Maker : stratégie technique, choix expliqués, 15 pages maximum.
- [x] Créer le brouillon de travail en Markdown : [brouillon des spécifications techniques](brouillon-specifications-techniques.md), à compléter puis à reporter dans le modèle fourni.
- [ ] **Tableau Kanban** : environ 20 à 30 tâches techniques, classées dans les colonnes « À faire », « En cours », « À tester » et « Terminé ». Les 30 cartes sont déjà renseignées comme première version du backlog ; leur validation finale dépend de l’avancement des spécifications techniques.
- [ ] **Système de veille** : deux axes de curation avec 5 à 10 sources chacun, provenant de plusieurs types de supports.
- [ ] **Présentation finale** : compléter le support de Soufiane, 20 diapositives maximum.
- [ ] Vérifier dans [Livrables et soutenance](https://openclassrooms.com/fr/paths/902/projects/1156/588-livrables-et-soutenance) le format demandé pour chaque rendu.

## 0. Prendre connaissance du projet

- [x] Lire le [scénario](scenario.md) et repérer les six étapes.
- [ ] Parcourir les [user stories](user-stories/) et les spécifications fonctionnelles.
- [ ] Explorer la maquette Figma en mode prototype et en mode maquette.
- [ ] Ouvrir le modèle de spécifications techniques et le support de présentation de Soufiane.
- [ ] Regarder la vidéo [Questions-réponses sur le projet](https://vimeo.com/1033790511/6c6d84efaa?share=copy).
- [ ] Lire la section [IA et développement](https://openclassrooms.com/fr/paths/902/projects/1156/18653-ia-et-developpement) et noter ses consignes pour le journal si tu utilises l’IA.
- [ ] Relever les questions qui restent à clarifier.

**Critère de validation :** les besoins, les documents fournis et les livrables demandés sont repérés. Les choix techniques ne sont pas encore présentés comme décidés.

## 1. Prendre en main les documents à disposition

- [ ] Comprendre les enchaînements d’écrans de la maquette.
- [ ] Relier les user stories, les spécifications fonctionnelles, le modèle technique et la présentation.
- [ ] Noter les questions de compréhension à vérifier.
- [ ] Relever les premiers besoins techniques et les solutions possibles, sans arrêter les choix.
- [x] Esquisser quelques tâches techniques à partir des user stories P1 pour amorcer le Kanban.

**Ressource indiquée dans le scénario :** [Prenez en main Figma](https://openclassrooms.com/fr/courses/7342806-creez-une-maquette-pour-le-developpement-web/7458079-prenez-en-main-figma).

**Critère de validation :** le but du Menu Maker et les documents disponibles peuvent être expliqués simplement ; une première ébauche des besoins techniques et quelques tâches Kanban sont prêtes à être approfondies.

## 2. Mettre en place un système de veille

**Prérequis indiqué dans le scénario :** avoir commencé les spécifications techniques et le Kanban. Les premières pistes et tâches sont donc amorcées à l’étape 1, puis la veille aide à les vérifier et à les affiner.

**Réalisé**

- [x] Créer dans Feedly les dossiers « Menu Maker — technologies » et « Développement web », correspondant aux deux axes de la consigne.
- [x] Ajouter cinq sources par axe : React Blog, Next.js Blog, PostgreSQL News, Prisma Blog et MongoDB Blog pour « Menu Maker — technologies » ; W3C Blog, MDN Blog, web.dev Blog, PortSwigger Blog et la chaîne YouTube Chrome for Developers pour « Développement web ».

**À faire**

- [ ] Consulter les contenus et retenir 5 à 10 sources pertinentes par axe, en veillant à la diversité des supports.
- [ ] Consigner les observations utiles dans [veille.md](veille.md).
- [ ] Mettre à jour les spécifications techniques à partir de la veille, en étayant les colonnes « Solution », « Description de la solution » et « Justification ».

**Suivi des sources :** voir [veille.md](veille.md).

**Ressource indiquée dans le scénario :** [Mettez en place un système de veille informationnelle](https://openclassrooms.com/fr/courses/4805776-mettez-en-place-un-systeme-de-veille-informationnelle).

**Critère de validation :** les deux axes sont renseignés et les informations retenues peuvent éclairer les spécifications techniques.

## 3. Définir les besoins techniques

- [ ] Identifier les besoins et contraintes du produit à partir des documents fournis.
- [ ] Regrouper les besoins par thèmes et repérer les doublons.
- [ ] Associer une solution technique envisagée à chaque fonctionnalité identifiée.
- [ ] Examiner les aspects d’interface, de modèle de données et d’échanges entre parties de l’application.
- [ ] Vérifier si le projet nécessite un back-end ou des API.
- [ ] Rédiger et justifier les choix dans le modèle de spécifications techniques.

**Ressources indiquées dans le scénario :** [Gérez votre projet informatique facilement](https://openclassrooms.com/fr/courses/4192086-gerez-votre-projet-informatique-facilement) et [Appliquez le principe du Domain-Driven Design](https://openclassrooms.com/fr/courses/5647281-appliquez-le-principe-du-domain-driven-design-a-votre-application).

**Critère de validation :** les besoins identifiés sont reliés aux solutions proposées dans les spécifications techniques.

## 4. Réfléchir au Kanban

- [x] Choisir l’outil de gestion de projet : Trello.
- [x] Créer les colonnes « À faire », « En cours », « À tester » et « Terminé ».
- [x] Préparer les cartes et les champs qui seront nécessaires au découpage technique.

**Ressources indiquées dans le scénario :** [Utilisez la méthode Kanban](https://openclassrooms.com/fr/courses/4507926-initiez-vous-a-la-gestion-de-projet-agile/7378760-utilisez-la-methode-kanban) et [Devenez développeur agile](https://openclassrooms.com/fr/courses/7693926-devenez-developpeur-agile).

**Critère de validation :** la structure du tableau correspond aux catégories demandées et permet d’ajouter les détails demandés par Soufiane.

## 5. Découper les tâches du Kanban

- [x] Découper chaque user story en tâches techniques précises.
- [x] Ajouter plusieurs sous-tâches à chaque carte.
- [x] Attribuer chaque carte à un développeur front-end ou back-end.
- [x] Estimer la complexité en story points.
- [x] Décrire les critères de succès et la rubrique « Spécifications techniques ».
- [x] Vérifier le nombre de tâches : le tableau Trello contient 30 cartes.

**Conseils de priorisation du scénario :** commencer par les user stories P1, puis examiner P2 et P3 ; relier les cartes lorsqu’elles dépendent les unes des autres. Ces recommandations guident le découpage sans bloquer la clôture du backlog.

**Ressources indiquées dans le scénario :** [Utilisez la méthode Kanban](https://openclassrooms.com/fr/courses/4507926-initiez-vous-a-la-gestion-de-projet-agile/7378760-utilisez-la-methode-kanban), [Estimez la complexité d’un projet](https://openclassrooms.com/fr/courses/4507926-initiez-vous-a-la-gestion-de-projet-agile/7378756-estimez-la-complexite-dun-projet) et [Définissez et planifiez efficacement votre Sprint](https://openclassrooms.com/fr/courses/8708511-pilotez-vos-projets-de-developpement-en-mode-agile/8748581-definissez-et-planifiez-efficacement-votre-sprint).

**Critère de validation :** les tâches sont précises, estimées, attribuées et leur état est indiqué dans le Kanban.

**État :** le découpage initial des 30 cartes est rédigé. Selon le scénario, cette étape nécessite des spécifications techniques finalisées ou suffisamment avancées ; il restera donc à valider et ajuster les cartes après les recherches et les choix techniques.

## 6. Préparer la présentation finale pour Soufiane

- [ ] Vérifier que les livrables sont suffisamment avancés pour être présentés.
- [ ] Compléter le support fourni par Soufiane.
- [ ] Préparer les notes de soutenance.
- [ ] Limiter la présentation à 20 diapositives maximum.
- [ ] Vérifier les consignes de la page « Livrables et soutenance ».

**Ressource indiquée dans le scénario :** [Donnez une présentation en entreprise](https://openclassrooms.com/fr/courses/4577696-prenez-la-parole-en-public/7412740-donnez-une-presentation-en-entreprise).

**Critère de validation :** le support est complété, synthétique et respecte la limite de diapositives.

## État du projet

- **Étape actuelle :** préparer les livrables de planification : spécifications techniques et veille technologique. Il s’agit de rechercher et justifier des solutions envisagées, pas de les installer ni de coder le site.
- **Dernière étape terminée :** étape 4 — structure du Kanban et création du tableau.
- **Avancement Kanban :** les 30 cartes constituent une première version du backlog et restent dans « À faire », conformément au tutoriel du mentor. Elles représentent le travail hypothétique des développeurs après le Projet 9 ; elles ne sont pas des tâches de développement à réaliser dans le cadre de ce projet.
- **À reprendre après les choix techniques :** valider les rubriques techniques des cartes et considérer alors le découpage Kanban finalisé.
- **Prochaine action :** choisir un besoin prioritaire dans les user stories et les spécifications fonctionnelles, puis l’analyser pas à pas dans le brouillon Markdown. Faire la veille et proposer/justifier les solutions avant de reporter les choix dans le modèle fourni ; ajuster ensuite les rubriques techniques des cartes si nécessaire. Aucun développement n’est attendu.
- **Point à vérifier :** visibilité publique du tableau Trello, à confirmer.

## Règle de mise à jour

Après une séance, mettre à jour uniquement les cases réellement vérifiées. Ajouter un bref résumé dans [JOURNAL.md](JOURNAL.md). Les conseils tirés des cours restent à confirmer après lecture et ne remplacent pas les consignes du projet.
