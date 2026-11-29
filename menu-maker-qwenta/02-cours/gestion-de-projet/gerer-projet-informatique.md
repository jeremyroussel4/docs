# Gérez votre projet informatique facilement — notes de cours

> Fiche de référence organisée chapitre par chapitre à partir du cours OpenClassrooms. Le contenu est reformulé et condensé pour faciliter la recherche et l’utilisation par un assistant de code. Consulter les liens OpenClassrooms pour le cours original, ses vidéos et ses quiz.

- **Cours :** [Gérez votre projet informatique facilement](https://openclassrooms.com/fr/courses/4192086-gerez-votre-projet-informatique-facilement)
- **Domaine :** Gestion de projet
- **Durée annoncée :** 4 heures
- **Prérequis :** aucun

## Objectifs du cours

Le cours vise à apprendre à cadrer un projet, choisir une méthode de gestion adaptée, préparer les spécifications fonctionnelles et techniques, différencier les tests, créer et gérer un backlog et organiser le travail agile avec Scrum.

## Sommaire

### Partie 1 — Comprendre les familles de méthodologies

1. [Cadrez un projet avec un cahier des charges](#1-cadrez-un-projet-avec-un-cahier-des-charges)
2. [Utilisez des méthodologies séquentielles](#2-utilisez-des-méthodologies-séquentielles)
3. [Entrez dans le monde des méthodologies agiles](#3-entrez-dans-le-monde-des-méthodologies-agiles)

### Partie 2 — Appliquer les méthodes séquentielles

4. [Étape 1 : définissez le projet](#4-étape-1--définissez-le-projet)
5. [Étape 2 : concevez l’architecture du programme](#5-étape-2--concevez-larchitecture-du-programme)
6. [Étapes 3 et 4 : développez et testez](#6-étapes-3-et-4--développez-et-testez)

### Partie 3 — Appliquer les méthodes agiles

7. [Découvrez les origines des méthodologies agiles](#7-découvrez-les-origines-des-méthodologies-agiles)
8. [Appliquez Scrum, la méthodologie la plus populaire](#8-appliquez-scrum-la-méthodologie-la-plus-populaire)
9. [Sprintez !](#9-sprintez-)
10. [Allez plus loin](#10-allez-plus-loin)

---

# Partie 1 — Comprendre les familles de méthodologies

## 1. Cadrez un projet avec un cahier des charges

[Ouvrir le chapitre sur OpenClassrooms](https://openclassrooms.com/fr/courses/4192086-gerez-votre-projet-informatique-facilement/4192093-cadrez-un-projet-avec-un-cahier-des-charges)

### À quoi sert le cahier des charges ?

Le cahier des charges formalise les besoins et les attentes du client. Il sert de référence commune entre le client et la personne ou l’équipe qui réalisera le projet. Les échanges permettent de préciser les attentes et d’ajouter des paramètres comme le budget, les contraintes et les délais.

Une fois accepté, il peut servir de base contractuelle aux engagements des deux parties.

### Éléments qu’un cahier des charges peut contenir

Selon la taille et la nature du projet, on peut y retrouver :

- le contexte, l’origine du projet, ses objectifs et ses responsables ;
- les procédures de validation ;
- les besoins fonctionnels, techniques et organisationnels ;
- les contraintes ;
- les prestations et livrables attendus ;
- les règles et le calendrier d’une consultation ou d’un appel d’offres, si cela s’applique.

Le cahier des charges peut inclure les spécifications fonctionnelles et techniques, mais ce n’est pas systématique.

### Pourquoi planifier avant de produire ?

Planifier aide à préciser les fonctionnalités avec le client, à éviter les incompréhensions, à coordonner le travail de l’équipe et à garder le cap pendant la production. Cette préparation améliore la communication, la sérénité de l’équipe et la qualité du résultat.

### À retenir

Le cahier des charges établit le cadre et les attentes. La planification détaille ensuite le travail à accomplir et la manière de le réaliser.

## 2. Utilisez des méthodologies séquentielles

[Ouvrir le chapitre sur OpenClassrooms](https://openclassrooms.com/fr/courses/4192086-gerez-votre-projet-informatique-facilement/4192161-utilisez-des-methodologies-sequentielles)

### Les acteurs : MOA et MOE

- **Maîtrise d’ouvrage (MOA)** : représente le client ou les utilisateurs. Elle exprime le besoin et décrit le résultat attendu.
- **Maîtrise d’œuvre (MOE)** : conçoit et réalise la solution pour répondre au besoin.
- **Assistance à maîtrise d’ouvrage (AMOA)** : accompagne le client lorsque celui-ci a besoin d’aide pour exprimer et suivre son besoin.

### Enchaînement séquentiel typique

1. **Définition du projet** : la MOA prépare les spécifications fonctionnelles.
2. **Conception de l’architecture** : la MOE prépare les spécifications techniques et l’architecture.
3. **Développement** : l’équipe produit le code conformément aux documents validés.
4. **Recette** : l’équipe et le client vérifient le fonctionnement et la conformité aux demandes.

La progression se fait principalement d’une phase à l’autre. Chaque phase produit des documents ou des résultats qui servent d’entrée à la suivante.

### Limites de l’approche

Une séquence stricte suppose que toutes les spécifications fonctionnelles soient terminées avant la conception, que toutes les spécifications techniques soient terminées avant le code et que tout le code soit achevé avant les tests. En pratique, les retours de test révèlent souvent des problèmes qui nécessitent de revoir le code, la conception, voire le besoin initial. Il faut donc prévoir que des retours en arrière puissent arriver.

Le client peut aussi attendre longtemps avant de voir une fonctionnalité en fonctionnement, car les premiers résultats sont surtout des documents de préparation.

## 3. Entrez dans le monde des méthodologies agiles

[Ouvrir le chapitre sur OpenClassrooms](https://openclassrooms.com/fr/courses/4192086-gerez-votre-projet-informatique-facilement/4192231-entrez-dans-le-monde-des-methodologies-agiles)

### Idée générale

Les méthodes agiles organisent le développement de façon collaborative, par étapes courtes, avec des retours réguliers. Elles sont conçues pour s’adapter lorsque les besoins évoluent ou que l’équipe apprend de l’usage réel du produit.

Le cours rappelle des origines liées au Lean et au Kanban, puis au Manifeste Agile, rédigé par des praticiens du développement logiciel.

### Les quatre valeurs du Manifeste Agile

Le manifeste donne la priorité :

- aux individus et à leurs interactions plutôt qu’aux processus et aux outils ;
- à un logiciel opérationnel plutôt qu’à une documentation exhaustive ;
- à la collaboration avec le client plutôt qu’à la négociation contractuelle ;
- à l’adaptation au changement plutôt qu’au suivi rigide d’un plan.

Les éléments à droite gardent leur utilité ; la formulation indique où se trouve la priorité.

### Itératif, incrémental et adaptatif

- **Itératif** : répéter un cycle pour améliorer une solution grâce aux essais et aux retours.
- **Incrémental** : construire le produit en plusieurs morceaux utiles, chaque ajout améliorant le produit.
- **Adaptatif** : faire évoluer les priorités et la solution en fonction des retours des utilisateurs et de l’apprentissage de l’équipe.

Chaque incrément peut passer par la définition, la conception, le développement et les tests à sa propre échelle. Cela permet de livrer plus tôt une version utile et d’apprendre avant de poursuivre.

### Équipe responsabilisée

L’équipe collabore et s’organise autour du produit. Les pratiques agiles cherchent la simplicité et l’efficacité, avec une communication fréquente et des décisions prises au plus près du travail.

---

# Partie 2 — Appliquer les méthodes séquentielles

## 4. Étape 1 : définissez le projet

[Ouvrir le chapitre sur OpenClassrooms](https://openclassrooms.com/fr/courses/4192086-gerez-votre-projet-informatique-facilement/4192331-etape-1-definissez-le-projet)

### Les spécifications fonctionnelles

Une spécification fonctionnelle décrit comment le produit se comporte **du point de vue de l’utilisateur**. Elle répond aux questions : qui utilise le produit, quelles actions la personne peut effectuer, et que se passe-t-il selon les situations ?

Elle décrit le comportement attendu plutôt que les technologies qui le réaliseront.

### Contenu utile

Le cours recommande notamment :

- un auteur clairement identifié ;
- des scénarios utilisateurs ;
- une vue d’ensemble, par exemple sous forme de diagramme ;
- les détails de chaque scénario.

Les scénarios doivent couvrir le déroulement normal ainsi que les cas particuliers : oubli de mot de passe, absence de résultat, saisie invalide ou autre situation qui peut nécessiter une décision fonctionnelle.

Les spécifications servent d’aide à la décision pour l’équipe : elles réduisent les questions sur le comportement à produire et permettent aux développeurs de se concentrer sur les choix techniques.

### Périmètre et évolution

Le document peut préciser les **non-buts** : fonctionnalités explicitement exclues du périmètre. Cela évite de laisser croire qu’une demande sera réalisée.

Les spécifications peuvent évoluer avec le projet. Le cours souligne que cette pratique est particulièrement adaptée aux projets avec un nombre limité d’intervenants.

## 5. Étape 2 : concevez l’architecture du programme

[Ouvrir le chapitre sur OpenClassrooms](https://openclassrooms.com/fr/courses/4192086-gerez-votre-projet-informatique-facilement/4192391-etape-2-concevez-l-architecture-du-programme)

### Les spécifications techniques

Les spécifications techniques décrivent comment le programme sera implémenté. Elles donnent aux développeurs le cadre nécessaire pour construire la solution : technologies, organisation des données, langages, frameworks et échanges avec les services externes.

Elles peuvent documenter un système existant lorsque le projet consiste à lui ajouter une fonctionnalité.

### Architecture générale

La première partie présente souvent le projet et son architecture globale. Elle peut contenir :

- un schéma d’architecture montrant les composants et les serveurs ;
- les principaux langages et technologies ;
- un schéma UML, par exemple pour représenter les données ;
- les décisions qui concernent l’ensemble de l’application.

Les sections plus détaillées dépendent de la taille du projet.

### Traitements et interfaces

Un **batch** est un traitement automatique appliqué à un ensemble de données. Les spécifications décrivent les données entrantes, les opérations réalisées et les données ou messages produits.

Les interfaces et API expliquent comment l’application échange des informations avec des services externes : quelles données sont envoyées ou reçues et comment l’intégration se fait.

### À retenir

Les spécifications fonctionnelles exposent les besoins et comportements visibles par l’utilisateur. Les spécifications techniques expliquent les moyens retenus pour les réaliser.

## 6. Étapes 3 et 4 : développez et testez

[Ouvrir le chapitre sur OpenClassrooms](https://openclassrooms.com/fr/courses/4192086-gerez-votre-projet-informatique-facilement/4192426-etapes-3-et-4-developpez-et-testez)

### Collaboration et gestion de versions

Les développeurs travaillent en équipe et doivent partager des modifications sans perdre l’historique. Git permet de suivre les changements, d’identifier leur auteur et de revenir à une version précédente.

Le travail **local** se fait sur l’ordinateur du développeur. Celui-ci récupère le projet partagé, effectue ses changements, puis les transmet à l’équipe.

### Préproduction

Après le développement, la fonctionnalité peut être installée sur un environnement de test, appelé aussi **staging** ou **préproduction**. Cet environnement ressemble à celui utilisé en production et permet de repérer les problèmes liés à la configuration réelle.

### Types de vérification

- **Tests unitaires** : vérifient une petite partie du programme isolément, par exemple qu’un formulaire refuse une donnée obligatoire manquante.
- **Tests d’intégration** : vérifient que plusieurs composants fonctionnent correctement ensemble.
- **Tests de recette** : vérifient, souvent avec le client ou le représentant des utilisateurs, que le produit répond à la demande.
- **Tests automatisés** : exécutent les vérifications répétitives automatiquement et facilitent leur relance après une modification.
- **Tests manuels** : permettent à une personne de parcourir l’application et d’évaluer son comportement réel.

Les tests doivent vérifier à la fois le fonctionnement interne et la conformité aux besoins formulés.

---

# Partie 3 — Appliquer les méthodes agiles

## 7. Découvrez les origines des méthodologies agiles

[Ouvrir le chapitre sur OpenClassrooms](https://openclassrooms.com/fr/courses/4192086-gerez-votre-projet-informatique-facilement/4192496-decouvrez-les-origines-des-methodologies-agiles)

### Origines

Certaines pratiques agiles s’inspirent de méthodes industrielles comme le Lean et le Kanban. Au fil du temps, des professionnels du logiciel ont adapté ou créé des pratiques mettant davantage le produit, les utilisateurs et la collaboration avec le client au centre du travail.

Ces échanges ont contribué à la rédaction du Manifeste Agile au début des années 2000.

### Valeurs et principes

Les quatre valeurs du Manifeste sont présentées au chapitre 3. Le manifeste comporte aussi douze principes qui guident leur mise en pratique.

Les méthodes agiles partagent ces valeurs, mais elles ne sont pas toutes identiques. Les pratiques peuvent être choisies selon le produit, l’équipe et les problèmes que le projet doit résoudre.

### Sens pratique

L’agilité est une façon d’organiser le travail pour apprendre et s’adapter régulièrement : livrer des éléments utiles, recueillir des retours, ajuster les priorités et améliorer la manière de travailler.

## 8. Appliquez Scrum, la méthodologie la plus populaire

[Ouvrir le chapitre sur OpenClassrooms](https://openclassrooms.com/fr/courses/4192086-gerez-votre-projet-informatique-facilement/4192581-appliquez-scrum-la-methodologie-la-plus-populaire)

### Organisation générale

Scrum organise le travail autour d’un produit, d’un backlog priorisé, de sprints et de livraisons progressives.

Une première version peut être volontairement limitée aux fonctionnalités essentielles. Une mise en production est une **release**, qui peut rassembler plusieurs sprints. Le cours présente des sprints courts (environ une à deux semaines dans l’exemple) durant lesquels l’équipe réalise des éléments choisis avec le Product Owner.

Pendant le sprint, l’équipe se synchronise régulièrement. À la fin, elle examine ce qui a été produit et utilise les retours pour ajuster le backlog et la suite du travail.

### Les rôles

- **Product Owner** : représente les utilisateurs, définit le contenu du produit, priorise le backlog et fixe l’objectif d’une release. Il répond aux questions fonctionnelles et précise les critères d’acceptation.
- **Scrum Master** : aide l’équipe à appliquer Scrum, facilite son fonctionnement et contribue à lever les obstacles. Ce rôle sert l’équipe plutôt qu’à lui donner des ordres.
- **Équipe de réalisation** : construit le produit et s’organise pour réaliser le travail. Elle rassemble les compétences nécessaires et partage la responsabilité du résultat.

### Sprint 0

Le cours appelle **Sprint 0** la période de préparation avant le premier sprint. Elle sert à comprendre le produit et les utilisateurs, organiser l’équipe et initialiser le backlog.

### Vision et utilisateurs

La vision exprime pourquoi le produit est utile et à quel besoin il répond. Le Product Owner doit connaître les utilisateurs, leurs besoins et leurs usages. Des **personas** — portraits synthétiques d’utilisateurs représentatifs — peuvent rendre ces besoins concrets pour toute l’équipe.

### Backlog

Le backlog est une liste organisée des fonctionnalités et du travail à réaliser, avec un état d’avancement. Le Product Owner le maintient et le priorise. Les éléments les plus prioritaires sont préparés pour être réalisés en premier.

---

## 9. Sprintez !

[Ouvrir le chapitre sur OpenClassrooms](https://openclassrooms.com/fr/courses/4192086-gerez-votre-projet-informatique-facilement/4192656-sprintez)

### Du besoin à la User Story

Une fonctionnalité trop large doit être découpée en éléments plus petits, plus faciles à planifier, réaliser et vérifier. Une **User Story** décrit une action réalisée par un utilisateur et le résultat qu’il cherche à obtenir.

Formulation courante :

> En tant que [type d’utilisateur], je veux [action] afin de [résultat recherché].

Une story doit pouvoir être réalisée et vérifiée à une échelle courte, souvent dans un sprint.

### Carte, conversation, confirmation

Le cours reprend trois caractéristiques associées aux User Stories :

- **Carte** : la story est représentée par un élément du backlog.
- **Conversation** : son titre résume le besoin et ouvre la discussion sur les détails.
- **Confirmation** : le résultat attendu et les conditions de fin sont explicités.

On peut ajouter à une story des sous-tâches techniques. Le cours distingue les User Stories, les stories techniques et les bugs.

### Estimation et planification

L’équipe estime la complexité collectivement lors d’un **planning poker**. Les participants discutent de la story, choisissent une estimation en même temps, puis échangent si les estimations divergent.

Le cours utilise des valeurs inspirées de la suite de Fibonacci (par exemple 1, 2, 3, 5, 8). Les points représentent une estimation relative de complexité, pas une durée précise.

Une personne prend la responsabilité de la story. Elle la décompose ensuite en tâches de réalisation. Un sprint contient des stories, et chaque story peut contenir plusieurs tâches.

### Réaliser une story

À son échelle, une story traverse les mêmes préoccupations qu’un projet : comprendre le comportement attendu, choisir une solution technique, développer et tester. Les spécifications d’une story sont généralement plus ciblées que celles d’un projet entier.

Le **Test Driven Development (TDD)** consiste à écrire un test avant le code qui doit le faire réussir. Les tests unitaires et d’intégration restent utiles.

### Critères et tests de confirmation

Les critères de confirmation définissent quand une story est considérée comme terminée. Le Product Owner précise les conditions d’acceptation. Elles doivent être vérifiables ; elles peuvent être testées automatiquement ou manuellement selon le besoin.

Quand la story satisfait ses tests de confirmation, elle est terminée et peut passer dans la colonne correspondante du backlog.

---

## 10. Allez plus loin

[Ouvrir le chapitre sur OpenClassrooms](https://openclassrooms.com/fr/courses/4192086-gerez-votre-projet-informatique-facilement/4192796-allez-plus-loin)

Ce chapitre propose des pistes pour approfondir les notions du cours :

- **Méthodes séquentielles** : un cours complémentaire sur la gestion de projet en cascade, avec des exemples de cahier des charges, note de cadrage, maquettes et planning de Gantt.
- **Scrum** : un guide pratique consacré à Scrum.
- **Extreme Programming** : ressources pour découvrir cette approche agile.
- **Tests** : ressources sur le TDD et les tests unitaires.
- **Outils de suivi** : Jira, Trello, Pivotal Tracker et IceScrum sont cités comme exemples.

Ces outils servent à organiser le travail ; le choix dépend du contexte, de l’équipe et du type de projet.

---

# Repères rapides

| Notion | À quoi elle sert |
|---|---|
| Cahier des charges | Formaliser le contexte, les attentes, les contraintes et les livrables |
| Spécifications fonctionnelles | Décrire les comportements attendus du point de vue utilisateur |
| Spécifications techniques | Décrire l’architecture et les moyens techniques retenus |
| MOA | Porter le besoin du client ou des utilisateurs |
| MOE | Concevoir et réaliser la solution |
| Backlog | Regrouper et prioriser le travail restant |
| User Story | Décrire un besoin utilisateur sous forme d’action et de résultat |
| Sprint | Période courte pendant laquelle l’équipe réalise un ensemble de stories |
| Critères de confirmation | Définir les conditions vérifiables de fin d’une story |
| Git | Suivre l’historique du code et faciliter le travail en équipe |
| Préproduction | Tester dans un environnement proche de la production |

# Application au projet Menu Maker by Qwenta

Le projet OpenClassrooms Menu Maker demande de préparer l’organisation et la stratégie technique d’un outil web. Les repères de ce cours sont directement utiles pour :

1. lire le scénario et identifier les besoins et contraintes ;
2. séparer les attentes fonctionnelles des solutions techniques ;
3. transformer les User Stories en tâches de réalisation ;
4. préciser les sous-tâches, responsabilités, estimations et critères de succès ;
5. organiser le travail dans un tableau de suivi ;
6. présenter les choix techniques et leur justification.

Le brief Menu Maker demande un tableau Kanban d’environ **20 à 30 tâches**, avec des sous-tâches, un responsable (front-end ou back-end), une estimation en story points, une description et des critères de succès vérifiables, ainsi qu’une rubrique de spécifications techniques pour chaque tâche.

## Sources

- [Cours complet — Gérez votre projet informatique facilement](https://openclassrooms.com/fr/courses/4192086-gerez-votre-projet-informatique-facilement)
- Les liens de chaque chapitre OpenClassrooms figurent au début de la section correspondante.
