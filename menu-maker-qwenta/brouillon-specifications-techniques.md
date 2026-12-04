# Brouillon de spécifications techniques — Menu Maker by Qwenta

> Document de travail en Markdown préparé à partir du [modèle fourni](sources_modele-specifications-techniques.odt). Il sert à réfléchir et à garder les recherches lisibles avant de reporter les choix dans le modèle final.
>
> **Périmètre métier retenu :** Menu Maker est un site commun où un restaurateur crée et gère ses menus, puis les publie en ligne ou les imprime. Chaque compte gère ses propres menus; il n’y a pas de rôles d’équipe, de partage entre restaurants ni d’intégrations complexes. La publication sur des services externes se limite à des liens ou exports simples.
>
> **Important :** le Projet 9 est une simulation de préparation : il ne faut ni installer de technologies ni développer le site. Les choix front-end et back-end sont validés : Vue.js 3, API REST Node.js/Express et PostgreSQL; Prisma reste facultatif. Le déploiement est proposé sur une plateforme managée, sans choix de fournisseur ni de nom de domaine inventé. Le document final demandé par le scénario est limité à 15 pages.

## Comment nous allons le remplir

Pour chaque sujet restant, nous allons :

1. repérer le besoin dans les spécifications fonctionnelles, les user stories ou la maquette ;
2. formuler la question technique à résoudre ;
3. comparer des solutions à l’aide de sources fiables et les noter dans [la veille](veille.md) ;
4. distinguer les décisions retenues, les recommandations et les points à valider avec le client ;
5. reporter les choix et leurs références dans le modèle final et ajuster les cartes Trello si nécessaire.

**Règle de simplicité :** retenir uniquement ce qui est nécessaire pour créer, enregistrer, personnaliser, publier et imprimer un menu. Ne pas ajouter de rôles, de partage entre restaurants ou d’intégrations directes avec des plateformes externes.

---

## Page de garde

- **Projet et client :** Menu Maker by Qwenta
- **Version :** 0.1 — brouillon de travail
- **Auteur :** à renseigner
- **Date :** à renseigner
- **Approbation :** à renseigner selon les consignes du livrable

## I. Choix technologiques

### État des lieux des besoins fonctionnels et de leurs solutions techniques

Pour chaque ligne, préciser un besoin réel du produit. Dans la justification, donner deux arguments et indiquer les sources utiles, également consignées dans [la veille](veille.md). Ne pas reprendre l’exemple React / `react-modal` du modèle comme un choix déjà fait pour Menu Maker.

| Besoin | Contraintes | Solution proposée | Description de la solution | Justification (2 arguments) |
|---|---|---|---|---|
| Créer et gérer les menus à travers les user stories | Formulaires, listes modifiables, aperçu réactif, sauvegarde et publication/impression | Vue.js 3 — choix retenu | `v-model` relie les champs aux données et `v-for` rend les listes. Vue Router et Pinia ne seront ajoutés que si les écrans ou l’état partagé le justifient. | 1) Ces mécanismes correspondent aux interactions de création et de personnalisation [S16][S17]. 2) React peut également répondre au besoin, sans avantage propre requis par les user stories [S13][S14][S15]. Vue est retenu pour son adéquation au projet, pas pour une supériorité générale. Sources : [veille](veille.md), S12–S19. |

### Périmètre fonctionnel retenu

- Un compte gère uniquement ses menus; aucun espace d’équipe ou partage entre restaurants n’est prévu.
- Un menu peut être enregistré, modifié, exporté/imprimé et publié sous forme de page consultable.
- Les liens vers Deliveroo et le partage Instagram sont traités comme des actions simples d’export ou de redirection, sans intégration API.
- La mise en page s’adapte aux écrans courants; les exigences d’accessibilité et de sécurité usuelles sont appliquées.

## II. Liens avec le back-end

### Langage du serveur

- **Besoin auquel le serveur répond :** gérer la connexion, enregistrer les menus et empêcher un compte d’accéder aux menus privés d’un autre compte.
- **Solutions étudiées :** Node.js/Express séparé de l’interface Vue; Nuxt; NestJS; Supabase comme service géré.
- **Choix retenu :** Node.js avec Express.
- **Justification :** JavaScript peut être utilisé côté interface et côté serveur [S21]; Express fournit des routes et des middlewares adaptés à la construction d’une API [S22][S28]. Cela sépare clairement interface, logique serveur et données, tout en limitant le nombre de nouveaux langages à apprendre.
- **Limite :** Express ne fournit pas à lui seul l’authentification, la validation ni l’accès aux données; ces aspects doivent être conçus séparément. Le cours OpenClassrooms associé à Express utilise MongoDB, pas PostgreSQL [S39].
- **Sources :** [veille](veille.md), S20–S31, S39, S46–S47.

### API

- **Une API est-elle nécessaire ? Pourquoi ?** oui, pour la connexion et les opérations simples de création, lecture, modification et suppression des menus. Le navigateur ne se connecte pas directement à PostgreSQL.
- **Choix retenu :** une API REST Node.js/Express avec des échanges HTTP/JSON. Les routes couvrent les comptes, les menus et leur contenu; une route de lecture publique ne sert que les menus publiés.
- **Organisation envisagée :** routes, logique de traitement et accès aux données, dans une seule application Express. Pas de microservices; MVC n’est pas imposé par Express [S22][S28].
- **Sources :** [veille](veille.md), S20–S22, S28.

### Base de données

- **Données à stocker :** comptes, menus, catégories et plats. Le nom du restaurant et les préférences visuelles sont de simples informations de profil ou de menu, sans entité « restaurant » séparée ni gestion multi-restaurant.
- **Solutions comparées :** PostgreSQL relationnel et MongoDB; le cours Express + MongoDB est une ressource d’apprentissage, pas une décision de base de données [S39].
- **Choix retenu :** PostgreSQL, avec un modèle initial simple : compte → menus → catégories → plats.
- **Justification :** les menus, catégories et plats ont des relations que les clés étrangères permettent de préserver [S23]. Les bases du SQL relationnel sont couvertes par des ressources disponibles [S46][S47]. La popularité observée est un indicateur secondaire, pas la raison principale du choix [S26].
- **ORM :** Prisma demeure facultatif; son usage doit être évalué en fonction du niveau de simplicité recherché [S24].
- **Sources :** [veille](veille.md), S23–S24, S26, S39, S46–S47.

## III. Préconisations concernant le domaine et l’hébergement

### Nom de domaine

- **Besoin :** une adresse stable pour accéder au site et aux menus publiés.
- **Proposition :** utiliser un seul domaine de production appartenant à Qwenta; le nom exact et son achat sont des détails opérationnels à régler avant la mise en ligne. HTTPS est activé.

### Hébergement

- **Besoin :** héberger le front Vue, l’API Express, PostgreSQL et les éventuelles images du menu.
- **Proposition :** utiliser une seule plateforme managée compatible avec Node.js et PostgreSQL, avec stockage de fichiers géré si les images sont nécessaires. Éviter les serveurs et bases autogérés.
- **Préconisations :** séparer les paramètres de développement et de production, conserver les secrets hors du code et activer HTTPS [S49][S53]. Le fournisseur et le tarif relèvent du choix opérationnel de Qwenta.

### Adresses e-mail

- **Parcours retenu :** la user story [« Page login »](<user-stories/export-notion/Menu Maker by Qwenta/Page login cf16d43721308212b1a381b49fc7d5d3.md>) demande une adresse e-mail et l’envoi d’un lien pour s’authentifier ou confirmer l’adresse lors de la première connexion. Elle ne prévoit pas de mot de passe; le hashage mentionné dans l’exemple générique du scénario ne fait donc pas partie du besoin retenu.
- **Proposition :** utiliser un seul service d’envoi transactionnel, idéalement inclus dans l’offre d’hébergement.
- **Sécurité :** lien à usage unique et à durée limitée; pas de mot de passe ni de parcours d’authentification supplémentaire [S50].

## IV. Accessibilité

### Compatibilité des navigateurs

- **Navigateurs à prendre en charge :** versions récentes de Chrome, Safari et Firefox.
- **Vérification :** tester les parcours principaux sur ordinateur et vérifier l’adaptation des pages aux petits écrans.

### Types d’appareils

- **Appareils et tailles d’écran :** ordinateur prioritaire, avec une mise en page adaptative pour téléphone et tablette.

### Points d’accessibilité à vérifier

- **Objectif proposé :** viser WCAG 2.2 niveau AA comme cible de conception et de vérification [S48].
- **Contrôles :** navigation au clavier, libellés accessibles, focus visible, contraste suffisant, textes alternatifs pertinents; tester les parcours au clavier et avec un lecteur d’écran [S37][S48].

## V. Recommandations en termes de sécurité

### Accès aux comptes et extensions / plugins

- **Données à protéger :** comptes, menus privés et images éventuellement associées.
- **Authentification :** lien de connexion ou de confirmation à usage unique et limité dans le temps; aucun mot de passe utilisateur n’est stocké. Limiter les demandes et protéger la session [S49][S50].
- **API :** HTTPS/TLS, validation des données côté serveur, contrôle que le compte connecté ne modifie que ses menus, et dépendances maintenues [S49][S53].
- **Publication :** un menu publié est consultable en lecture seule par son lien; les autres menus restent privés.
- **Images :** accepter seulement les formats utiles et limiter la taille; appliquer les contrôles d’envoi recommandés si la fonctionnalité est activée [S51].

## VI. Maintenance du site et futures mises à jour

### Grandes lignes du contrat de maintenance

- **Éléments à maintenir :** application Vue/Express, base PostgreSQL et fichiers de menus.
- **Interventions :** mises à jour régulières des dépendances, sauvegardes automatiques de la base et vérification périodique de la restauration [S52][S53].
- **Organisation simple :** utiliser les outils de supervision et de sauvegarde fournis par la plateforme managée; les engagements de support et les coûts sont fixés par Qwenta.
- **Source(s) :** [veille](veille.md), S52–S53.

## Vérification avant le report dans le modèle final

- [ ] Chaque besoin est rattaché à un document du projet.
- [ ] Le périmètre reste limité à la création, la gestion, la publication simple et l’impression des menus.
- [ ] Les justifications comportent deux arguments et s’appuient sur des sources pertinentes.
- [ ] Les sources retenues sont aussi enregistrées dans [la veille](veille.md).
- [ ] Les choix techniques sont cohérents avec les cartes Trello à ajuster.
- [ ] Le contenu est synthétique pour respecter la limite de 15 pages du livrable final.
