# JOURNAL — Menu Maker by Qwenta

Ce journal garde une trace des séances, des décisions, des vérifications et des prochaines actions. Il ne sert pas à recopier le scénario.

### 2026-12-04 — Reprise et contrôle croisé des livrables

À la reprise, le Google Doc [Specifications_techniques_Menu_Maker_Qwenta_v0.1](https://docs.google.com/document/d/1gkZ6ixB-JeYQoKK_Lipfr1rv_kUlFskp/edit) était enregistré dans Drive. La vérification visuelle confirme que le périmètre simplifié et l’absence d’intégrations directes Deliveroo/Instagram sont indiqués, mais la section maintenance contient encore une formulation provisoire et des points restent à vérifier avant de déclarer le document terminé.

La user story [« Page login »](user-stories/export-notion/Menu%20Maker%20by%20Qwenta/Page%20login%20cf16d43721308212b1a381b49fc7d5d3.md) précise une authentification par adresse e-mail et lien envoyé par e-mail; aucun mot de passe n’est prévu. Le hashage évoqué dans l’exemple générique du scénario ne doit donc pas être repris comme exigence. L’export Trello consulté contient 30 cartes, toutes dans « À faire ». Les descriptions de connexion, Deliveroo, Instagram et commande d’impression doivent être harmonisées avec les user stories et le périmètre retenu. Une tentative de modification de la carte ouverte n’a pas abouti : la sélection du texte dans l’éditeur accessible a échoué et aucune description n’a été enregistrée.

**Prochaine étape :** terminer la relecture du Google Doc (maintenance, points provisoires et limite de 15 pages), puis mettre à jour les descriptions Trello sans déplacer les cartes. Le projet reste une simulation de planification; aucun développement n’est attendu.

**Utilisation de l’IA :** Copilot a comparé le brouillon aux user stories de connexion, Deliveroo, Instagram, PDF et impression, contrôlé l’état du document et de l’export Trello, puis clarifié le parcours d’authentification et les tâches restantes dans les notes locales. La mise à jour du tableau Trello n’a pas été réalisée.

### 2026-12-04 — Synchronisation des choix techniques

L’utilisateur a confirmé le choix front-end **Vue.js 3** et back-end **API REST Node.js/Express + PostgreSQL**; Prisma reste facultatif. La veille a été mise à jour pour distinguer cette décision des alternatives étudiées, consigner les résultats et limites des sources S48–S53, et préciser qu’Express n’impose pas MVC. Le brouillon local a été complété avec ces choix et les recommandations pour le domaine, l’hébergement, l’accessibilité, la sécurité et la maintenance; les fournisseurs, coûts et règles métier restent à confirmer avec le client. La roadmap reflète maintenant ces états.

Le Google Doc comporte déjà un addendum, mais sa page de garde conserve une formulation antérieure indiquant que le back-end et la base restent à choisir. Une tentative de lecture complémentaire a été interrompue lorsque Chrome a détecté une action de l’utilisateur dans Trello; le document final n’a donc pas encore été harmonisé ni revérifié. Ne pas le marquer terminé avant cette correction et la vérification des sources dans le modèle.

**Utilisation de l’IA :** Copilot a relu les ressources Obsidian, intégré la décision validée dans `veille.md`, `brouillon-specifications-techniques.md` et `ROADMAP.md`, et consigné cette séance. Les sources S48–S53 ont été ajoutées avec leurs limites; aucun choix de fournisseur, coût ou règle métier n’a été inventé. Aucune technologie n’a été installée et aucun développement du site n’a été effectué.

### 2026-12-04 — Comparaison front-end sur un échantillon P1

Comparaison exploratoire de quatre user stories P1 : création de catégories (F03), saisie de plusieurs plats (F04), aperçu et style du menu (F05), et gestion des menus précédents (F08). Les mécanismes documentés de JavaScript/DOM, React et Vue.js ont été consignés avec leurs limites dans [la veille](veille.md) et les statuts/références ajoutés au [comparatif front-end](outputs/01a23b5b-a0e4-7803-997c-f3ba3ac64d51/Comparatif_front-end_Menu_Maker.xlsx).

La première lecture met Vue.js en tête comme piste à examiner, grâce à `v-model` pour les champs et `v-for` pour les listes. C’est une proposition de Copilot, pas un choix validé : React répond aussi aux besoins de l’échantillon. La persistance des données, l’accessibilité des modales et les autres contraintes restent à étudier.

**Utilisation de l’IA :** Copilot a consulté les documentations officielles de MDN, React et Vue.js, puis a ajouté les sources, les limites et une comparaison ciblée. Les user stories P1 ont été relues pour choisir l’échantillon; les liens locaux et les références bibliographiques ont été vérifiés. Aucune technologie n’est déclarée comme décision définitive.

### 2026-12-03 — Brouillon technique et démarrage de la veille

Création de `brouillon-specifications-techniques.md`, un support de travail Markdown structuré selon les six rubriques du modèle fourni. Les choix restent à explorer ou à vérifier : aucune technologie n’a été arrêtée. Le README et la roadmap renvoient au  brouillon ; la prochaine séance commencera par l’analyse d’un besoin prioritaire à partir des user stories et des spécifications fonctionnelles.

Feedly a été configuré avec deux dossiers correspondant aux axes de la consigne : « Menu Maker — technologies » (React Blog, Next.js Blog, PostgreSQL News, Prisma Blog et MongoDB Blog) et « Développement web » (W3C Blog, MDN Blog, web.dev Blog, PortSwigger Blog et la chaîne YouTube Chrome for Developers). Cette configuration marque le démarrage de la veille : les sources sont regroupées dans Feedly, mais restent à consulter et à analyser. Les informations utiles seront consignées dans `veille.md`, puis serviront à étayer les colonnes « Solution », « Description de la solution » et « Justification » des spécifications techniques. Aucun choix technologique définitif n’a été arrêté aujourd’hui.

**Utilisation de l’IA :** Copilot a préparé la structure guidée du brouillon et a mis à jour ce suivi à la demande de l’utilisateur. Le brouillon a été comparé aux rubriques du modèle joint et au scénario ; la configuration Feedly et les prochaines étapes ont été consignées sans présenter les sources comme analysées ni inventer de choix technique.

### 2026-12-01 — Backlog Kanban et prochaine étape

Revue du tableau Trello avec Copilot à la demande de l’utilisateur. Le tableau contient 30 cartes dans « À faire » et les quatre colonnes demandées. Le tutoriel du mentor précise que le Kanban est un backlog du développement futur : le Projet 9 est une simulation de préparation et de planification, sans développement réel du site. L’utilisateur confirme que les 30 cartes sont renseignées ; deux cartes ont également été contrôlées. Après relecture du scénario, le découpage est suivi comme une première version, car l’étape 5 demande des spécifications techniques finalisées ou suffisamment avancées avant sa validation. Les rubriques techniques des cartes resteront à valider et ajuster après les recherches et les choix proposés.

La prochaine action est de rechercher et justifier des solutions envisagées dans les spécifications techniques et la veille, puis de finaliser le Kanban. Il ne s’agit pas d’installer les technologies ni de développer le site. Le tableau Trello apparaissait public lors de la vérification ; confirmer si cette visibilité est voulue.

**Utilisation de l’IA :** Copilot a aidé à interpréter le tutoriel du mentor et le scénario, vérifier deux cartes et mettre à jour le suivi. Aucune carte Trello n’a été modifiée.

### 2026-11-29 — Création du dossier et premier survol

Création du dossier `menu-maker-qwenta` et rassemblement des documents du projet, puis premier survol du scénario, des spécifications, du modèle technique et de plusieurs user stories. Les livrables sont repérés ; aucun choix technique n’est arrêté. Survol réalisé avec Copilot à la demande « ok, tu vois je dois commencer mon projet 9 d'openclassrooms, je te laisse un peu regarder tout cela » ; la synthèse des livrables et de la prochaine étape a été vérifiée dans les documents, sans reprendre de choix techniques. Prochaine étape : explorer la maquette Figma avec les user stories P1 et noter les questions à clarifier.


















## Modèle d’entrée

Une entrée par date, sous la forme `AAAA-MM-JJ — Résumé`, en plaçant chaque nouvelle entrée avant les plus anciennes. En quelques phrases, noter le travail effectué, les vérifications ou décisions importantes et la prochaine étape.

## Suivi de l’utilisation de l’IA

À renseigner lorsqu’un outil d’IA est utilisé pour le projet, conformément aux consignes de la section « IA et développement » d’OpenClassrooms.

Inclure dans l’entrée du jour le nom de l’outil, la demande, l’apport réutilisé et les vérifications effectuées.

## Séances