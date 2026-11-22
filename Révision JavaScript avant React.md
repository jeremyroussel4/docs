# Révision JavaScript avant React

Petit rappel des bases revues avant de continuer avec le JSX et les composants React.

## Transformer un tableau avec `map`

`map` crée un nouveau tableau en transformant chaque élément.

```js
const nombres = [1, 2, 3];
const doubles = nombres.map((nombre) => nombre * 2);

// [2, 4, 6]
```

## Filtrer un tableau avec `filter`

`filter` garde les éléments pour lesquels la condition renvoie `true`.

```js
const nombres = [1, 2, 3, 4, 5];
const pairs = nombres.filter((nombre) => nombre % 2 === 0);

// [2, 4]
```

Utiliser le nom de la variable directement, sans guillemets ni accents graves.

## Lire les propriétés d'un objet

On peut accéder à une propriété avec le point ou avec la déstructuration :

```js
const logement = { ville: "Lyon", pieces: 3 };

const ville = logement.ville;
const { ville: villeDuLogement, pieces } = logement;
```

Si on veut créer une variable appelée `ville` par déstructuration, écrire `const { ville } = logement;`.

## Fonction fléchée

Une fonction fléchée à retour direct peut s'écrire sur une ligne :

```js
const saluer = (nom) => "Bonjour " + nom;
```

Avec des accents graves, on peut aussi utiliser un gabarit de chaîne :

```js
const saluer = (nom) => `Bonjour ${nom}`;
```

## Promesses, `fetch` et `async` / `await`

`fetch` renvoie immédiatement une promesse. L'appel n'attend pas automatiquement la réponse. `await` attend le résultat à l'intérieur d'une fonction `async`.

```js
async function chargerLogements() {
  const reponse = await fetch("/api/logements");
  const logements = await reponse.json();
  return logements;
}
```

À retenir : `fetch(...)` → promesse ; `await` → attendre son résultat ; `async` → autoriser `await` dans la fonction.

## Importer et exporter

Un export nommé s'importe avec le même nom entre accolades :

```js
// saluer.js
export function saluer(nom) {
  return `Bonjour ${nom}`;
}

// app.js
import { saluer } from "./saluer.js";
```

## À garder en tête

- `map` transforme chaque élément ; `filter` sélectionne des éléments.
- Les noms de variables ne sont pas entourés de guillemets.
- La déstructuration récupère des propriétés : `const { nom } = personne;`.
- `fetch` renvoie une promesse ; `async` et `await` aident à travailler avec le résultat.
- Un export nommé s'importe avec des accolades et `from`.
- Les petites erreurs de syntaxe se corrigent avec la pratique : tu peux continuer React et consolider ces notions en construisant de petits composants.
