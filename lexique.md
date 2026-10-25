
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

## Composition de composants

**Avec mes mots :**

J'assemble plusieurs composants React pour construire une interface. Un
composant peut afficher d'autres composants dans son JSX.

**Exemple :**

```jsx
function Banner() {
  return (
    <section>
      <Header />
      <Description />
    </section>
  );
}
```

**Dans Kasa :**

`Banner` pourra regrouper un titre et une image, tandis que `Card` pourra
afficher un logement dans la page d'accueil.

## Fragment React `<>...</>`

**Avec mes mots :**

Un fragment permet de retourner plusieurs éléments JSX sans ajouter une
balise HTML supplémentaire dans la page.

**Exemple :**

```jsx
function Card() {
  return (
    <>
      <h2>Appartement cosy</h2>
      <p>Montpellier</p>
    </>
  );
}
```

**Dans Kasa :**

Un fragment pourra regrouper le titre et les informations d'une `Card`
sans créer un conteneur inutile.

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

**Dans Kasa :**

Le JSX servira à décrire l'affichage des pages, des cartes de logements et
des composants réutilisables.

## Accolades JSX `{}`

**Avec mes mots :**

Les accolades permettent d'insérer une valeur JavaScript ou un calcul dans
du JSX.

**Exemple :**

```jsx
const total = 33;
const message = <p>Total : {total} €</p>;
```

**Dans Kasa :**

Elles pourront afficher les données d'un logement, comme son titre, son
prix ou sa description.

## Méthode `toUpperCase()`

**Avec mes mots :**

Cette méthode transforme tous les caractères d'un texte en majuscules.

**Exemple :**

```jsx
const shopName = 'kasa';
const title = shopName.toUpperCase();
```

**Dans Kasa :**

Elle pourra formater une information textuelle avant de l'afficher si la
maquette ou les données le demandent.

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

**Dans Kasa :**

`npm` sert à installer les dépendances du frontend et à lancer les scripts
Vite.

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

**Dans Kasa :**

React servira à construire les pages et les composants de l'application.

## Bibliothèque et framework

**Avec mes mots :**

Une bibliothèque fournit des outils que j'appelle quand j'en ai besoin.
Un framework donne davantage de règles et de structure à l'application.
React est généralement présenté comme une bibliothèque.

**Exemple :**

```jsx
import React from 'react';
```

**Dans Kasa :**

React fournit les composants et le rendu de l'interface ; Vite et React
Router complètent l'organisation technique du projet.

## ReactDOM

Partie de React qui relie les composants React à la page du navigateur.
`createRoot` crée le point d'affichage de l'application, puis `render` y
affiche un composant.

**Exemple :**

```jsx
import { createRoot } from 'react-dom/client';
```

**Dans Kasa :**

ReactDOM permet de relier l'application React à l'élément `#root` de
`index.html`.

## Constante

**Avec mes mots :**

Une constante garde une valeur sous un nom. Avec `const`, cette variable
ne peut pas être réassignée après sa création.

**Exemple :**

```jsx
const price = 33;
const total = price + 10;
```

**Dans Kasa :**

Une constante pourra stocker un prix, un titre ou les données d'un
logement avant leur affichage.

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

**Dans Kasa :**

Vite sert à démarrer le frontend pendant le développement et à préparer
sa version de production.


## Composant React

**Avec mes mots :**

Un composant est un morceau réutilisable de l'interface. Son nom commence
par une majuscule pour que React le distingue d'une balise HTML.

**Exemple :**

```jsx
const Greeting = ({ name }) => {
  return <p>Bonjour {name}</p>;
};
```

Un composant est une fonction JavaScript qui reçoit éventuellement des
props et retourne du JSX. Deux composants peuvent être définis dans le même
fichier sans devenir un seul composant pour autant.

## Déstructuration des props

**Avec mes mots :**

La déstructuration permet de récupérer directement certaines propriétés d'un
objet dans les paramètres d'une fonction. Dans un composant React,
`({ name })` est une écriture abrégée de `(props)` puis
`const name = props.name`.

**Exemple :**

```jsx
const Greeting = ({ name }) => {
  return <p>Bonjour {name}</p>;
};
```

## Prop spéciale `children`

**Avec mes mots :**

`children` contient tout ce qui est placé entre la balise ouvrante et la
balise fermante d'un composant. C'est une prop spéciale de React : il n'est
pas nécessaire de l'écrire soi-même dans la balise utilisée.

**Exemple :**

```jsx
const Banner = ({ children }) => {
  return <div className="lmj-banner">{children}</div>;
};

<Banner>
  <h1>La maison jungle</h1>
  <Greeting name="pipi de Chat" />
</Banner>
```

Ici, le titre et `Greeting` sont transmis à `Banner` dans `children`, puis
affichés à l'endroit où `{children}` est écrit.

## `className`

**Avec mes mots :**

`className` est l'attribut JSX qui correspond à l'attribut HTML `class`.
Il permet d'associer une classe CSS à un élément.

**Exemple :**

```jsx
<p className="lmj-title">Bonjour</p>
```

produit une balise HTML équivalente à :

```html
<p class="lmj-title">Bonjour</p>
```

`className="lmj-title"` transmet directement le texte
`"lmj-title"`, tandis que `className={className}` utilise la valeur
contenue dans la variable `className`.

## Méthode `map()`

**Avec mes mots :**

`map()` parcourt un tableau et crée un nouveau tableau en transformant
chaque élément. En React, elle permet de générer plusieurs éléments JSX à
partir d'une liste de données.

**Exemple :**

```jsx
const plants = ['monstera', 'yucca'];

const list = plants.map((plant) => <li key={plant}>{plant}</li>);
```

**Dans La maison jungle :**

`map()` permet d'afficher automatiquement chaque plante de
`ShoppingList.jsx` sans répéter manuellement chaque balise `<li>`.

## Méthode `reduce()`

**Avec mes mots :**

`reduce()` parcourt un tableau et rassemble ses éléments pour produire une
seule valeur. Cette valeur peut être un nombre, une chaîne ou un autre
tableau.

**Exemple :**

```jsx
const numbers = [1, 2, 3];
const total = numbers.reduce((sum, number) => sum + number, 0);
```

**Dans La maison jungle :**

`reduce()` permet de construire la liste des catégories uniques à partir
des plantes.

## Tableau d'objets

**Avec mes mots :**

Un tableau d'objets regroupe plusieurs objets dans une même liste. Chaque
objet peut contenir plusieurs propriétés décrivant une donnée.

**Exemple :**

```jsx
const plants = [
  { id: '1ed', name: 'monstera', category: 'classique' },
  { id: '4kk', name: 'yucca', category: 'exterieur' },
];
```

**Dans La maison jungle :**

Chaque objet de `plantList` contient le nom, la catégorie, l'identifiant et
les informations permettant d'afficher les badges d'une plante.

## Prop `key`

**Avec mes mots :**

`key` est un identifiant unique et stable que React demande lorsqu'on
affiche une liste d'éléments. Elle aide React à reconnaître chaque élément
lorsque la liste évolue.

**Exemple :**

```jsx
{plants.map((plant) => (
  <li key={plant.id}>{plant.name}</li>
))}
```

Il vaut mieux utiliser l'identifiant de la donnée plutôt que l'index du
tableau lorsque cela est possible.

## Rendu conditionnel

**Avec mes mots :**

Le rendu conditionnel consiste à afficher un élément seulement lorsqu'une
condition est vraie.

**Exemple avec `&&` :**

```jsx
{plant.isBestSale && <span>🔥</span>}
```

Si `isBestSale` vaut `true`, React affiche le feu. Sinon, il n'affiche
rien.

**Exemple avec un ternaire :**

```jsx
{isOpen ? <p>Ouvert</p> : <p>Fermé</p>}
```

**Dans La maison jungle :**

Le feu et le badge « Soldes » sont affichés uniquement lorsque les
propriétés correspondantes de la plante valent `true`.

**Exemple :**

```jsx
function Header() {
  return <h1>La maison jungle</h1>;
}
```

**Dans Kasa :**

Les composants pourront représenter `Header`, `Banner`, `Card`,
`Collapse` ou `Gallery`.

## Balise autofermante

**Avec mes mots :**

Une balise qui ne contient pas de contenu doit être fermée directement avec
`/>` en JSX.

**Exemple :**

```jsx
<img src={cover} alt={title} />
```

**Dans Kasa :**

Les images des logements utiliseront des balises autofermantes avec un
attribut `alt` pour l'accessibilité.

## Balise `<h1>`

Balise HTML qui représente le titre principal d’une page ou d’une section. Elle donne une structure claire au contenu ; son apparence peut ensuite être modifiée avec du CSS.

**Exemple :**

```html
<h1>La maison jungle</h1>
```

## Expression JavaScript dans le JSX

**Avec mes mots :**

Les accolades `{}` permettent d’utiliser une valeur ou un calcul JavaScript à l’intérieur du JSX affiché par un composant.

**Exemple :**

```jsx
<p>Total : {monsteraPrice + ivyPrice + flowersPrice} €</p>
```

**Dans Kasa :**

Les accolades permettront d’afficher dans la page les informations d’un logement stockées dans des variables.

## Props React

**Avec mes mots :**

Les props sont des données transmises par un composant parent à un composant
enfant. Elles permettent de réutiliser le même composant avec des valeurs
différentes.

**Exemple :**

```jsx
const CareScale = ({ scaleValue, careType }) => {
  return <p>{careType} : niveau {scaleValue}</p>;
};

<CareScale careType="water" scaleValue={2} />
```

**Dans La maison jungle :**

`PlantItem` transmet le type de besoin et son niveau à `CareScale`.

Une prop est envoyée au composant enfant par le composant parent. Le
composant enfant choisit ensuite comment l'utiliser dans son JSX. Les props
sont en lecture seule : l'enfant ne les modifie pas directement.

## Composant `CareScale`

**Avec mes mots :**

`CareScale` est un composant réutilisable qui affiche le niveau d'eau ou de
lumière nécessaire à une plante. Il reçoit `scaleValue` et `careType` en
props, puis affiche une à trois icônes.

**Exemple :**

```jsx
<CareScale careType="light" scaleValue={3} />
```

## Opérateur ternaire

**Avec mes mots :**

L'opérateur ternaire choisit une valeur selon une condition. Il remplace
souvent un petit `if...else` dans du JSX.

**Exemple :**

```jsx
const icon = careType === 'light' ? <img src={Sun} /> : <img src={Water} />;
```

## Serveur de développement

**Avec mes mots :**

Le serveur de développement lance l'application localement et actualise
l'affichage lorsqu'un fichier est enregistré.

**Exemple :**

```bash
npm run dev
```

**Dans La maison jungle :**

Vite sert l'application à l'adresse `http://localhost:5173`.
