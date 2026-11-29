# Planifiez le développement du site de votre client

[Page du scénario sur OpenClassrooms](https://openclassrooms.com/fr/paths/902/projects/1156/587-scenario)

## Scénario

Vous êtes développeur front-end au sein de l’agence Webgencia.

Votre client Qwenta souhaite faire développer un “Menu Maker” : un site permettant aux restaurateurs d’afficher et de mettre en page leurs menus facilement, en quelques clics.

Soufiane, le Product Owner du projet est en congé maladie. Il vous a chargé, exceptionnellement, de préparer et planifier ce projet. Il prendra le relai pour présenter votre travail au client.

Il vous a envoyé la [maquette du site](https://www.figma.com/file/Q6NEUPqwz1U3HFaCaVoF7N/Desktop?node-id=0%3A6) et ses [spécifications fonctionnelles](https://course.oc-static.com/projects/D%C3%A9veloppeur+Web/IW_P7+solution+technique+Menu+Maker+Qwenta/Menu+Maker+by+Qwenta+%E2%80%93+Spe%CC%81cifications+fonctionnelles.pdf).

Et il vous a préparé un brief :

> Hello,
>
> Merci de prendre ce projet en mon absence.
> Tu vas voir, la gestion de projet est intéressante et importante aussi pour les devs, même s’il n’y a pas de code !
> Voici les documents que tu devras réaliser :
>
> 1) Le document de spécifications techniques du Menu Maker afin d'expliquer toute la stratégie (hébergement, sécurité...)
>
> Je te mets un modèle en pièce jointe. 15 pages max suffiront mais n’oublie pas d’expliquer tes choix.
>
> 2) Un tableau Kanban finalisé, réalisé sur un outil du type Notion
>
> Je te mets en pièce jointe une carte des besoins et attentes des utilisateurs. Les cartes Notion dans ce tableau sont des User Stories (US) (le "quoi" du point de vue utilisateur).
> Le Kanban que je veux que tu réalises, lui, doit contenir des tâches techniques (le "comment" du point de vue dev).
> Il faut donc prendre chaque US et la découper.
> Par exemple, l'US "En tant qu'utilisateur, je veux créer un compte" se transforme en plusieurs tâches dans ton Kanban :
> - Front-end : Création du formulaire d'inscription (HTML/CSS/Validation).
> - Back-end : Création de la route API POST /register et hashage du mot de passe.
> - Back-end : Configuration de la base de données pour stocker les utilisateurs.
> Ton Kanban sera donc bien plus fourni (environ 20 à 30 tâches) que ma liste initiale.
>
> Chaque carte devra donc comporter :
>
> - plusieurs sous-tâches ;
> - une attribution à une personne (soit développeur front-end soit développeur back-end) ;
> - une estimation de la complexité en story points ;
> - une description claire des critères de succès (quand est-ce que la tâche est « terminée » ?) ;
> - une rubrique « Spécifications techniques » (quels outils, quelle librairie, quel endpoint API…).
>
> Tu devras aussi répertorier toutes les tâches du projet dans ton Kanban selon 4 catégories : à faire, en cours, à tester et terminé.
>
> Merci et bonne journée, Soufiane.

**Pièces jointes :**

- [Cartes des besoins et attentes utilisateurs](https://notion.so/openclassrooms/abd02d8dda9d44409e15699da62719f0?v=07313c40e99d4e7fb07f0a8eb3291f6d)
- [Modèle spécifications techniques](https://course.oc-static.com/projects/D%C3%A9veloppeur+Web/Qwenta_DW%2BIW%2BTL/DW/Webgencia+-+Mode%CC%80le+spe%CC%81cifications+techniques+.odt)

Ce nouveau projet nécessite beaucoup de recherches pour s’assurer d'un travail de bonne qualité et aligné sur les dernières technologies !

Vous décidez donc, en parallèle de votre travail, de développer un système de veille.

La veille technologique est essentielle dans le métier. Elle permet de découvrir de nouvelles technologies pour enrichir votre travail.
Ces technologies sont ensuite utilisées pour répondre aux exigences techniques (livrable de document des spécifications techniques).
Ces spécifications techniques, une fois rédigées, servent à découper le projet en tâches spécifiques pour structurer le travail et suivre l'avancement du projet (livrable du tableau Kanban).

Sur l’outil Feedly ou Inoreader ou un autre outil de votre choix, vous organisez votre veille selon deux axes de curation :

- Un premier axe qui se concentre sur les notions associées au projet du "Menu Maker". Par exemple SQL / No SQL ou encore React.Il vous aidera à réaliser votre document de spécifications techniques.
- Un deuxième axe, plus général, sur le développement web : frameworks et bibliothèques populaires, accessibilité web et meilleures pratiques de sécurité en ligne.

Vous réunissez 5 à 10 sources d’informations pour chacun des ces 2 axes.
Elles doivent provenir de plusieurs supports (blogs, articles, réseaux sociaux, chaînes YouTube, podcasts…).

## Quelques jours plus tard

Soufiane est de retour de congé. Vous avez une réunion avec lui pour lui présenter votre travail, avant qu’il ait une présentation avec le client.
Soufiane vous a laissé une structure des diapositives avec ses notes dans un [support de présentation](https://course.oc-static.com/projects/D%C3%A9veloppeur+Web/Qwenta_DW%2BIW%2BTL/DW/Pre%CC%81sentation+Soufiane.pptx).
Vous le complétez selon ses indications, en 20 diapositives maximum.

Vous avez maintenant toutes les clés en main pour mener à bien votre projet !

## Étapes

### Étape 1 : Prenez en main les documents à votre disposition

La première étape est d’explorer les documents présents dans le scénario : la maquette, les spécifications fonctionnelles, les cartes des besoins et attentes des utilisateurs sur Notion, le modèle de spécifications techniques et le template de présentation à Soufiane.

**Recommandations :**

- Visualisez les maquettes Figma en mode prototype (en cliquant sur le triangle en haut à droite de l’écran) afin de bien comprendre les différents enchaînements des écrans.
- Vous pouvez aussi rester sur le mode maquettes, si vous souhaitez avoir une vue d'ensemble de tous les écrans.
- Vous pouvez essayer d'expliquer à quelqu'un qui ne connaît pas le projet l'idée du projet de Qwenta, pour vous assurer que vous avez bien compris le but de l’outil.

**Points de vigilance :**

- N'hésitez pas à dupliquer les user stories et la maquette : cela vous permettra de les commenter si vous vous posez des questions.
- Commencez à réfléchir au lien entre tous les documents.

**Ressources :**

- Dans le cours “Créez une maquette pour le développement web”, le chapitre [Prenez en main Figma](https://openclassrooms.com/fr/courses/7342806-creez-une-maquette-pour-le-developpement-web/7458079-prenez-en-main-figma) vous rappellera les commandes de base de Figma.

### Étape 2 : Mettez en place un système de veille

De manière générale, la veille technique est une tâche importante dans la vie d’un développeur, qu’il mène en se tenant informé des avancées technologiques, des nouvelles tendances, et parfois même en suivant la progression de ses concurrents.

Les résultats de la veille nous aident à trouver les solutions aux spécifications techniques.

Les sources doivent donc être en lien avec le projet.

**Avant de démarrer cette étape, vous devez avoir :**

- une partie de vos spécifications techniques et de votre Kanban.

**Une fois cette étape réalisée, vous aurez :**

- un outil de veille technique configuré.
- rempli les colonnes "Solution", "Description de la solution", "Justification" du document de spécifications techniques.

**Recommandations :**

C'est le moment de vous pencher sur les outils techniques qui pourraient faciliter le développement du site.

- Avant même de vous lancer dans des recherches, vous pouvez lister des outils/librairies que vous avez déjà vus qui pourraient être utiles pour le site.
- Vous pouvez ensuite commencer par chercher le plus largement possible.
- Puis il vous faudra ensuite restreindre vos choix.

**Ressources :**

- Le cours [Mettez en place un système de veille informationnelle](https://openclassrooms.com/fr/courses/4805776-mettez-en-place-un-systeme-de-veille-informationnelle)

### Étape 3 : Définissez les besoins techniques

Le document de solution technique est en partie un listing des différents plugins et librairies nécessaires à la création du projet.

En face de chacune des fonctionnalités que vous avez identifiées, à vous de notifier la solution que vous avez trouvée grâce à votre veille et votre expertise.

**Avant de démarrer cette étape, vous devez avoir :**

- une compréhension suffisamment claire du produit qui est attendu pour MenuMaker by Qwenta.

**Recommandations :**

Ici, vous allez devoir identifier les challenges techniques du projet.

Voici quelques étapes que vous pouvez suivre pour identifier les grandes lignes de la solution technique :

- Penchez-vous sur les besoins et contraintes en les listant en vrac pour le produit.
- Structurez vos idées en tentant de les regrouper par thématiques, et en éliminant les doublons.
- Pour chaque besoin, commencez à réfléchir à des solutions techniques identifiées.
- Vous pouvez séparer les différents aspects du développement d'une application front-end :
  - UI
  - modèle de données
  - gestion des données entre les différentes parties de l'application.
- Vous pouvez réaliser des diagrammes ou schémas afin de faciliter la compréhension de la solution à construire, notamment sur la structure de votre donnée.

**Points de vigilance :**

Même si vous êtes développeur front-end, il est primordial de vous poser quelques questions d'ordre plus général :

- Ce projet nécessite-t-il un développeur back-end ?
- Des API vont-elles être nécessaires ?

**Ressources :**

- Le chapitre [Concevez l'architecture du programme](https://openclassrooms.com/fr/courses/4192086-gerez-votre-projet-informatique-facilement/4192391-etape-2-concevez-larchitecture-du-programme) du cours Gérez votre projet informatique facilement peut vous être utile.
- Le cours sur le [Domain Driven Design](https://openclassrooms.com/fr/courses/5647281-appliquez-le-principe-du-domain-driven-design-a-votre-application) pourra vous aider à structurer vos données.

### Étape 4 : Réfléchissez à votre Kanban

Le Kanban est votre plan d'action quotidien. Il traduit les choix stratégiques des spécifications techniques en tâches concrètes et réalisables par les développeurs.

**Recommandations :**

Il est demandé ici d'utiliser Notion mais vous pouvez utiliser des outils tels que Jira, ou Trello, qui sont utilisés en entreprise également. Faites une structure claire selon les instructions de Soufiane : colonnes, détails, points...

**Ressources :**

- Le chapitre [Utilisez la méthode Kanban](https://openclassrooms.com/fr/courses/4507926-initiez-vous-a-la-gestion-de-projet-agile/7378760-utilisez-la-methode-kanban) du cours Initiez-vous à la gestion de projet agile.
- Le cours [Devenez développeur agile](https://openclassrooms.com/fr/courses/7693926-devenez-developpeur-agile) vous sera utile dès à présent et également pour l’étape suivante.
- Les modes d’emploi de 3 des outils de gestion de projet recommandés :
  - [Notion](https://debugbar.com/fr/comment-utiliser-notion/#:~:text=Mise%20en%20place%20de%20Notion,via%20son%20compte%20Google%2FGmail.)
  - [Trello](https://journaldunet.fr/web-tech/guide-de-l-entreprise-digitale/1443884-trello-synchronise-tableau-kanban-et-calendrier/)
  - [Jira](https://twybee.com/blog/jira-software-debutant-guide-complet/)

### Étape 5 : Découpez les tâches du Kanban

C'est ici que tout se concrétise. Vous transformez chaque User Story en tâches techniques précises, estimées et attribuées. Un bon découpage évite les blocages pendant le développement.

**Avant de démarrer cette étape, vous devez avoir :**

- le document de spécifications techniques finalisé (ou suffisamment avancé),
- la structure de votre Kanban en place (colonnes et premiers tickets créés).

**Une fois cette étape réalisée, vous aurez :**

- les différentes tâches à réaliser pour pouvoir coder le projet Menu Maker by Qwenta.
- une estimation des différentes tâches en fonction de la taille, selon la méthode que vous choisissez.

**Recommandations :**

- Focalisez-vous dans un premier temps sur les user stories qui sont dans la priorité P1. Vous pouvez ensuite vous pencher sur les user stories des priorités inférieures (P2 et P3).
- Créez systématiquement une description et une partie "Spécifications techniques" dans le résumé de votre ticket. Cela vous permettra de détailler les challenges techniques de chaque tâche.
- Vous pouvez mettre en lien les tâches les unes avec les autres.

**Points de vigilance :**

- Même les développeurs expérimentés ont parfois du mal à estimer la difficulté/complexité d'une tâche. Ce qui est important ici est davantage la logique détaillée que le chiffrement final.
- Attention à être le plus précis possible. Par exemple, une tâche "Créer un menu" ne serait pas suffisamment précise, et ne serait donc pas une tâche réalisable.

**Ressources :**

- Le chapitre [Utilisez la méthode Kanban](https://openclassrooms.com/fr/courses/4507926-initiez-vous-a-la-gestion-de-projet-agile/7378760-utilisez-la-methode-kanban) du cours Initiez-vous à la gestion de projet agile.
- L’article [Comment découper son projet](https://reussirsesprojets.com/methode-du-cuistot/).
- Le chapitre [Estimez la complexité d'un projet](https://openclassrooms.com/fr/courses/4507926-initiez-vous-a-la-gestion-de-projet-agile/7378756-estimez-la-complexite-dun-projet) du cours Initiez-vous à la gestion de projet agile.
- Le chapitre du cours Pilotez vos projets de développement en mode Agile pour calculer les story points : [Définissez et planifiez efficacement votre Sprint](https://openclassrooms.com/fr/courses/8708511-pilotez-vos-projets-de-developpement-en-mode-agile/8748581-definissez-et-planifiez-efficacement-votre-sprint)

### Étape 6 : Préparez la présentation finale pour Soufiane

La dernière étape de votre projet est arrivée. Vous allez maintenant préparer les supports de présentation pour Soufiane.

Il s'agit ici d'agréger les présentations des différents livrables dans un support de présentation final.

**Avant de démarrer cette étape, vous devez avoir :**

- l'ensemble des livrables.

**Une fois cette étape réalisée, vous aurez :**

- des notes pour votre soutenance.
- le template de présentation à Soufiane complété

**Points de vigilance :**

Attention à ne pas mettre trop d'éléments sur les slides, veillez à bien rester synthétique.

**Ressources :**

- Le chapitre [Donnez une présentation en entreprise](https://openclassrooms.com/fr/courses/4577696-prenez-la-parole-en-public/7412740-donnez-une-presentation-en-entreprise) du cours Prenez la parole en public.
