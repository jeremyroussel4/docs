# JOURNAL — Projet Kasa

Ce fichier conserve une trace courte et fiable du travail effectué, des
résultats vérifiés, des notions apprises et de la prochaine action.

> **Règle :** distinguer ce qui a été réalisé, ce qui a été vérifié et ce
> qui reste à vérifier. Ne noter comme réussi que ce qui a effectivement
> été confirmé.

## État actuel du projet

- **Projet :** Projet 8 OpenClassrooms — Kasa.
- **Dépôt frontend :** [https://github.com/jeremyroussel4/kasa](https://github.com/jeremyroussel4/kasa)
- **Branche :** `main`, suivie par `origin/main`.
- **Phase actuelle :** environnement technique initialisé ; début du
  développement fonctionnel à venir.
- **Frontend :** Vite + React dans `front/` ; le dépôt comprend
  `package.json`, `package-lock.json`, `src/`, `index.html` et
  `vite.config.js`.
- **Backend :** dépôt de test OpenClassrooms récupéré dans `back/` ; son
  endpoint `/api/properties` a répondu sur `http://localhost:8080`.
- **Tests :** à mettre en place selon les consignes du projet.
- **Prochaine action :** commencer la première tâche fonctionnelle de la
  roadmap après vérification de l'état Git du frontend.

## Séance — 19 octobre 2026

### Réalisé

- Initialisé le frontend avec Vite et React.
- Installé les dépendances du frontend et du backend.
- Récupéré le backend fourni dans un dépôt séparé.
- Organisé le projet local en `front`, `back` et `docs`.
- Initialisé Git pour le frontend.
- Créé et synchronisé le dépôt GitHub public :
  [jeremyroussel4/kasa](https://github.com/jeremyroussel4/kasa).
- Vérifié l'attribution du commit publié à Jeremy Roussel, sans
  co-auteur Copilot.
- Protégé les fichiers `.env` par les règles de `front/.gitignore`.
- Rédigé un README pour expliquer le projet et son lancement.

### Résultats vérifiés

- Le frontend compile avec `npm run build` depuis `front/`.
- L'API backend répond depuis `back/backend/` sur
  `http://127.0.0.1:8080/api/properties`.
- Le dépôt frontend utilise le remote SSH
  `git@github.com:jeremyroussel4/kasa.git`.
- Le commit publié est attribué à `Jeremy Roussel
  <rousseljeremy34@gmail.com>`.
- Aucun trailer `Co-authored-by: Copilot` n'a été ajouté.
- `node_modules/` et `dist/` sont ignorés par le frontend.

### Reste à vérifier

- Le README récemment précisé est modifié localement et doit encore être
  commité puis poussé.
- React Router n'est pas encore installé ; il sera ajouté au début de
  l'étape de routage.
- L'interface actuelle dans `front/src/App.jsx` est encore l'écran de
  démonstration généré par Vite.
- Les tests unitaires et leur couverture restent à mettre en place.

### Notions et pratiques mises en place

- Initialisation d'une application React avec Vite.
- Installation des dépendances avec npm.
- Gestion d'un dépôt Git et synchronisation avec GitHub.
- Vérification de l'identité de l'auteur des commits.
- Protection des fichiers de configuration locale avec `.gitignore`.
- Séparation entre frontend, backend et documentation.

### Décisions prises

- Le dépôt GitHub public contient uniquement le frontend situé dans
  `front/`.
- Le backend officiel reste séparé dans `back/` et n'est pas poussé vers
  le dépôt personnel.
- Les documents Markdown dans `docs/` restent locaux et ne sont pas
  versionnés.
- Aucun commit ne doit contenir de co-auteur Copilot.

### Prochaine action concrète

1. Vérifier `git diff --check` et `git status` depuis `front/`.
2. Vérifier l'auteur et le message avant le prochain commit.
3. Commiter puis pousser la mise à jour du README sans co-auteur
   Copilot.
4. Commencer ensuite le routage React Router.

---

## Modèle pour les prochaines séances

### Séance — AAAA-MM-JJ

## **Objectif**

## **Actions réalisées**

## **Résultats vérifiés**

## **Notions apprises**

## **Difficultés / questions**

## **Décisions prises**

## **Prochaine action concrète**

## **Commandes exécutées (si utile)**

---

## Règles d'utilisation

- Garder les entrées courtes et utiles.
- Noter les solutions aux difficultés récurrentes.
- Préciser si une vérification a été effectuée par moi-même ou rapportée
  par l'utilisateur.
- Mettre à jour l'état actuel lorsque le projet avance.
- Mettre à jour `ROADMAP.md` après avoir vérifié les critères d'une étape.

### Ajout du lexique interne — 2026-10-19

Créé `docs/lexique.md` pour centraliser les termes techniques de la
formation et du projet Kasa. Chaque entrée contient une définition simple
et un exemple concret. Les prochains termes utiles seront ajoutés dans ce
fichier sans répéter les notions déjà présentes.

### README du dépôt docs — 2026-10-19

Créé `docs/README.md` avec la procédure de mise à jour du dépôt privé de
documentation, les vérifications Git et la règle d'absence de
co-auteur Copilot.
