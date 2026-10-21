# Lexique — Projet Kasa

Définitions courtes des notions techniques rencontrées pendant la
formation et le développement du projet.

## API

Interface qui permet à une application de communiquer avec un serveur.

**Exemple :**

```text
http://localhost:8080/api/properties
```

## Backend

Partie invisible d'une application qui traite les données et répond aux
requêtes du frontend.

**Exemple :**

```bash
node server.js
```

## Build

Version compilée et préparée d'une application.

**Exemple :**

```bash
npm run build
```

## Commit

Sauvegarde d'un ensemble de modifications dans l'historique Git.

**Exemple :**

```bash
git commit -m "Documenter le projet Kasa"
```

## Conflit Git

Situation dans laquelle Git ne peut pas réunir automatiquement deux
modifications d'un même fichier.

**Exemple :**

```text
CONFLICT (add/add): Merge conflict in README.md
```

## Dépendance

Package externe dont un projet a besoin pour fonctionner.

**Exemple :**

```bash
npm install
```

## Endpoint

Adresse précise d'une API qui donne accès à une ressource.

**Exemple :**

```text
/api/properties
```

## Frontend

Partie visible d'une application, exécutée dans le navigateur.

**Exemple :**

```text
http://localhost:5173
```

## `index.html`

Page HTML principale d'une application web. Dans un projet React créé avec
Vite, elle contient notamment l'élément qui accueillera l'application et
charge le fichier JavaScript d'entrée, souvent `src/main.jsx`.

**Exemple :**

```html
<div id="root"></div>
<script type="module" src="/src/main.jsx"></script>
```

## Git

Outil qui conserve l'historique des versions d'un projet.

**Exemple :**

```bash
git status
```

## GitHub

Service en ligne qui héberge un dépôt Git distant.

**Exemple :**

```text
https://github.com/jeremyroussel4/kasa
```

## JSX

Syntaxe qui permet d'écrire une structure ressemblant à du HTML dans du
JavaScript. React l'utilise pour décrire ce qu'un composant doit afficher.
Vite transforme ensuite ce code pour qu'il puisse être exécuté dans le
navigateur.

**Exemple :**

```jsx
const titre = <h1>Bienvenue sur Kasa</h1>;
```

## `main.jsx`

Fichier d'entrée JavaScript d'une application React. Il importe les
composants nécessaires et demande à React d'afficher le composant principal
dans l'élément HTML qui porte généralement l'identifiant `root`.

**Exemple :**

```jsx
createRoot(document.getElementById('root')).render(<App />);
```

## npm

Gestionnaire de paquets de Node.js, utilisé pour installer des
dépendances et lancer les scripts d'un projet.

**Exemple :**

```bash
npm run dev
```

## Node.js

Environnement qui permet d'exécuter JavaScript en dehors du navigateur,
notamment côté serveur.

**Exemple :**

```bash
node server.js
```

## Pull

Commande qui récupère les modifications d'un dépôt distant et tente de
les intégrer dans la branche locale.

**Exemple :**

```bash
git pull origin main
```

## Push

Commande qui envoie les commits locaux vers un dépôt distant.

**Exemple :**

```bash
git push origin main
```

## React

Bibliothèque JavaScript utilisée pour construire des interfaces avec des
composants réutilisables.

**Exemple :**

```jsx
function Welcome() {
  return <h1>Bienvenue sur Kasa</h1>;
}
```

## ReactDOM

Partie de React qui relie les composants React à la page du navigateur.
`createRoot` crée le point d'affichage de l'application, puis `render` y
affiche un composant.

**Exemple :**

```jsx
import { createRoot } from 'react-dom/client';
```

## Rebase

Opération Git qui replace les commits locaux au-dessus d'une autre base.

**Exemple :**

```bash
git pull --rebase origin main
```

## Remote

Nom donné à un dépôt distant lié au dépôt local.

**Exemple :**

```bash
git remote -v
```

## SSH

Protocole qui permet de s'authentifier auprès d'un serveur avec une clé.

**Exemple :**

```text
git@github.com:jeremyroussel4/kasa.git
```

## StackBlitz

Environnement de développement en ligne qui permet de créer ou d'ouvrir un
projet, de modifier ses fichiers et d'en voir le résultat dans un aperçu du
navigateur. Il peut exécuter des projets basés sur Vite directement dans le
navigateur.

**Exemple :**

```text
Fichiers du projet + éditeur + aperçu de l'application
```

## Vite

Outil de développement qui sert l'application pendant qu'on travaille et
prépare les fichiers optimisés pour la mise en production. Sa commande de
création peut aussi générer le squelette initial d'un projet.

**Exemple :**

```bash
npm create vite@latest
```
