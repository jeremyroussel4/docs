# Aide-mémoire JavaScript

Référence rapide des syntaxes JavaScript modernes (ES6+) : variables, types, chaînes, tableaux, objets, fonctions et asynchronisme.

Source : [JavaScript Cheat Sheet — Coddy](https://coddy.tech/cheat-sheets/javascript) (consultée le 12 novembre 2026 ; page indiquant une mise à jour le 27 mai 2026).

## Variables (`const`, `let`, `var`)

Préférer `const` par défaut, utiliser `let` si la variable doit être réaffectée et éviter `var` dans le nouveau code.

| Usage | Exemple |
|---|---|
| Déclaration réaffectable, portée de bloc | `let count = 0;` |
| Déclaration non réaffectable, portée de bloc | `const name = "Ada";` |
| Déclaration sans valeur initiale | `let result;` |
| Déclarations multiples | `let a = 1, b = 2;` |
| `var` (ancienne syntaxe, portée de fonction) | `var x = 1;` |
| Objet déclaré avec `const` (contenu modifiable) | `const user = {}; user.id = 1;` |

`const` empêche de réaffecter la variable, mais ne rend pas immuables les propriétés de l’objet ou les éléments du tableau qu’elle contient.

## Types de données

| Type / opération | Exemple |
|---|---|
| Nombre | `const n = 42;` |
| Chaîne | `const s = "salut";` |
| Booléen | `const ok = true;` |
| Tableau | `const arr = [1, 2, 3];` |
| Objet | `const obj = { id: 1 };` |
| `null` / `undefined` | `const a = null; let b;` |
| Vérifier le type | `typeof n` |
| Convertir une valeur | `Number("7")`, `String(42)`, `Boolean(0)` |

## Chaînes de caractères

| Opération | Exemple |
|---|---|
| Littéral de gabarit (accolades entourées d’accents graves) | `` `Bonjour ${name}, âge : ${age}` `` |
| Longueur | `text.length` |
| Majuscules / minuscules | `text.toUpperCase()`, `text.toLowerCase()` |
| Retirer les espaces aux extrémités | `text.trim()` |
| Remplacer toutes les occurrences | `text.replaceAll("a", "b")` |
| Découper en tableau | `text.split(",")` |
| Tester la présence d’un texte | `text.includes("js")` |
| Extraire une portion | `text.slice(0, 3)` |

## Tableaux et méthodes courantes

| Opération | Exemple |
|---|---|
| Ajouter / retirer à la fin | `arr.push(4)`, `arr.pop()` |
| Ajouter / retirer au début | `arr.unshift(0)`, `arr.shift()` |
| Transformer chaque élément | `arr.map(x => x * 2)` |
| Garder les éléments qui correspondent | `arr.filter(x => x > 0)` |
| Réduire à une valeur | `arr.reduce((sum, x) => sum + x, 0)` |
| Trouver un élément | `arr.find(x => x.id === 1)` |
| Tester si certains / tous correspondent | `arr.some(f)`, `arr.every(f)` |
| Obtenir l’index / tester la présence | `arr.indexOf(3)`, `arr.includes(3)` |
| Joindre les éléments en chaîne | `arr.join(", ")` |

## Objets

| Opération | Exemple |
|---|---|
| Créer | `const user = { id: 1, name: "Ada" };` |
| Lire une propriété | `user.name`, `user["name"]` |
| Ajouter / modifier une propriété | `user.age = 25;` |
| Supprimer une propriété | `delete user.age;` |
| Obtenir les clés / valeurs | `Object.keys(user)`, `Object.values(user)` |
| Obtenir les paires clé-valeur | `Object.entries(user)` |
| Fusionner des objets | `Object.assign({}, a, b)` |
| Copier superficiellement | `const copy = { ...user };` |

## Conditions et boucles

| Construction | Exemple |
|---|---|
| `if` / `else if` / `else` | `if (x > 0) { /* … */ } else { /* … */ }` |
| Ternaire | `const y = x > 0 ? 1 : 0;` |
| `switch` | `switch (x) { case 1: /* … */ break; }` |
| Boucle `for` | `for (let i = 0; i < 5; i++) { /* … */ }` |
| `for...of` (valeurs) | `for (const item of arr) { /* … */ }` |
| `for...in` (clés) | `for (const key in obj) { /* … */ }` |
| Boucle `while` | `while (x < 10) { /* … */ }` |

## Fonctions et fonctions fléchées

| Forme | Exemple |
|---|---|
| Déclaration de fonction | `function add(a, b) { return a + b; }` |
| Fonction fléchée | `const add = (a, b) => a + b;` |
| Un seul paramètre | `const square = x => x * x;` |
| Aucun paramètre | `const now = () => Date.now();` |
| Paramètre par défaut | `function f(x = 0) { /* … */ }` |
| Paramètres restants | `function f(...args) { /* … */ }` |
| Fonction immédiatement appelée (IIFE) | `(() => { /* … */ })();` |

## Déstructuration et opérateur spread

| Opération | Exemple |
|---|---|
| Déstructurer un tableau | `const [a, b] = arr;` |
| Déstructurer un objet | `const { id, name } = user;` |
| Renommer une propriété | `const { id: userId } = user;` |
| Fournir une valeur par défaut | `const { age = 0 } = user;` |
| Combiner des tableaux | `const all = [...a, ...b];` |
| Copier et modifier un objet | `const next = { ...user, age: 25 };` |
| Récupérer le reste d’un tableau | `const [first, ...rest] = arr;` |

## Promesses et `async` / `await`

| Opération | Exemple |
|---|---|
| Fonction asynchrone | `async function load() { /* … */ }` |
| Attendre une promesse | `const data = await fetch(url);` |
| Enchaîner succès et erreur | `promise.then(res => /* … */).catch(err => /* … */)` |
| Gérer les erreurs avec `await` | `try { await f(); } catch (e) { /* … */ }` |
| Créer une promesse résolue / rejetée | `Promise.resolve(1)`, `Promise.reject(err)` |
| Attendre toutes les promesses | `await Promise.all([a, b])` |
| Attendre la première promesse terminée | `await Promise.race([a, b])` |

## Égalité stricte

Privilégier `===` et `!==` dans presque tous les cas. `==` convertit les types avant la comparaison, ce qui peut produire des résultats surprenants :

```js
0 == "0"  // true : conversion implicite
0 === "0" // false : valeur et type sont comparés
```
