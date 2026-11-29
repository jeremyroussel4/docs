# Révision React

## Les props

Les props sont des valeurs transmises par un composant parent à un
composant enfant.

Dans l'exercice React, `PlantCard` reçoit `name` et `category` :

```jsx
function PlantCard({ name, category }) {
  return (
    <article>
      <h2>{name}</h2>
      <p>{category}</p>
    </article>
  );
}
```

Le parent fournit les valeurs dans la balise du composant :

```jsx
<PlantCard
  name="Monstera"
  category="Plante d'intérieur"
/>
```

`name` et `category` ne sont pas importées. Elles sont transmises par le
parent, reçues par `PlantCard`, puis affichées dans son JSX.

Cette écriture :

```jsx
function PlantCard({ name, category }) {
```

utilise la déstructuration. Elle revient à écrire :

```jsx
function PlantCard(props) {
  return <h2>{props.name}</h2>;
}
```

À retenir :

```text
parent → transmet les props
PlantCard → reçoit les props
PlantCard → affiche les props
```

## Composant, instance et props

`PlantCard` est le nom du composant. Il définit les props dont il a
besoin :

```jsx
function PlantCard({ name, category }) {
```

Dans le composant parent, chaque balise `<PlantCard />` crée une instance
du composant :

```jsx
<PlantCard name="Monstera" category="Tropicale" />
<PlantCard name="Cactus" category="Désertique" />
<PlantCard name="Rose" category="Florale" />
```

Les trois instances utilisent le même composant, mais reçoivent des
valeurs différentes.

```text
PlantCard = composant
<PlantCard ... /> = élément ou instance du composant
name et category = props
"Monstera" et "Tropicale" = valeurs des props
```

Le composant transforme ensuite les valeurs reçues en HTML :

```html
<article>
  <h2>Monstera</h2>
  <p>Tropicale</p>
</article>
```

À retenir :

- le composant définit les props nécessaires ;
- le parent donne les valeurs ;
- chaque balise du composant peut recevoir des valeurs différentes ;
- les données peuvent ensuite venir d'un tableau parcouru avec `map()`.

## Afficher une liste avec `map()`

`plantList` contient plusieurs objets. `map()` parcourt le tableau et
crée une `PlantCard` pour chaque plante :

```jsx
{plantList.map((plant) => (
  <PlantCard
    key={plant.id}
    name={plant.name}
    category={plant.category}
  />
))}
```

`plant` représente l'objet courant. Ses propriétés deviennent les props
de la carte.

`key={plant.id}` donne à React un identifiant stable pour chaque élément
de la liste. La `key` aide React à suivre les cartes ; elle n'est pas
transmise comme une prop à `PlantCard`.

## L'état local avec `useState`

Dans `PlantCard`, `useState` permet de mémoriser si la plante est dans
les favoris :

```jsx
import { useState } from "react";

function PlantCard({ name, category }) {
  const [isFavorite, setIsFavorite] = useState(false);
```

`useState(false)` crée deux éléments :

- `isFavorite` contient la valeur actuelle ;
- `setIsFavorite` demande à React de changer cette valeur ;
- `false` est la valeur initiale.

Au début, la plante n'est donc pas favorite.

Le bouton inverse l'état au clic :

```jsx
<button onClick={() => setIsFavorite(!isFavorite)}>
  {isFavorite ? "Remove from Favorites" : "Add to Favorites"}
</button>
```

Le fonctionnement est le suivant :

```text
isFavorite = false
→ clic
setIsFavorite(true)
→ React réaffiche le composant
→ le texte devient "Remove from Favorites"
```

Un second clic refait l'inverse :

```text
true → false
```

L'expression ternaire choisit le texte du bouton :

```jsx
condition ? valeurSiVrai : valeurSiFaux
```

Ici, le texte dépend de `isFavorite`.

Chaque instance de `PlantCard` possède son propre état. Si neuf cartes
sont créées avec `map()`, cliquer sur une carte ne modifie pas les huit
autres.

À retenir :

- les props viennent du parent et ne sont pas modifiées par l'enfant ;
- l'état local appartient au composant ;
- le setter est la seule manière prévue pour demander une mise à jour ;
- une mise à jour d'état provoque un nouveau rendu du composant ;
- `useState` est un hook React et doit être appelé directement dans le
  composant.

### Le setter fonctionnel

Pour inverser un état, on peut donner une fonction au setter :

```jsx
setIsFavorite((previous) => !previous);
```

`previous` représente la valeur la plus récente de l'état. Le symbole
`!` inverse cette valeur :

```text
false → true
true → false
```

Cette forme est préférable lorsque la nouvelle valeur dépend de la valeur
précédente.

## La prop spéciale `children`

`children` contient le contenu placé entre la balise ouvrante et la
balise fermante d'un composant.

Dans `PlantCard`, elle est reçue comme une prop :

```jsx
function PlantCard({ name, category, children }) {
```

Puis elle est affichée dans le JSX :

```jsx
<article>
  <h2>{name}</h2>
  <p>{category}</p>
  {children}
</article>
```

Le parent peut transmettre du contenu personnalisé :

```jsx
<PlantCard name="Monstera" category="Tropicale">
  <p>Cette plante aime la lumière.</p>
</PlantCard>
```

Le paragraphe devient la valeur de `children`. Le composant reste
réutilisable car chaque parent peut lui transmettre un contenu différent.

Avec `map()`, le parent peut aussi placer `children` dans chaque
composant créé pour chaque objet du tableau :

```jsx
{plantList.map((plant) => (
  <PlantCard key={plant.id} name={plant.name} category={plant.category}>
    <p>Cette plante fait partie de notre sélection.</p>
  </PlantCard>
))}
```

Le même paragraphe est alors transmis à chaque carte. Le contenu peut
aussi dépendre de l'objet courant :

```jsx
{plantList.map((plant) => (
  <PlantCard key={plant.id} name={plant.name} category={plant.category}>
    <p>La catégorie est : {plant.category}</p>
  </PlantCard>
))}
```

La `key` et `children` ont deux rôles différents :

- `key={plant.id}` aide React à suivre chaque élément de la liste ;
- `children` contient le JSX placé entre les balises `PlantCard`.

`children` n'est donc pas une paire clé-valeur et ne dépend pas de la
`key`. C'est une prop spéciale qui permet au parent de transmettre du
contenu à l'intérieur du composant.

## Le rendu conditionnel

Le rendu conditionnel affiche un élément seulement si une condition est
vraie. Dans `PlantCard`, le message des favoris utilise `&&` :

```jsx
{isFavorite && <p>Cette plante est dans vos favoris.</p>}
```

Le message est donc :

```text
isFavorite = false → le message est caché
isFavorite = true  → le message apparaît
```

Le bouton utilise une expression ternaire pour choisir entre deux textes :

```jsx
{isFavorite ? "Remove from Favorites" : "Add to Favorites"}
```

La forme générale est :

```jsx
condition ? valeurSiVrai : valeurSiFaux
```

La différence est simple :

- `condition && contenu` affiche le contenu ou rien ;
- `condition ? vrai : faux` choisit entre deux valeurs.

## Transmettre une fonction du parent à l'enfant

Dans `App`, une fonction peut être créée puis transmise comme une prop :

```jsx
const handleFavorite = (plantName) => {
  console.log(`${plantName} a changé de statut`);
};

<PlantCard onFavoriteChange={handleFavorite} />
```

Dans `PlantCard`, la prop doit porter le même nom :

```jsx
function PlantCard({ name, onFavoriteChange }) {
```

Au clic, l'enfant peut appeler la fonction reçue :

```jsx
function handleFavoriteClick() {
  setIsFavorite((previous) => !previous);
  onFavoriteChange(name);
}
```

Le trajet est :

```text
App crée la fonction
→ App la transmet avec onFavoriteChange
→ PlantCard la reçoit
→ PlantCard l'appelle au clic
→ App exécute console.log
```

`handleFavorite` est le nom de la fonction dans `App`.  
`onFavoriteChange` est le nom de la prop utilisée pour la transmettre.
Les deux noms peuvent être différents, mais le nom transmis et le nom
reçu doivent correspondre.

## Le hook `useEffect`

`useEffect` permet d'exécuter une action après le rendu du composant.
Dans `PlantCard`, il observe le nom de la plante et son état favori :

```jsx
useEffect(() => {
  console.log(`${name} : favori = ${isFavorite}`);
}, [isFavorite, name]);
```

Le premier argument est la fonction à exécuter. Le deuxième argument est
le tableau des dépendances :

```text
[isFavorite, name]
```

L'effet s'exécute :

- après le premier affichage ;
- lorsque `isFavorite` change ;
- lorsque `name` change.

Le tableau indique à React quand l'effet doit être relancé. Sans tableau
de dépendances, l'effet serait relancé après chaque rendu.