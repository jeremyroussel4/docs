# Appliquez le principe du Domain-Driven Design à votre application

> Fiche de référence organisée par chapitre et reformulée à partir du cours OpenClassrooms. Les liens renvoient aux chapitres d’origine, qui contiennent les vidéos, visuels et exercices.

- Cours : [Appliquez le principe du Domain-Driven Design à votre application](https://openclassrooms.com/fr/courses/5647281-appliquez-le-principe-du-domain-driven-design-a-votre-application)
- Durée annoncée : 4 heures
- Objectifs : identifier les besoins utilisateurs avec le DDD et les formaliser dans un modèle de domaine.
- Prérequis : notions élémentaires du web et de programmation.

## Sommaire

### Partie 1 — Identifier les besoins utilisateurs
1. [Tirez un maximum de ce cours](#1-tirez-un-maximum-de-ce-cours)
2. [Résolvez des problèmes de conception avec les modèles de domaines](#2-résolvez-des-problèmes-de-conception-avec-les-modèles-de-domaines)
3. [Exploitez l’approche du DDD pour construire votre modèle](#3-exploitez-lapproche-du-ddd-pour-construire-votre-modèle)
4. [Identifiez les objectifs avec l’Event Storming](#4-identifiez-les-objectifs-avec-levent-storming)
5. [Identifiez les acteurs, cas d’usage et entités](#5-identifiez-les-acteurs-cas-dusage-et-entités)

### Partie 2 — Formaliser les besoins
6. [Diagramme de cas d’utilisation](#6-formalisez-le-modèle-avec-un-diagramme-de-cas-dutilisation)
7. [Glossaire et diagramme de classes](#7-définissez-un-glossaire-commun-avec-un-diagramme-de-classes)
8. [Adapter le modèle aux changements](#8-adaptez-les-diagrammes-aux-changements-de-besoins)
9. [Implémenter le modèle](#9-implémentez-le-modèle-de-domaine)
10. [Faire le point](#10-faites-le-point-sur-les-acquis)

---

# Partie 1 — Identifier les besoins utilisateurs

## 1. Tirez un maximum de ce cours

[Chapitre OpenClassrooms](https://openclassrooms.com/fr/courses/5647281-appliquez-le-principe-du-domain-driven-design-a-votre-application/6827306-tirez-un-maximum-de-ce-cours)

Le cours conseille d’utiliser les vidéos pour comprendre l’intérêt des notions, les textes pour suivre les démarches et les quiz pour vérifier les acquis à la fin de chaque partie.

La première partie traite de la compréhension des besoins, de la collaboration avec les utilisateurs, du vocabulaire commun, de l’Event Storming et de l’identification des acteurs, cas d’usage et entités. La deuxième partie formalise le modèle avec UML, puis étudie son évolution et sa mise en œuvre.

## 2. Résolvez des problèmes de conception avec les modèles de domaines

[Chapitre OpenClassrooms](https://openclassrooms.com/fr/courses/5647281-appliquez-le-principe-du-domain-driven-design-a-votre-application/6827331-resolvez-des-problemes-de-conception-avec-les-modeles-de-domaines)

### Partir du problème métier

Le code, le langage de programmation et la base de données sont des moyens de réaliser le produit, pas sa finalité. La conception commence par la compréhension des utilisateurs, de leurs objectifs et de leurs contraintes.

Le Domain-Driven Design (DDD) organise la collaboration entre les personnes qui connaissent le métier et les personnes qui développent le logiciel.

### Modèle de domaine

Un modèle de domaine représente les concepts métier importants et leurs relations. Il offre une base compréhensible par les parties prenantes et les développeurs, et permet de discuter du « quoi » et du « pourquoi » avant de choisir le « comment ».

Un modèle peut être une liste, des pages wiki, des diagrammes ou le code lui-même. La forme dépend du besoin.

### Domaines et contextes délimités

Un domaine peut contenir des sous-domaines ou contextes délimités (bounded contexts). Une frontière délimite un ensemble de concepts et de termes qui ont un sens cohérent dans un contexte donné.

Un même concept réel peut être décrit différemment selon le contexte. Par exemple, un employé est représenté par des informations différentes dans les systèmes des ressources humaines et de l’informatique.

### Approche descendante

L’approche descendante part du besoin métier : que doit permettre le système, et pourquoi ? L’approche ascendante part des détails de réalisation. Le DDD privilégie la compréhension du domaine avant les choix d’implémentation.

### À retenir

- Comprendre le métier avant de décider des détails techniques.
- Employer des termes compris de la même manière par les utilisateurs et l’équipe.
- Délimiter les contextes quand les responsabilités ou le sens des concepts diffèrent.
- Faire évoluer le modèle à mesure que les connaissances progressent.

## 3. Exploitez l’approche du DDD pour construire votre modèle

[Chapitre OpenClassrooms](https://openclassrooms.com/fr/courses/5647281-appliquez-le-principe-du-domain-driven-design-a-votre-application/6827726-exploitez-l-approche-du-domain-driven-design-pour-construire-votre-modele)

Le modèle de domaine se construit avec les parties prenantes et doit rester utile de la discussion initiale jusqu’au développement. Il évolue lorsque les échanges révèlent de nouveaux besoins, règles ou définitions.

Deux questions guident cette démarche :

1. **Quoi ?** Que veut accomplir l’utilisateur ? Quels concepts et événements sont concernés ?
2. **Pourquoi ?** Quel besoin métier justifie le comportement demandé ?

Clarifier les mots avec les utilisateurs plutôt que faire des suppositions. Un terme courant peut avoir des significations différentes selon le contexte. Le vocabulaire établi ensemble devrait se retrouver dans les discussions, les diagrammes et, autant que possible, dans le code.

## 4. Identifiez les objectifs avec l’Event Storming

[Chapitre OpenClassrooms](https://openclassrooms.com/fr/courses/5647281-appliquez-le-principe-du-domain-driven-design-a-votre-application/6828051-identifiez-les-objectifs-de-votre-application-avec-l-event-storming)

### Définition

L’Event Storming est un atelier réunissant les parties prenantes métier et les développeurs pour explorer le fonctionnement d’une application du point de vue des utilisateurs. Il fait émerger objectifs, événements, déclencheurs et enchaînements. Les résultats alimentent le modèle de domaine.

### Préparer l’atelier

1. Définir un objectif et un périmètre assez souple pour favoriser la discussion.
2. Inviter les personnes qui connaissent le métier, les utilisateurs et les contraintes.
3. Choisir un moment où le plus grand nombre peut participer.
4. Préparer un espace et du matériel pour noter et regrouper les idées : post-its, cartes, mur ou tables.

### Animer l’atelier

**Faire émerger les idées.** Demander aux participants ce qu’ils souhaitent accomplir et laisser les sujets liés apparaître. Éviter de passer trop tôt aux solutions techniques : l’atelier porte sur le domaine et les besoins.

**Regrouper les idées.** Rassembler les actions et événements qui se rapportent à une activité commune, puis nommer les groupes. Ces regroupements peuvent révéler des domaines ou sous-domaines.

**Identifier les déclencheurs.** Pour comprendre la chaîne d’événements, demander « qu’est-ce qui s’est passé avant ? » jusqu’à trouver le déclencheur initial. Celui-ci peut être une action d’utilisateur, un événement temporel ou une interaction avec un autre système.

Les informations récoltées ne sont pas gravées dans le marbre : elles rejoignent le modèle et se précisent au fil des échanges.

## 5. Identifiez les acteurs, cas d’usage et entités

[Chapitre OpenClassrooms](https://openclassrooms.com/fr/courses/5647281-appliquez-le-principe-du-domain-driven-design-a-votre-application/6828256-identifiez-les-acteurs-les-cas-d-usage-et-les-entites-du-modele-de-votre-client)

### Acteurs

Un acteur est une personne, un autre programme ou un déclencheur temporel qui interagit avec l’application. Il représente un rôle externe au système. Les acteurs aident à comprendre les objectifs, les domaines concernés et les priorités du produit.

Les acteurs se découvrent en parlant avec les clients et utilisateurs. Leurs objectifs peuvent guider la priorisation selon la valeur attendue pour le client ou l’organisation.

### Cas d’usage

Un cas d’usage décrit un objectif que l’acteur souhaite atteindre, et non une opération technique interne. Par exemple, « créer le rapport des livres en retard » décrit un but métier.

Commencer par l’objectif, puis décrire les interactions entre l’acteur et le système étape par étape. Ajouter ensuite les parcours alternatifs et erreurs. Prioriser les scénarios en fonction de leur importance et de leur probabilité.

### Entités

Une entité est un concept métier durable doté d’une identité qui persiste malgré les changements de ses attributs. Dans l’exemple de la bibliothèque, un livre, un auteur ou un compte d’usager peuvent être des entités.

Les éléments de présentation, comme une page de recherche, sont des détails d’interface et ne sont pas des concepts du domaine.

### Démarche

1. Identifier les rôles qui interagissent avec le système.
2. Déterminer leurs objectifs.
3. Décrire les interactions nécessaires pour atteindre ces objectifs.
4. Repérer les concepts métier durables dans les scénarios.
5. Valider les définitions et combler les lacunes avec les utilisateurs.

---

# Partie 2 — Formaliser les besoins

## 6. Formalisez le modèle avec un diagramme de cas d’utilisation

[Chapitre OpenClassrooms](https://openclassrooms.com/fr/courses/5647281-appliquez-le-principe-du-domain-driven-design-a-votre-application/6831496-formalisez-votre-modele-de-domaine-avec-un-diagramme-de-cas-d-utilisation)

### UML

UML (Unified Modeling Language) est un langage de notation visuelle standardisé pour représenter des systèmes. Le cours se concentre notamment sur les diagrammes de cas d’utilisation et les diagrammes de classes.

Le diagramme de cas d’utilisation représente les objectifs des utilisateurs et les relations entre acteurs et objectifs. Il est créé tôt, puis maintenu à jour.

### Étapes de construction

1. **Acteurs** : représenter les rôles extérieurs qui interagissent avec le système.
2. **Cas d’utilisation** : inscrire dans un ovale les objectifs formulés du point de vue utilisateur.
3. **Relations** : relier chaque acteur aux objectifs qui le concernent.
4. **Dépendances** : ajouter, lorsque c’est utile, une flèche en pointillé pour montrer qu’un cas dépend d’un autre.

Le diagramme explique les objectifs métier, pas le détail des flux de données ou de l’implémentation. Des groupes d’acteurs et d’objectifs peuvent révéler des sous-domaines.

## 7. Définissez un glossaire commun avec un diagramme de classes

[Chapitre OpenClassrooms](https://openclassrooms.com/fr/courses/5647281-appliquez-le-principe-du-domain-driven-design-a-votre-application/6831641-definissez-un-glossaire-commun-a-partir-d-un-diagramme-de-classes)

### Trouver les concepts

Partir des descriptions de cas d’utilisation et repérer les noms importants du domaine. Un concept riche et durable peut devenir une classe. Une information simple qui décrit un concept peut devenir un attribut.

Un nom peut d’abord être un attribut, puis devenir une classe si le domaine lui associe de nouvelles informations ou relations. Par exemple, le nom d’un auteur peut devenir une classe si l’application doit conserver sa biographie ou ses livres.

Les rôles d’acteur ne deviennent pas automatiquement des classes : le modèle doit suivre les besoins du domaine.

### Représentation

- Une classe est représentée par un rectangle avec son nom et ses attributs.
- Une ligne représente une relation entre classes.
- La multiplicité indique le nombre d’instances possibles : 1, 0..1, plusieurs, etc.

Dans l’exemple simplifié, un auteur peut être associé à plusieurs livres et un livre à un auteur. Les définitions textuelles ou pages wiki peuvent compléter le diagramme et former un glossaire partagé.

### Démarche

1. Décrire les interactions du cas d’usage.
2. Repérer les noms métier significatifs.
3. Les modéliser en classes ou attributs.
4. Ajouter les relations et multiplicités.
5. Définir les termes dans un glossaire.
6. Réviser le diagramme à mesure que d’autres scénarios sont compris.

## 8. Adaptez les diagrammes aux changements de besoins

[Chapitre OpenClassrooms](https://openclassrooms.com/fr/courses/5647281-appliquez-le-principe-du-domain-driven-design-a-votre-application/6833431-adaptez-votre-diagramme-aux-changements-de-besoins-de-votre-client)

Les besoins évoluent. Les diagrammes de cas d’utilisation et de classes doivent donc suivre le comportement attendu du produit.

### Procédure de mise à jour

1. Déterminer si la demande crée un nouveau cas d’usage ou étend un cas existant.
2. Décrire le nouveau scénario.
3. Repérer les nouveaux concepts métier.
4. Ajouter ou modifier classes, attributs et relations si nécessaire.
5. Mettre à jour les définitions du glossaire.

Dans l’exemple du cours, permettre de réserver un livre introduit un cas d’usage et de nouvelles relations. Modifier le montant d’une amende peut plutôt étendre un cas existant, tout en nécessitant une définition du concept « livre populaire ».

Une règle de calcul peut relever de la logique métier du code sans devenir une classe du diagramme. Le diagramme conserve les concepts et relations, pas chaque opération de calcul.

## 9. Implémentez le modèle de domaine

[Chapitre OpenClassrooms](https://openclassrooms.com/fr/courses/5647281-appliquez-le-principe-du-domain-driven-design-a-votre-application/6833811-implementez-votre-modele-de-domaine)

### Contextes délimités

Un domaine peut contenir plusieurs contextes délimités, chacun avec ses responsabilités et son vocabulaire. Dans une bibliothèque, les fonctions pour les usagers et celles des bibliothécaires peuvent relever de contextes différents.

Un même individu peut être représenté par des concepts distincts dans deux contextes, car chaque contexte n’a pas les mêmes besoins.

### Entités

Les entités possèdent une identité durable, même si leurs attributs changent. Elles interviennent souvent dans plusieurs cas d’usage et sont fréquemment stockées de manière persistante. Les livres et comptes d’usagers en sont des exemples.

### Objets valeurs

Un objet valeur est défini par ses propriétés plutôt que par une identité unique. Il peut être créé pour une opération ou un calcul puis remplacé. Une amende calculée à partir d’un retard peut être un objet valeur. Certaines valeurs peuvent être conservées pour l’historique ou l’analyse si le produit en a besoin.

### Agrégats

Un agrégat regroupe des entités et des objets valeurs qui doivent être considérés ensemble pour une opération métier cohérente. Dans l’exemple, le concept de « livre en retard » peut réunir le livre, l’usager concerné et l’amende due.

### Conséquences pour le code

Respecter les frontières métier, préserver l’identité des entités, modéliser les valeurs selon leurs propriétés et regrouper les éléments qui doivent rester cohérents. Le modèle donne une avance à l’équipe parce qu’il clarifie ce que représentent les objets avant l’implémentation.

## 10. Faites le point sur les acquis

[Chapitre OpenClassrooms](https://openclassrooms.com/fr/courses/5647281-appliquez-le-principe-du-domain-driven-design-a-votre-application/6836056-faites-le-point-sur-ce-que-vous-avez-appris)

Ce chapitre récapitule les notions principales avant le quiz de fin de partie :

- modèle de domaine et vocabulaire partagé ;
- collaboration avec les utilisateurs ;
- Event Storming ;
- acteurs, objectifs, cas d’usage et entités ;
- diagrammes UML de cas d’utilisation et de classes ;
- évolution du modèle lors d’un changement de besoin ;
- contextes délimités, entités, objets valeurs et agrégats.

---

# Repères DDD pour Copilot

Quand tu aides sur un projet utilisant le DDD :

1. Commencer par le besoin métier et l’objectif utilisateur avant de suggérer une structure de code.
2. Clarifier les termes ambigus et signaler les définitions à confirmer avec les parties prenantes.
3. Distinguer les concepts métier des écrans, boutons et détails d’interface.
4. Formuler les cas d’usage comme des objectifs d’acteurs, pas comme des opérations de base de données.
5. Respecter les frontières des contextes lorsque le sens d’un concept change selon la responsabilité.
6. Lors d’une demande nouvelle, décider si elle crée un cas d’usage ou étend un cas existant, puis mettre le modèle à jour.
7. Distinguer l’identité durable d’une entité des propriétés d’un objet valeur.
8. Utiliser des agrégats pour les concepts dont les éléments doivent être gérés ensemble.
9. Ne pas ajouter de détails techniques à un diagramme métier sans raison.

# Glossaire

| Terme | Définition |
|---|---|
| DDD | Conception logicielle pilotée par la compréhension du domaine métier |
| Domaine | Ensemble de concepts et de responsabilités métier concernés |
| Contexte délimité | Frontière où un modèle et un vocabulaire ont un sens cohérent |
| Modèle de domaine | Représentation partagée des concepts métier et de leurs relations |
| Acteur | Rôle, système ou déclencheur extérieur qui interagit avec l’application |
| Cas d’usage | Objectif qu’un acteur veut atteindre grâce au système |
| Entité | Concept doté d’une identité durable |
| Objet valeur | Concept défini par ses propriétés, sans identité propre durable |
| Agrégat | Groupe cohérent d’entités et de valeurs géré comme une unité métier |
| UML | Notation visuelle normalisée pour modéliser un système |
| Event Storming | Atelier collaboratif pour explorer objectifs, événements et processus métier |

# Application possible à Menu Maker by Qwenta

Le DDD peut aider à analyser Menu Maker avant de figer les choix techniques :

- identifier les rôles concernés, par exemple restaurateur et visiteur ;
- recueillir leurs objectifs et scénarios ;
- clarifier les termes métier comme menu, plat, catégorie, publication et disponibilité ;
- distinguer les concepts durables des éléments d’interface ;
- représenter les concepts et leurs relations ;
- séparer les responsabilités en contextes si les besoins le justifient ;
- mettre à jour le modèle lorsque le scénario apporte de nouvelles informations.

Ces éléments sont des pistes d’analyse, pas des exigences supplémentaires du brief. Les règles métier exactes doivent être vérifiées dans les documents du projet.

## Source principale

[Appliquez le principe du Domain-Driven Design à votre application — OpenClassrooms](https://openclassrooms.com/fr/courses/5647281-appliquez-le-principe-du-domain-driven-design-a-votre-application)

Les liens vers les dix chapitres sont placés au début de leur section respective.
