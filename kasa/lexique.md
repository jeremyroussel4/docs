

### API

Une API est une interface qui permet à une application de demander ou
d'envoyer des données à un autre programme. Dans Kasa, le frontend demande
la liste des logements à l'endpoint
`http://localhost:8080/api/properties`.

### `fetch`

`fetch` envoie une requête HTTP depuis le navigateur. Il renvoie une
promesse qui sera résolue lorsque le serveur répond.

```js
const response = await fetch(API_URL);
```

Ici, `fetch` contacte l'URL de l'API et `await` attend la réponse avant de
continuer.

### `async` et `await`

Le mot-clé `async` indique qu'une fonction travaille de manière
asynchrone et renvoie une promesse. `await` attend le résultat d'une
promesse dans cette fonction sans bloquer le navigateur.

```js
export async function getProperties() {
  const response = await fetch(API_URL);
  return response.json();
}
```

`getProperties` attend la réponse de l'API, puis convertit le corps JSON
en données JavaScript.

### `response.ok`

`response.ok` indique si la réponse HTTP est considérée comme réussie.
Dans Kasa, on vérifie cette valeur avant de lire les données :

```js
if (!response.ok) {
  throw new Error('Impossible de récupérer les logements');
}
```

Le `throw` transforme la réponse incorrecte en erreur que le composant
`Home` pourra traiter.

### `useEffect`

`useEffect` permet d'exécuter un effet secondaire dans un composant, par
exemple appeler une API après le premier affichage.

```jsx
useEffect(() => {
  getProperties().then((data) => {
    setProperties(data);
    setLoading(false);
  });
}, []);
```

Le tableau vide `[]` indique que cet effet doit être lancé après le
montage initial du composant, et non à chaque réaffichage.

### Bundler

Un bundler est un outil qui prépare et organise les ressources d'une application pour qu'elles puissent être utilisées efficacement par le navigateur.
### État de chargement

Un état de chargement indique que les données ne sont pas encore
disponibles. Dans Kasa, `loading` commence à `true`, puis passe à `false`
lorsque la requête est terminée.

```jsx
if (loading) {
  return <p>Chargement des logements...</p>;
}
```

Le rendu conditionnel évite d'essayer d'afficher les cartes avant la
réception des données.

### État d'erreur

Un état d'erreur mémorise le problème rencontré pendant la requête. Le
bloc `.catch()` reçoit l'erreur et déclenche `setError(error)`. Le
composant peut ensuite afficher un message adapté :

```jsx
if (error) {
  return <p>Une erreur est survenue.</p>;
}
```

### Composant réutilisable

Un composant réutilisable regroupe une interface qui peut être utilisée
plusieurs fois avec des données différentes. Dans Kasa, `Card` décrit une
carte de logement et reçoit le logement à afficher :

```jsx
<Card key={property.id} property={property} />
```

`Home` orchestre la liste, tandis que `Card` se concentre sur l'affichage
d'un seul logement.

### Image dynamique

Un attribut JSX reçoit une expression JavaScript entre accolades. Dans
Kasa, `src` utilise l'URL fournie par l'API et `alt` utilise le titre du
logement :

```jsx
<img src={property.cover} alt={property.title} />
```

Chaque carte affiche ainsi sa propre image et son propre texte.

### CSS responsive

Le CSS responsive adapte l'affichage à la largeur de l'écran. Kasa
utilise une grille de trois colonnes sur desktop, puis une seule colonne
sur mobile avec une media query :

```css
.property-list {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}

@media (max-width: 768px) {
  .property-list {
    grid-template-columns: 1fr;
  }
}
```

La media query remplace la règle desktop lorsque la largeur de l'écran
est inférieure ou égale à `768px`.

### Sass

Sass est une extension de CSS qui ajoute notamment les variables,
l'imbrication et les mixins. Sass est facultatif pour Kasa ; le projet
utilise donc du CSS classique séparé par composant.

### Composant `Collapse`

Un `Collapse` affiche un titre et révèle ou masque un contenu. Il est
réutilisable car son titre et son contenu arrivent par des props.

```jsx
<Collapse title="Description">
  <p>Un logement agréable.</p>
</Collapse>
```

### État booléen d'ouverture

Dans `Collapse`, `false` représente l'état fermé et `true` représente
l'état ouvert :

```jsx
const [isOpen, setIsOpen] = useState(false);
```

### Bascule d'état (*toggle*)

Une bascule inverse une valeur booléenne à chaque clic. Le setter
fonctionnel reçoit la valeur précédente :

```jsx
setIsOpen((previous) => !previous);
```

La séquence est `false → true → false`.

### `aria-expanded`

`aria-expanded` indique aux technologies d'assistance si une zone
contrôlée est ouverte ou fermée :

```jsx
<button type="button" aria-expanded={isOpen}>
  Description
</button>
```

### Chevron CSS

Un chevron peut être créé avec deux bordures d'un élément carré.
`transform: rotate()` change sa direction lorsque le Collapse s'ouvre.

```css
.collapse__chevron {
  border-top: 3px solid #fff;
  border-right: 3px solid #fff;
  transform: rotate(135deg);
}
```

### `transition` CSS

`transition` rend une modification de style progressive. Dans Kasa, elle
adoucit la rotation du chevron :

```css
transition: transform 0.2s ease;
```

### Bouton accessible

Une action d'ouverture doit utiliser un vrai élément `<button>`. Le
navigateur lui donne un comportement clavier standard et
`aria-expanded` décrit son état.

### Animation d'ouverture

Le contenu du `Collapse` reste dans le DOM. CSS anime sa hauteur avec
`grid-template-rows`, de `0fr` à `1fr`, au lieu de l'afficher
instantanément.

```css
.collapse__content {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 0.35s ease;
}

.collapse--open .collapse__content {
  grid-template-rows: 1fr;
}
```

### Galerie

La galerie reçoit un tableau `pictures` et affiche l'image correspondant
à `currentIndex`. Les boutons précédent et suivant modifient cet index.

```jsx
<Gallery pictures={property.pictures} title={property.title} />
```

### Navigation circulaire

L'opérateur `%` permet de revenir au début ou à la fin du tableau :

```js
(currentIndex + 1) % pictures.length
(currentIndex - 1 + pictures.length) % pictures.length
```

### `useParams`

`useParams` récupère le paramètre dynamique de la route. Dans
`/housing/:id`, `id` correspond à l'identifiant présent dans l'URL.

```jsx
const { id } = useParams();
```

### `useNavigate`

`useNavigate` permet de changer de route depuis un composant. Dans Kasa,
il redirige vers la page d'erreur si l'identifiant du logement n'existe
pas.

```jsx
navigate("/error", { replace: true });
```

### `find`

`find` cherche le premier élément qui respecte une condition. `Housing`
l'utilise pour trouver le logement correspondant à l'identifiant de
l'URL.

```js
const selectedProperty = properties.find(
  (propertyItem) => propertyItem.id === id,
);
```


### Single Page Application (SPA)

Une SPA charge l'application principale une fois. Quand l'utilisateur
change de page, React met à jour le contenu affiché sans recharger tout le
document HTML.

### Route

Une route associe un chemin de l'URL à un composant React. Dans
`<Route path="/housing/:id" element={<Housing />} />`, `path` indique le
chemin reconnu et `element` indique le composant à afficher.

### `BrowserRouter`

`BrowserRouter` surveille l'URL du navigateur et permet à React Router de
réagir lorsque cette URL change. Il doit englober les composants qui
utilisent le routage.

```jsx
<BrowserRouter>
  <App />
</BrowserRouter>
```

On peut le renommer en `Router` lors de l'import :

```jsx
import { BrowserRouter as Router } from 'react-router-dom';
```

### `Routes`

`Routes` regroupe les composants `Route`. React Router y cherche la route
qui correspond à l'URL actuelle.

```jsx
<Routes>
  <Route path="/" element={<Home />} />
</Routes>
```

### `Link`

`Link` crée un lien géré par React Router. Il change l'URL et affiche la
route correspondante sans recharger toute l'application.

```jsx
<Link to="/">Accueil</Link>
```

`Link` est préférable à une balise `<a>` pour la navigation interne d'une
SPA.

### Route dynamique

Une route dynamique contient un paramètre précédé de `:`. La valeur peut
changer selon l'URL :

```jsx
<Route path="/housing/:id" element={<Housing />} />
```

Cette route correspond par exemple à `/housing/abc123` et
`/housing/xyz456`.

### `useParams`

`useParams` est un hook React Router qui récupère les paramètres nommés
d'une route dynamique.

```jsx
import { useParams } from 'react-router-dom';

function Housing() {
  const { id } = useParams();
  return <h1>Logement {id}</h1>;
}
```

Pour l'URL `/housing/abc123`, `id` vaut `'abc123'`.

### Route de secours

Une route avec `path="*"` correspond à toutes les URL qui n'ont pas trouvé
de route plus précise. Elle permet d'afficher une page d'erreur :

```jsx
<Route path="*" element={<Error />} />
```

### Layout partagé

Un layout partagé regroupe les éléments présents sur plusieurs pages,
comme le `Header` et le `Footer`. Les routes changent alors principalement
le contenu placé entre ces éléments.

```jsx
<Router>
  <Header />
  <Routes>{/* contenu variable */}</Routes>
  <Footer />
</Router>
```

### Routeur dédié

Un routeur dédié est un composant séparé, par exemple `Router.jsx`, qui
contient la configuration des routes. Cette organisation respecte la
consigne Kasa et évite de mélanger le routage avec le point d'entrée
`main.jsx`.

## Accolades JSX `{}`

Dans le JSX, les accolades évaluent une expression JavaScript et affichent sa valeur. Sans accolades, le contenu est du texte littéral. Une expression peut être une variable, un calcul ou un appel de fonction ; une instruction comme `if` ou `for` ne s’écrit pas directement dans les accolades.

```jsx
const name = 'Ada';
return <p>Hello, {name}!</p>; // Hello, Ada!
```

On crée une constante nommée `name` qui contient `Ada`. Ensuite, la fonction retourne un paragraphe qui affiche « Hello, », la valeur de `name`, puis un point d’exclamation. Le texte « Hello, Ada! » s’affiche.

```jsx
<p>Total: {price * quantity}</p>
<h1>{shout('hello')}</h1>
```

Le premier paragraphe affiche « Total: », puis le résultat de la multiplication de `price` par `quantity`. Ensuite, un titre de niveau 1 affiche la valeur retournée par la fonction `shout`, appelée avec le texte « hello ».

## Attribut dynamique

Un attribut JSX peut recevoir une valeur JavaScript entre accolades. Sans accolades, le contenu entre guillemets est une chaîne de caractères littérale.

```jsx
<p className={level}>Niveau</p>
<p className="{level}">Niveau</p>
```

Dans le premier exemple, `className` reçoit la valeur de `level`. Dans le second, il reçoit le texte `{level}`. D’autres attributs, comme `id` ou `src`, peuvent aussi recevoir une valeur dynamique.

## Booléen et rendu conditionnel

Un booléen vaut `true` ou `false`. Dans un composant React, un état booléen peut servir d’interrupteur : `!isOpen` inverse sa valeur. Une expression ternaire choisit le JSX à afficher ; `null` signifie que rien n’est rendu à cet endroit.

```jsx
const [isOpen, setIsOpen] = useState(false);

<button onClick={() => setIsOpen(!isOpen)}>Menu</button>
{isOpen ? <p>Visible !</p> : null}
```

On crée un état booléen `isOpen`, qui commence à `false`. Le clic sur le bouton inverse sa valeur. Ensuite, l’expression ternaire affiche le paragraphe si `isOpen` vaut `true`, et n’affiche rien à cet endroit si sa valeur est `false`.

`&&` permet aussi d’afficher un élément seulement si une condition est vraie :

```jsx
{isOpen && <p>Visible !</p>}
```

Cette ligne se lit : « Si `isOpen` est vrai, affiche un paragraphe contenant `Visible !`. Sinon, n’affiche rien. »

## Champ de saisie contrôlé

Un champ contrôlé affiche la valeur de l’état avec `value` et met cet état à jour avec `onChange`. Les deux vont ensemble : `value={nick}` affiche la valeur actuelle de `nick`, et `onChange` appelle `setNick` quand le texte change.

```jsx
const [nick, setNick] = useState('');

<input
  id="nick"
  value={nick}
  onChange={(e) => setNick(e.target.value)}
/>
```

Dans `onChange={(e) => setNick(e.target.value)}`, `e` est le paramètre qui reçoit l’événement. `e.target` désigne le champ qui a déclenché l’événement, et `e.target.value` est le texte saisi. Le setter `setNick` transmet ce texte au nouvel état ; React réaffiche alors le champ avec cette valeur.

Voici le même mécanisme dans le composant `App`, lu dans l’ordre du code :

```jsx
import { useState } from 'react';

export default function App() {
  const [nick, setNick] = useState('');
  return (
    <div>
      <input
        id="nick"
        value={nick}
        onChange={(e) => setNick(e.target.value)}
      />
      <button id="clear" onClick={() => setNick('')}>Clear</button>
      <p id="meter">{nick.length} of 12</p>
    </div>
  );
}
```

On importe `useState`. Ensuite, `export default function App()` déclare et exporte le composant `App`. `useState('')` crée l’état `nick`, qui commence avec une chaîne vide, et son setter `setNick`. Le `return` retourne une `div` contenant, dans l’ordre, un champ `input`, un bouton et un paragraphe. Le champ affiche `nick` avec `value` et transmet chaque nouveau texte à `setNick` avec `onChange`. Le bouton appelle `setNick('')` au clic pour vider le champ. Le paragraphe affiche le nombre de caractères avec `nick.length`, puis le texte `of 12`.

## Composant React

Un composant React est une fonction qui retourne du JSX. Son nom commence par une majuscule : `<Header />` désigne un composant, tandis que `<header>` est une balise HTML. React appelle la fonction du composant et affiche ce qu’elle retourne.

Pour verbaliser un extrait, suivre les lignes dans leur ordre et reprendre les noms tels qu’ils sont écrits : `function Header()` déclare la fonction `Header`, `return` introduit ce qu’elle retourne, puis `<h1>` indique la balise du titre.

```jsx
function Header() {
  return <h1>My Blog</h1>;
}
```

## Composition de composants

`App` peut composer une page en plaçant des composants dans son JSX. L’instruction `return` se lit comme la page, de haut en bas. Chaque composant garde son propre balisage.

```jsx
function App() {
  return (
    <div>
      <Title />
      <Content />
      <Footer />
    </div>
  );
}
```

Une fonction nommée `App` retourne une `div` qui contient les composants `Title`, `Content` et `Footer`, dans cet ordre. La page s’affiche en trois parties : le titre, le contenu, puis le pied de page.

## Déstructuration des props

Dans `function Greeting({ name })`, le paramètre reçoit l’objet de props et la déstructuration récupère sa propriété `name`. Le JSX peut ensuite afficher cette valeur avec `{name}`.

```jsx
function Greeting({ name }) {
  return <p>Hello, {name}!</p>;
}

<Greeting name="Ada" />
```

## État React et `useState`

L’état est une valeur que React mémorise pour un composant. `useState` reçoit la valeur initiale et renvoie la valeur actuelle ainsi que sa fonction de mise à jour, appelée setter.

```jsx
import { useState } from 'react';

export default function App() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

Dans `const [count, setCount] = useState(0)`, `0` est la valeur de départ, `count` la valeur actuelle et `setCount` le setter. Le setter reçoit une nouvelle valeur : par exemple `setPoints(points + 5)`, `setPoints(points * 2)` ou `setPoints(0)`. L’expression est évaluée avant que le setter reçoive son résultat.

Chaque appel à `useState` possède un état et un setter indépendants. Il faut utiliser le setter qui correspond à l’état voulu.

```jsx
const [cats, setCats] = useState(0);
const [dogs, setDogs] = useState(0);
```

`setCats` met à jour `cats` et `setDogs` met à jour `dogs`. `setCats(dogs + 1)` est valide, mais met à jour `cats` à partir de `dogs`.

**Règle d’or :** ne modifiez pas directement une variable d’état. Utilisez son setter, par exemple `setCount(5)`, pour demander une mise à jour à React.

## Export par défaut (`export default`)

`export default` rend la fonction principale disponible aux autres fichiers. Dans les exemples Coddy, `App` est le composant exporté par défaut et `main.jsx` l’importe pour l’afficher. Les composants auxiliaires définis dans le même fichier restent internes ; `App` les utilise comme des balises JSX.

```jsx
function Header() {
  return <h1>My Blog</h1>;
}

export default function App() {
  return (
    <div>
      <Header />
    </div>
  );
}
```

## Filtrer et afficher une liste

Dans cet exemple, `tasks` est un tableau d’objets. Chaque objet décrit une tâche avec trois propriétés : `id`, `text` et `done`.

```jsx
export default function App() {
  const tasks = [
    { id: 1, text: 'Learn JSX', done: true },
    { id: 2, text: 'Master props', done: true },
    { id: 3, text: 'Ship the app', done: false },
  ];
  const done = tasks.filter((task) => task.done);

  return (
    <div>
      <h1 id="board">Task Board</h1>
      {done.length > 0 && <span id="badge">{done.length} done</span>}
      <ul id="done-list">
        {done.map((task) => <li key={task.id}>{task.text}</li>)}
      </ul>
    </div>
  );
}
```

On exporte par défaut la fonction `App`. Elle crée le tableau `tasks`, qui contient trois objets décrivant des tâches. Dans chaque objet, `id`, `text` et `done` sont des propriétés : elles donnent respectivement l’identifiant, le texte et l’état terminé ou non de la tâche.

La constante `done` reçoit le résultat de `tasks.filter((task) => task.done)`. `filter` parcourt le tableau et garde les tâches dont la propriété `done` vaut `true`.

Le `return` retourne une `div` avec un titre, un badge conditionnel et une liste. La condition `done.length > 0 &&` affiche le badge seulement si le tableau `done` contient au moins une tâche. Dans le badge, `done.length` affiche le nombre de tâches terminées, suivi du texte `done`.

Enfin, `done.map((task) => ...)` parcourt les tâches terminées et retourne un élément `<li>` pour chacune. Dans `<li>`, `key={task.id}` donne à React l’identifiant de la tâche, et `{task.text}` affiche son texte. Ici, le badge indique `2 done` et la liste affiche `Learn JSX` et `Master props`.

### `filter`

`filter` garde dans un nouveau tableau les éléments qui répondent à la condition donnée. Dans l’exemple complet ci-dessus, `task.done` est la condition : les tâches terminées sont gardées.

### `key` dans une liste

`key` est une prop spéciale qui aide React à reconnaître chaque élément d’une liste d’un rendu à l’autre. Chaque `key` doit être unique dans la liste et rester stable. Dans l’exemple complet ci-dessus, `key={task.id}` donne à chaque élément `<li>` l’identifiant stable de sa tâche. Évitez d’utiliser la position dans le tableau comme `key` si les éléments peuvent être ajoutés, retirés ou déplacés : leur position peut changer.

### `map`

`map` parcourt un tableau et retourne un nouvel élément pour chaque élément parcouru. Dans l’exemple complet ci-dessus, chaque tâche terminée devient un élément de liste `<li>`.

## Fonction helper dans le JSX

Une fonction helper peut être définie au-dessus du composant puis appelée dans le JSX. Les appels de méthode peuvent aussi être écrits dans les accolades.

```jsx
function shout(text) {
  return text.toUpperCase() + '!';
}

function App() {
  return <h1>{shout('hello')}</h1>;
}
```

Une fonction nommée `shout` reçoit un texte et retourne ce texte en majuscules, suivi d’un point d’exclamation. Ensuite, une fonction nommée `App` retourne un titre de niveau 1 contenant le résultat de `shout('hello')`. Le titre « HELLO! » s’affiche.

On peut aussi appeler directement une méthode sur une valeur : `{name.toUpperCase()}`.

## Gestionnaires d’événements React

Un événement est une action, comme un clic ou une modification de champ. Un gestionnaire est la fonction appelée quand cette action se produit. En JSX, `onClick` et `onChange` sont deux attributs qui reçoivent chacun un gestionnaire.

### `onChange` : réagir à un changement

`onChange` reçoit une fonction qui s’exécute quand la valeur d’un champ change. Son paramètre, souvent nommé `e`, reçoit l’événement. `e.target` désigne le champ modifié et `e.target.value` donne sa nouvelle valeur.

```jsx
onChange={(e) => setNick(e.target.value)}
```

Ici, la fonction fléchée transmet le nouveau texte au setter `setNick`. Dans un champ contrôlé, `value={nick}` affiche ensuite l’état mis à jour.

### `onClick` : réagir à un clic

`onClick` reçoit une fonction qui s’exécute quand l’utilisateur clique. La fonction fléchée attend le clic avant d’appeler le setter. Appeler directement `setCount(count + 1)` dans la valeur de `onClick` lancerait la mise à jour pendant le rendu.

```jsx
<button onClick={() => setCount(count + 1)}>+ 1</button>
```

La boucle est : clic, appel du setter, nouveau rendu, nouvelle valeur à l’écran. Plusieurs boutons peuvent avoir des gestionnaires différents qui mettent à jour le même état.

Pour vider un champ, le gestionnaire du bouton peut transmettre une chaîne vide au setter :

```jsx
<button id="clear" onClick={() => setNick('')}>Clear</button>
```

Au clic, `setNick('')` remplace la valeur de `nick` par une chaîne vide. Le champ contrôlé et toute valeur calculée à partir de `nick` sont ensuite mis à jour. `value={nick}` n’est pas nécessaire sur ce bouton : c’est le champ `<input>` qui utilise `value={nick}` pour afficher l’état.

## Instance de composant

Chaque balise `<Star />` utilise le composant `Star`. Une seule définition peut être utilisée plusieurs fois ; chaque utilisation affiche le résultat de cette définition.

```jsx
function Star() {
  return <span>★</span>;
}

function App() {
  return <div><Star /><Star /><Star /></div>;
}
```

Une fonction nommée `Star` retourne un élément `span` contenant une étoile. Ensuite, une fonction nommée `App` retourne une `div` contenant trois instances du composant `Star`. Trois étoiles s’affichent à l’écran.

## Opérateur modulo `%`

L’opérateur `%` donne le reste d’une division. Il peut servir à reconnaître les nombres pairs : quand un nombre divisé par 2 a un reste égal à 0, il est pair.

```js
const numbers = [1, 2, 3, 4];
const evenNumbers = numbers.filter((n) => n % 2 === 0);
```

On crée le tableau `numbers`, puis la constante `evenNumbers` reçoit le résultat du filtrage. `filter` garde chaque nombre `n` dont le reste de la division par 2 est égal à 0. Le nouveau tableau contient donc `2` et `4`.

## JSX

JSX est une syntaxe écrite dans JavaScript pour décrire ce qu’un composant affiche. Ce n’est pas de l’HTML : on écrit `className` au lieu de `class`, on ferme chaque balise, et les attributs d’événement utilisent le camelCase, comme `onClick`.

Un composant retourne un seul élément racine. Quand plusieurs éléments doivent être retournés, on les place dans un élément parent, comme une `div`.

```jsx
function App() {
  return (
    <div>
      <h1>Hello, React!</h1>
      <p id="message">Bienvenue</p>
    </div>
  );
}
```

Une fonction nommée `App` retourne une `div` contenant un titre de niveau 1 avec le texte « Hello, React! », puis un paragraphe d’identifiant `message` avec le texte « Bienvenue ». Ces deux éléments s’affichent l’un sous l’autre.

## Prop spéciale `children`

`children` reçoit le contenu placé entre la balise ouvrante et la balise fermante d’un composant. Le composant englobant fournit le cadre ; le parent fournit le contenu.

```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}

<Card><p>Any content!</p></Card>
```

## Props React

Les props transmettent des valeurs à un composant. Le parent les passe comme des attributs, le composant les reçoit dans son paramètre, puis le JSX peut les afficher. Un même composant peut être réutilisé avec des props différentes.

```jsx
function Product({ name, price }) {
  return <p>{name} costs ${price}</p>;
}

<Product name="Laptop" price={999} />
```

`name="Laptop"` transmet une chaîne de caractères. `price={999}` transmet le nombre `999`. Les guillemets transmettent du texte ; les accolades transmettent une valeur JavaScript.

## Réaffichage React

Quand un setter fourni par `useState` reçoit une nouvelle valeur, React mémorise l’état puis réexécute le composant pour actualiser l’interface. L’état est conservé entre les rendus.

```jsx
const [count, setCount] = useState(0);

<button onClick={() => setCount(count + 1)}>{count}</button>
```

On crée l’état `count`, initialisé à zéro, ainsi que son setter `setCount`. Le bouton affiche la valeur actuelle de `count`. À chaque clic, son gestionnaire ajoute un à cette valeur et React affiche le nouveau nombre.
## Valeur dérivée

Une valeur dérivée est calculée à partir d’une valeur déjà disponible. Ici, `nick.length` compte les caractères de `nick` : il n’est pas nécessaire de créer un deuxième état pour ce nombre.

```jsx
<p id="meter">{nick.length} of 12</p>
```

`{nick.length}` est une expression JavaScript dans le JSX. À chaque mise à jour de `nick`, React réexécute le composant et affiche le nouveau nombre de caractères.

`length` donne aussi le nombre d’éléments d’un tableau. Dans l’exemple « Filtrer et afficher une liste », `done.length` compte les tâches terminées. Cette valeur se lit avec le badge : elle est calculée depuis le tableau `done`, sans être stockée dans un nouvel état.



## Listes, conditions et état

### `map` transforme un tableau en éléments

```jsx
{fruits.map((fruit) => <li key={fruit}>{fruit}</li>)}
```

Une fonction nommée `map` parcourt le tableau `fruits`. Pour chaque fruit, elle retourne un élément `li` qui affiche ce fruit. Chaque élément reçoit une clé `key` unique. React affiche ensuite tous les éléments de la liste.

La liste est dérivée des données : quand le tableau change, React recalcule les éléments affichés.

### Filtrer, puis transformer

```jsx
{numbers
  .filter((n) => n % 2 === 0)
  .map((n) => <li key={n}>{n}</li>)}
```

La méthode `filter` conserve les nombres pour lesquels la condition est vraie, ici les nombres pairs. Ensuite, `map` transforme chaque nombre restant en un élément `li`. React affiche la liste des nombres pairs. Ce modèle sert chaque fois qu’il faut afficher seulement une partie des données.

### Les clés identifient les éléments d’une liste

```jsx
{todos.map((todo) => <li key={todo.id}>{todo.label}</li>)}
```

La méthode `map` parcourt le tableau `todos` et retourne un élément `li` pour chaque tâche. La propriété `todo.id` sert de clé stable et unique. React peut ainsi associer les éléments d’un rendu au suivant, même si la liste change d’ordre. Un identifiant réel est préférable à l’index du tableau, car la position peut changer.

### Ternaire : choisir l’un ou l’autre

```jsx
{isLoggedIn ? 'Welcome back!' : 'Please log in'}
```

Une expression ternaire vérifie d’abord `isLoggedIn`. Si la valeur est vraie, elle affiche « Welcome back! ». Sinon, elle affiche « Please log in ». Un seul des deux côtés apparaît. Les côtés peuvent aussi être des éléments JSX complets.

### `&&` : afficher un élément ou rien

```jsx
{unread > 0 && <span>{unread} new messages</span>}
```

Si `unread` est supérieur à zéro, React affiche un élément `span` contenant le nombre de nouveaux messages. Sinon, rien n’est affiché. Cette écriture revient à un ternaire dont le deuxième cas est `null`.

### `useState` mémorise une valeur

```jsx
const [count, setCount] = useState(0);
```

Dans le composant, on appelle `useState` avec la valeur de départ `0`. La constante `count` contient la valeur actuelle, et `setCount` permet de la modifier. On ne change pas `count` directement : on appelle le setter pour que React mette l’écran à jour.

### Plusieurs états sont indépendants

```jsx
const [cats, setCats] = useState(0);
const [dogs, setDogs] = useState(0);
```

Le premier appel à `useState` crée l’état `cats` et son setter `setCats`. Le second crée séparément l’état `dogs` et son setter `setDogs`. Modifier l’un ne modifie pas l’autre ; chaque setter doit être associé à la bonne valeur.

### Un bouton déclenche une mise à jour

```jsx
<button onClick={() => setCount(count + 1)}>+1</button>
```

On crée un bouton qui affiche « +1 ». Sa propriété `onClick` reçoit une fonction fléchée : elle appelle `setCount` avec `count + 1` quand on clique. React effectue alors un nouveau rendu et affiche la nouvelle valeur. Sans la fonction fléchée, l’appel du setter aurait lieu pendant le rendu.

### Modifier la valeur stockée dans l’état

```jsx
<button onClick={() => setPoints(points + 5)}>Ajouter 5</button>
<button onClick={() => setPoints(points * 2)}>Doubler</button>
<button onClick={() => setPoints(0)}>Réinitialiser</button>
```

Le premier bouton ajoute cinq à `points`, le deuxième multiplie cette valeur par deux et le troisième la remet à zéro. Chaque clic appelle le même setter avec une nouvelle valeur calculée.

### Un état booléen agit comme un interrupteur

```jsx
const [isOpen, setIsOpen] = useState(false);
<button onClick={() => setIsOpen(!isOpen)}>Menu</button>
{isOpen ? <p>Visible!</p> : null}
```

On crée l’état booléen `isOpen`, initialisé à `false`. Le bouton « Menu » inverse cette valeur à chaque clic. Si elle est vraie, React affiche un paragraphe contenant « Visible! » ; si elle est fausse, `null` n’affiche rien.

### Contrôler un champ de saisie

```jsx
const [name, setName] = useState('');
<input value={name} onChange={(e) => setName(e.target.value)} />
```

On crée l’état `name`, initialisé avec une chaîne vide. Le champ affiche cette valeur grâce à `value`. À chaque modification, `onChange` reçoit un événement `e` ; `e.target.value` désigne le texte saisi, que `setName` enregistre dans l’état. React réaffiche ensuite le champ avec cette valeur. Les propriétés `value` et `onChange` fonctionnent ensemble pour garder le champ synchronisé avec l’état.

### L’état peut être affiché ailleurs

```jsx
<p>{name === '' ? 'Type your name' : 'Hello, ' + name + '!'}</p>
```

Le paragraphe vérifie si `name` est vide. Si c’est le cas, il affiche « Type your name ». Sinon, il affiche « Hello, » suivi du nom et d’un point d’exclamation. Le ternaire actualise le message à chaque rendu.

### Calculer une valeur au lieu de la stocker

```jsx
<p>{message.length} characters</p>
```

Le paragraphe affiche la longueur de `message`, suivie du mot « characters ». Cette valeur se calcule à partir de `message`, donc il n’est pas nécessaire de la stocker dans un état séparé : React la recalcule à chaque rendu.

## Composition et transmission des données

### Les props transmettent des données

```jsx
function Greeting({ name }) {
  return <p>Hello, {name}!</p>;
}

<Greeting name="Ada" />
```

Une fonction nommée `Greeting` reçoit un objet contenant la propriété `name`. Elle retourne un paragraphe qui affiche « Hello, », la valeur de `name`, puis un point d’exclamation. Ensuite, le composant est utilisé avec la propriété `name` définie sur `Ada`. Le texte « Hello, Ada! » s’affiche.

### Passer plusieurs props

```jsx
function Product({ name, price }) {
  return <p>{name} costs ${price}</p>;
}

<Product name="Laptop" price={999} />
```

Une fonction nommée `Product` reçoit les propriétés `name` et `price`. Elle retourne un paragraphe qui affiche le nom du produit, puis son prix. Ensuite, nous utilisons `Product` avec le nom « Laptop » et le prix numérique `999`. Les guillemets transmettent une chaîne de caractères ; les accolades transmettent une valeur JavaScript, ici un nombre.

### Réutiliser un composant avec des valeurs différentes

```jsx
<Badge label="New" />
<Badge label="Sale" />
<Badge label="Hot" />
```

Nous utilisons trois fois le composant `Badge`, avec les valeurs « New », « Sale » et « Hot » pour sa propriété `label`. Chaque instance affiche le badge configuré avec sa propre valeur. Une seule définition du composant suffit.

### Composer la page avec plusieurs composants

```jsx
<div>
  <Title />
  <Content />
  <Footer />
</div>
```

La fonction retourne une `div` qui contient les composants `Title`, `Content` et `Footer`, dans cet ordre. Chaque composant représente une partie de la page et contient son propre balisage.

### Recevoir le contenu avec `children`

```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}

<Card><p>Any content!</p></Card>
```

Une fonction nommée `Card` reçoit la propriété `children`. Elle retourne une `div` avec la classe `card`, à l’intérieur de laquelle elle affiche ce contenu. Ensuite, nous utilisons `Card` en lui passant un paragraphe entre ses balises. Le composant fournit le cadre et son parent fournit le contenu.

### Définir des composants dans le même fichier

```jsx
function Welcome() {
  return <h1>Welcome!</h1>;
}

export default function App() {
  return <Welcome />;
}
```

Une fonction nommée `Welcome` retourne un titre de niveau 1 contenant « Welcome! ». Ensuite, nous exportons par défaut une fonction nommée `App`, qui retourne le composant `Welcome`. Le titre s’affiche à l’écran. On peut définir plusieurs composants auxiliaires au-dessus de `App` ; le fichier exporte par défaut le composant principal.

## Rappels JSX

### Un composant est une fonction qui retourne du JSX

```jsx
function Header() {
  return <h1>My Blog</h1>;
}

export default function App() {
  return (
    <div>
      <Header />
    </div>
  );
}
```

Une fonction nommée `Header` retourne un titre de niveau 1 contenant le texte « My Blog ». Ensuite, nous exportons par défaut une fonction nommée `App`, qui retourne une `div` contenant le composant `Header`. Le titre « My Blog » s’affiche à l’écran. Les noms des composants commencent par une majuscule ; React distingue ainsi `<Header />` d’une balise HTML comme `<header>`.

### Les appels de fonction peuvent fournir une valeur au JSX

```jsx
<h1>{shout('hello')}</h1>
```

Le titre de niveau 1 affiche la valeur retournée par l’appel de la fonction `shout`, à laquelle on passe le texte « hello ». Les accolades permettent d’évaluer cet appel dans le JSX.

### JSX ressemble au HTML, avec quelques règles

```jsx
<div className="panel" onClick={handleClick}>
  <input />
  <br />
</div>
```

La fonction retourne une `div` avec la classe `panel` et un gestionnaire `onClick`. Elle contient un champ `input` et une balise `br`. En JSX, on écrit `className` au lieu de `class`, les noms d’attributs comme `onClick` suivent la casse JavaScript, et chaque balise doit être fermée.

### Un seul élément racine

```jsx
return (
  <div>
    <h1>Title</h1>
    <p>Content</p>
  </div>
);
```

La fonction retourne une seule `div` racine, qui contient un titre puis un paragraphe. React reçoit ainsi une seule valeur JSX, et les deux éléments frères peuvent être affichés ensemble.

### Les accolades évaluent une expression JavaScript

```jsx
<p>Total: {price * quantity}</p>
```

Le paragraphe affiche « Total: », puis le résultat de la multiplication de `price` par `quantity`. Les accolades évaluent l’expression JavaScript et insèrent sa valeur dans le texte. Une expression peut être une variable, un calcul ou un appel de fonction ; une instruction comme `if` ou `for` ne s’écrit pas directement entre accolades.

### Les attributs peuvent recevoir une valeur dynamique

```jsx
<p className={level}>Niveau</p>
```

Le paragraphe affiche le texte « Niveau » et reçoit la valeur de `level` pour son attribut `className`. Les accolades transmettent ici une valeur JavaScript à l’attribut. Sans accolades, le contenu entre guillemets serait interprété comme du texte littéral.
