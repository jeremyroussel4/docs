

## Accolades JSX `{}`


Les accolades permettent d'insérer une valeur JavaScript ou un calcul dans
du JSX.


```jsx
const total = 33;
const message = <p>Total : {total} €</p>;
```

**Dans Kasa :**

Elles pourront afficher les données d'un logement, comme son titre, son
prix ou sa description.
## API

Interface qui permet à une application de communiquer avec un serveur.


```text
http://localhost:8080/api/properties
```
## Backend

Partie invisible d'une application qui traite les données et répond aux
requêtes du frontend.


```bash
node server.js
```
## Balise `<h1>`

Balise HTML qui représente le titre principal d’une page ou d’une section. Elle donne une structure claire au contenu ; son apparence peut ensuite être modifiée avec du CSS.


```html
<h1>La maison jungle</h1>
```
## Balise autofermante


Une balise qui ne contient pas de contenu doit être fermée directement avec
`/>` en JSX.


```jsx
<img src={cover} alt={title} />
```

**Dans Kasa :**

Les images des logements utiliseront des balises autofermantes avec un
attribut `alt` pour l'accessibilité.
## Bibliothèque et framework


Une bibliothèque fournit des outils que j'appelle quand j'en ai besoin.
Un framework donne davantage de règles et de structure à l'application.
React est généralement présenté comme une bibliothèque.


```jsx
import React from 'react';
```

**Dans Kasa :**

React fournit les composants et le rendu de l'interface ; Vite et React
Router complètent l'organisation technique du projet.
## Build

Version compilée et préparée d'une application.


```bash
npm run build
```
## `className`


`className` est l'attribut JSX qui correspond à l'attribut HTML `class`.
Il permet d'associer une classe CSS à un élément.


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
## Commit

Sauvegarde d'un ensemble de modifications dans l'historique Git.


```bash
git commit -m "Documenter le projet Kasa"
```
## Composant `CareScale`


`CareScale` est un composant réutilisable qui affiche le niveau d'eau ou de
lumière nécessaire à une plante. Il reçoit `scaleValue` et `careType` en
props, puis affiche une à trois icônes.


```jsx
<CareScale careType="light" scaleValue={3} />
```
## Composant contrôlé

Un composant contrôlé est un champ de formulaire dont la valeur est stockée
dans l'état React. `value` affiche l'état dans le champ et `onChange` le met
à jour.

```jsx
const [inputValue, setInputValue] = useState('');

<input
  value={inputValue}
  onChange={(event) => setInputValue(event.target.value)}
/>
```
## Composant React


Un composant est un morceau réutilisable de l'interface. Son nom commence
par une majuscule pour que React le distingue d'une balise HTML.


```jsx
const Greeting = ({ name }) => {
  return <p>Bonjour {name}</p>;
};
```

Un composant est une fonction JavaScript qui reçoit éventuellement des
props et retourne du JSX. Deux composants peuvent être définis dans le même
fichier sans devenir un seul composant pour autant.
## Composition de composants


J'assemble plusieurs composants React pour construire une interface. Un
composant peut afficher d'autres composants dans son JSX.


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
## Conflit Git

Situation dans laquelle Git ne peut pas réunir automatiquement deux
modifications d'un même fichier.


```text
CONFLICT (add/add): Merge conflict in README.md
```
## Constante


Une constante garde une valeur sous un nom. Avec `const`, cette variable
ne peut pas être réassignée après sa création.


```jsx
const price = 33;
const total = price + 10;
```

**Dans Kasa :**

Une constante pourra stocker un prix, un titre ou les données d'un
logement avant leur affichage.
## Dépendance

Package externe dont un projet a besoin pour fonctionner.


```bash
npm install
```
## Déstructuration des props


La déstructuration permet de récupérer directement certaines propriétés d'un
objet dans les paramètres d'une fonction. Dans un composant React,
`({ name })` est une écriture abrégée de `(props)` puis
`const name = props.name`.


```jsx
const Greeting = ({ name }) => {
  return <p>Bonjour {name}</p>;
};
```
## Endpoint

Adresse précise d'une API qui donne accès à une ressource.


```text
/api/properties
```
## État React et `useState`

L'état est une donnée mémorisée par un composant React. `useState` crée une
valeur d'état et une fonction qui permet de la modifier. Quand cette valeur
change, React réaffiche le composant avec la nouvelle valeur.

```jsx
const [inputValue, setInputValue] = useState('');
```
## Événement React

Un événement React permet de déclencher une fonction lorsqu'une action se
produit dans l'interface, comme un clic ou une modification de champ.

`onClick`, `onChange` et `onBlur` sont des événements React. Le nom s'écrit en
camelCase et reçoit une fonction, sans l'exécuter immédiatement.

```jsx
<button onClick={handleClick}>Ajouter</button>
```
## Expression JavaScript dans le JSX


Les accolades `{}` permettent d’utiliser une valeur ou un calcul JavaScript à l’intérieur du JSX affiché par un composant.


```jsx
<p>Total : {monsteraPrice + ivyPrice + flowersPrice} €</p>
```

**Dans Kasa :**

Les accolades permettront d’afficher dans la page les informations d’un logement stockées dans des variables.
## Fragment React `<>...</>`


Un fragment permet de retourner plusieurs éléments JSX sans ajouter une
balise HTML supplémentaire dans la page.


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
## Frontend

Partie visible d'une application, exécutée dans le navigateur.


```text
http://localhost:5173
```
## Gestionnaire d'événement

Un gestionnaire d'événement est une fonction appelée en réaction à une action
de l'utilisateur. Son nom peut commencer par `handle`, comme `handleClick` ou
`handleBlur`.

```jsx
const handleClick = () => {
  console.log('Clic détecté');
};
```

Pour transmettre une valeur à la fonction, on crée une fonction fléchée :

```jsx
<li onClick={() => handleClick(name)}>{name}</li>
```
## Git

Outil qui conserve l'historique des versions d'un projet.


```bash
git status
```
## GitHub

Service en ligne qui héberge un dépôt Git distant.


```text
https://github.com/jeremyroussel4/kasa
```
## `index.html`

Page HTML principale d'une application web. Dans un projet React créé avec
Vite, elle contient notamment l'élément qui accueillera l'application et
charge le fichier JavaScript d'entrée, souvent `src/main.jsx`.


```html
<div id="root"></div>
<script type="module" src="/src/main.jsx"></script>
```
## JSX

Syntaxe qui permet d'écrire une structure ressemblant à du HTML dans du
JavaScript. React l'utilise pour décrire ce qu'un composant doit afficher.
Vite transforme ensuite ce code pour qu'il puisse être exécuté dans le
navigateur.


```jsx
const titre = <h1>Bienvenue sur Kasa</h1>;
```

**Dans Kasa :**

Le JSX servira à décrire l'affichage des pages, des cartes de logements et
des composants réutilisables.
## `main.jsx`

Fichier d'entrée JavaScript d'une application React. Il importe les
composants nécessaires et demande à React d'afficher le composant principal
dans l'élément HTML qui porte généralement l'identifiant `root`.


```jsx
createRoot(document.getElementById('root')).render(<App />);
```
## Méthode `map()`


`map()` parcourt un tableau et crée un nouveau tableau en transformant
chaque élément. En React, elle permet de générer plusieurs éléments JSX à
partir d'une liste de données.


```jsx
const plants = ['monstera', 'yucca'];

const list = plants.map((plant) => <li key={plant}>{plant}</li>);
```

**Dans La maison jungle :**

`map()` permet d'afficher automatiquement chaque plante de
`ShoppingList.jsx` sans répéter manuellement chaque balise `<li>`.
## Méthode `reduce()`


`reduce()` parcourt un tableau et rassemble ses éléments pour produire une
seule valeur. Cette valeur peut être un nombre, une chaîne ou un autre
tableau.


```jsx
const numbers = [1, 2, 3];
const total = numbers.reduce((sum, number) => sum + number, 0);
```

**Dans La maison jungle :**

`reduce()` permet de construire la liste des catégories uniques à partir
des plantes.
## Méthode `toUpperCase()`


Cette méthode transforme tous les caractères d'un texte en majuscules.


```jsx
const shopName = 'kasa';
const title = shopName.toUpperCase();
```

**Dans Kasa :**

Elle pourra formater une information textuelle avant de l'afficher si la
maquette ou les données le demandent.
## Node.js

Environnement qui permet d'exécuter JavaScript en dehors du navigateur,
notamment côté serveur.


```bash
node server.js
```
## npm

Gestionnaire de paquets de Node.js, utilisé pour installer des
dépendances et lancer les scripts d'un projet.


```bash
npm run dev
```

**Dans Kasa :**

`npm` sert à installer les dépendances du frontend et à lancer les scripts
Vite.
## `onBlur`

`onBlur` se déclenche lorsqu'un élément, souvent un champ de formulaire, perd
le focus. Il permet par exemple de vérifier une adresse e-mail lorsque
l'utilisateur quitte le champ.

```jsx
<input onBlur={handleBlur} />
```
## `onChange`

`onChange` se déclenche lorsqu'une valeur saisie dans un champ change. Il
permet de récupérer la nouvelle valeur grâce à `event.target.value`.

```jsx
<input onChange={(event) => setInputValue(event.target.value)} />
```
## Opérateur ternaire

L'opérateur ternaire choisit une valeur selon une condition. Il remplace
souvent un petit `if...else` dans du JSX.


```jsx
const icon = careType === 'light' ? <img src={Sun} /> : <img src={Water} />;
```
## Prop `key`


`key` est un identifiant unique et stable que React demande lorsqu'on
affiche une liste d'éléments. Elle aide React à reconnaître chaque élément
lorsque la liste évolue.


```jsx
{plants.map((plant) => (
  <li key={plant.id}>{plant.name}</li>
))}
```

Il vaut mieux utiliser l'identifiant de la donnée plutôt que l'index du
tableau lorsque cela est possible.
## Prop spéciale `children`


`children` contient tout ce qui est placé entre la balise ouvrante et la
balise fermante d'un composant. C'est une prop spéciale de React : il n'est
pas nécessaire de l'écrire soi-même dans la balise utilisée.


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
## Propagation d'un événement

Lorsqu'un élément situé dans un autre élément reçoit un clic, l'événement
peut remonter vers son parent. C'est pourquoi un clic sur une icône dans
`CareScale` peut aussi déclencher le `onClick` de `PlantItem`.
## Props React


Les props sont des données transmises par un composant parent à un composant
enfant. Elles permettent de réutiliser le même composant avec des valeurs
différentes.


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
## Pull

Commande qui récupère les modifications d'un dépôt distant et tente de
les intégrer dans la branche locale.


```bash
git pull origin main
```
## Push

Commande qui envoie les commits locaux vers un dépôt distant.


```bash
git push origin main
```
## React

Bibliothèque JavaScript utilisée pour construire des interfaces avec des
composants réutilisables.


```jsx
function Welcome() {
  return <h1>Bienvenue sur Kasa</h1>;
}
```

**Dans Kasa :**

React servira à construire les pages et les composants de l'application.
## ReactDOM

Partie de React qui relie les composants React à la page du navigateur.
`createRoot` crée le point d'affichage de l'application, puis `render` y
affiche un composant.


```jsx
import { createRoot } from 'react-dom/client';
```

**Dans Kasa :**

ReactDOM permet de relier l'application React à l'élément `#root` de
`index.html`.
## Rebase

Opération Git qui replace les commits locaux au-dessus d'une autre base.


```bash
git pull --rebase origin main
```
## Remote

Nom donné à un dépôt distant lié au  dépôt local.


```bash
git remote -v
```
## Rendu conditionnel


Le rendu conditionnel consiste à afficher un élément seulement lorsqu'une
condition est vraie.


```jsx
{plant.isBestSale && <span>🔥</span>}
```

Si `isBestSale` vaut `true`, React affiche le feu. Sinon, il n'affiche
rien.


```jsx
{isOpen ? <p>Ouvert</p> : <p>Fermé</p>}
```

**Dans La maison jungle :**

Le feu et le badge « Soldes » sont affichés uniquement lorsque les
propriétés correspondantes de la plante valent `true`.


```jsx
function Header() {
  return <h1>La maison jungle</h1>;
}
```

**Dans Kasa :**

Les composants pourront représenter `Header`, `Banner`, `Card`,
`Collapse` ou `Gallery`.
## Serveur de développement

Le serveur de développement lance l'application localement et actualise
l'affichage lorsqu'un fichier est enregistré.


```bash
npm run dev
```

**Dans La maison jungle :**

Vite sert l'application à l'adresse `http://localhost:5173`.
## SSH

Protocole qui permet de s'authentifier auprès d'un serveur avec une clé.


```text
git@github.com:jeremyroussel4/kasa.git
```
## StackBlitz

Environnement de développement en ligne qui permet de créer ou d'ouvrir un
projet, de modifier ses fichiers et d'en voir le résultat dans un aperçu du
navigateur. Il peut exécuter des projets basés sur Vite directement dans le
navigateur.


```text
Fichiers du projet + éditeur + aperçu de l'application
```
## Tableau d'objets


Un tableau d'objets regroupe plusieurs objets dans une même liste. Chaque
objet peut contenir plusieurs propriétés décrivant une donnée.


```jsx
const plants = [
  { id: '1ed', name: 'monstera', category: 'classique' },
  { id: '4kk', name: 'yucca', category: 'exterieur' },
];
```

**Dans La maison jungle :**

Chaque objet de `plantList` contient le nom, la catégorie, l'identifiant et
les informations permettant d'afficher les badges d'une plante.
## Vite

Outil de développement qui sert l'application pendant qu'on travaille et
prépare les fichiers optimisés pour la mise en production. Sa commande de
création peut aussi générer le squelette initial d'un projet.


```bash
npm create vite@latest
```

**Dans Kasa :**

Vite sert à démarrer le frontend pendant le développement et à préparer
sa version de production.
