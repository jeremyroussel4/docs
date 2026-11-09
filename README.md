# Documentation — Projet Kasa

Ce dépôt privé contient les documents de suivi et de formation associés
à plusieurs projets :

- `JOURNAL.md` : résumé court des séances ;
- `ROADMAP.md` : étapes et critères de validation ;
- `lexique.md` : définitions simples et exemples concrets ;
- `Revision-pedagogique-Kasa.md` : révision du projet sous forme de
  questions-réponses ;
- `consigne.md` : consignes du projet Kasa ;
- `copilot-instructions.md` : consignes de collaboration.

## Mettre à jour la documentation

Depuis le dossier `docs/` :

```bash
cd "/Users/jeremy/Library/Mobile Documents/iCloud~md~obsidian/Documents/Kasa — Notes de projet/docs"
```

Après avoir modifié un document :

```bash
git status
git diff --check
git add JOURNAL.md ROADMAP.md lexique.md README.md
git status
```

Ajoute uniquement les fichiers réellement modifiés. Par exemple :

```bash
git add lexique.md
```

Crée ensuite un commit descriptif :

```bash
git commit -m "Mettre à jour le lexique"
```

Vérifie l'auteur du commit :

```bash
git show -s --format=fuller HEAD
```

L'auteur attendu est :

```text
Jeremy Roussel <rousseljeremy34@gmail.com>
```

Le message ne doit contenir aucune ligne :

```text
Co-authored-by: Copilot
```

Enfin, envoie la mise à jour vers le dépôt privé :

```bash
git push
```

## Vérifier le dépôt utilisé

Avant toute commande Git, vérifier que le terminal se trouve bien dans
le dépôt de documentation :

```bash
git rev-parse --show-toplevel
git remote -v
```

Le remote attendu est :

```text
git@github.com:jeremyroussel4/docs.git
```

Les commandes du frontend de Kasa doivent être exécutées séparément depuis
le dossier `front/` du dépôt frontend Kasa. L'exercice local
`la-maison-jungle` se trouve dans
`/Users/jeremy/developement/Exercices/la-maison-jungle`.
