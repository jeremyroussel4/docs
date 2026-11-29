# Révision pédagogique — Projet Kasa

Ce document reprend le projet Kasa sous forme de questions-réponses. Il
sert à réviser les notions et à vérifier que chaque choix technique est
compris.

> Les réponses peuvent être masquées pendant la révision en lisant d'abord
> uniquement les questions.

## Règle de séparation des projets

### Question — Sur quel projet travaillons-nous ici ?

**Réponse :** Sur le projet **Kasa**, situé dans :

```text
/Users/jeremy/developement/kasa
```

L'exercice React Router situé dans `projets-personnels/exercice` est un
projet différent. Il peut servir de support pédagogique, mais ses fichiers
et ses consignes ne doivent pas être mélangés avec Kasa.

## Étape 0 — Comprendre l'organisation

### Question — Quelle est la différence entre le frontend et le backend ?

**Réponse :**

- Le **frontend** affiche l'interface dans le navigateur.
- Le **backend** fournit les données et répond aux requêtes de l'API.

Dans Kasa, le frontend est dans `kasa/front` et le backend est lancé
séparément avec Docker.

### Question — Quel est le rôle de `src/` ?

**Réponse :** `src/` contient le code source de l'application React :
les composants, les pages, le routeur, les appels API et les styles.

## Étape 1 — Initialiser et lancer React

### Question — Quel est le rôle de `main.jsx` ?

**Réponse :** `main.jsx` est le point d'entrée. Il récupère l'élément
HTML `#root`, puis demande à React d'y afficher `<App />`.

```jsx
createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>,
)
```

### Question — Quel est le rôle de `App.jsx` ?

**Réponse :** `App.jsx` constitue le composant principal de l'application.
Dans Kasa, il affiche le routeur :

```jsx
function App() {
  return <AppRouter />
}
```

### Question — Pourquoi avons-nous supprimé les imports Vite ?

**Réponse :** Vite avait ajouté des images et des composants de
démonstration. Comme ils n'étaient plus utilisés, leurs imports
provoquaient des avertissements ou des erreurs lorsque les fichiers ont
été retirés.

## Étape 2 — Installer et comprendre React Router

### Question — Quel est le rôle de `Router.jsx` ?

**Réponse :** Il centralise les routes Kasa dans un composant séparé.
Cela évite de mélanger la configuration de navigation avec `main.jsx`.

```jsx
<Router>
  <Header />
  <Routes>
    <Route path="/" element={<Home />} />
    <Route path="/housing/:id" element={<Housing />} />
    <Route path="*" element={<Error />} />
  </Routes>
  <Footer />
</Router>
```

### Question — Que signifie `/housing/:id` ?

**Réponse :** `:id` est un paramètre dynamique. La route accepte par
exemple `/housing/abc123` ou `/housing/xyz456`. La page `Housing` pourra
récupérer cette valeur avec `useParams()`.

### Question — Pourquoi utiliser `Link` plutôt que `<a>` ?

**Réponse :** `Link` change la route sans recharger toute la page. C'est
le comportement attendu dans une SPA, une application monopage.

```jsx
<Link to="/">Accueil</Link>
```

### Question — Que signifie `path="*"` ?

**Réponse :** Cette route de secours correspond à toute URL qui ne
correspond à aucune route connue. Elle affiche la page `Error`.

### Question — Pourquoi le Header et le Footer sont-ils autour de `Routes` ?

**Réponse :** Ils forment le layout partagé. Ils restent visibles sur
plusieurs pages, tandis que le contenu entre `Routes` change.

## Étape 2 — Page d'erreur

### Question — Que doit afficher une URL inconnue ?

**Réponse :** Le header, le nombre `404`, un message explicatif, un lien
vers l'accueil et le footer.

### Question — Comment le lien revient-il à l'accueil ?

**Réponse :**

```jsx
<Link to="/">Retourner sur la page d'accueil</Link>
```

`Link` demande à React Router d'afficher la route `/` sans rechargement
complet.

### Question — Pourquoi la page 404 utilise-t-elle une classe spécifique ?

**Réponse :** `className="error-page"` permet de styliser cette page sans
modifier la bannière, les cartes ou les autres pages.

## Étape 3 — Récupérer les logements

### Question — Quelle URL fournit les logements en local ?

**Réponse :**

```text
http://localhost:8080/api/properties
```

Le backend doit être démarré pour que cette URL réponde.

### Question — Pourquoi séparer l'appel API dans `properties.js` ?

**Réponse :** Le module API est responsable de la communication avec le
serveur. La page `Home` orchestre les données et l'affichage, mais ne
contient pas directement tous les détails de la requête.

```js
const API_URL = 'http://localhost:8080/api/properties'

export async function getProperties() {
  const response = await fetch(API_URL)

  if (!response.ok) {
    throw new Error('Impossible de récupérer les logements')
  }

  return response.json()
}
```

### Question — Que font `async` et `await` ?

**Réponse :** `async` indique que la fonction travaille avec une
promesse. `await` attend la réponse avant de continuer. Ici,
`response.json()` transforme le JSON reçu en données JavaScript.

### Question — Pourquoi vérifier `response.ok` ?

**Réponse :** Une requête peut recevoir une réponse HTTP incorrecte.
`response.ok` permet de détecter ce cas et `throw` transmet l'erreur au
composant qui appelle l'API.

## Étape 3 — `Home`, les états et l'effet

### Question — Quels sont les trois états de `Home` ?

**Réponse :**

```jsx
const [properties, setProperties] = useState([])
const [loading, setLoading] = useState(true)
const [error, setError] = useState(null)
```

- `properties` contient les logements ;
- `loading` indique si la requête est en cours ;
- `error` contient l'erreur éventuelle.

### Question — Pourquoi `loading` commence-t-il à `true` ?

**Réponse :** Au premier affichage, les logements n'ont pas encore été
reçus. L'interface affiche donc un message d'attente au lieu d'essayer
de rendre des données absentes.

### Question — Quel est le rôle de `useEffect` ?

**Réponse :** Il déclenche l'appel API après le montage du composant :

```jsx
useEffect(() => {
  getProperties()
    .then((data) => {
      setProperties(data)
      setLoading(false)
    })
    .catch((error) => {
      setError(error)
      setLoading(false)
    })
}, [])
```

Le tableau vide `[]` indique que l'effet est lancé au montage initial,
et non à chaque réaffichage.

### Question — Pourquoi y a-t-il des retours conditionnels ?

**Réponse :**

```jsx
if (loading) {
  return <p>Chargement des logements...</p>
}

if (error) {
  return <p>Une erreur est survenue.</p>
}
```

Ils permettent d'afficher un état adapté avant ou à la place du contenu
normal.

## Étape 3 — `Banner` et `Card`

### Question — Quel est le rôle de `Banner` ?

**Réponse :** `Banner` affiche une bannière réutilisable. Elle reçoit son
texte avec une prop :

```jsx
<Banner title="Chez vous, partout et ailleurs" />
```

Le composant reçoit cette prop et l'affiche :

```jsx
function Banner({ title }) {
  return (
    <section className="banner">
      <h1>{title}</h1>
    </section>
  )
}
```

### Question — Pourquoi l'image de bannière est-elle dans le CSS ?

**Réponse :** `background-image` permet de placer l'image derrière le
contenu de la section. `background-size: cover` recadre l'image pour
remplir la bannière, et le dégradé sombre améliore la lisibilité du
texte.

### Question — Quel est le rôle de `Card` ?

**Réponse :** `Card` affiche un seul logement. Il reçoit l'objet
`property` avec une prop :

```jsx
<Card key={property.id} property={property} />
```

Puis il utilise les données reçues :

```jsx
<h2>{property.title}</h2>
<img src={property.cover} alt={property.title} />
```

### Question — Pourquoi utiliser `map()` dans `Home` ?

**Réponse :** `map()` transforme chaque logement en composant `Card` :

```jsx
{properties.map((property) => (
  <Card key={property.id} property={property} />
))}
```

Le tableau de logements devient donc une liste de composants affichables.

### Question — À quoi sert `key={property.id}` ?

**Réponse :** `key` donne à React un identifiant stable pour chaque
élément de la liste. L'identifiant réel du logement est préférable à la
position dans le tableau.

## Étape 3 — CSS responsive

### Question — Comment la grille s'adapte-t-elle ?

**Réponse :** Sur desktop, la liste utilise trois colonnes :

```css
.property-list {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}
```

Sur mobile, une media query remplace la grille par une seule colonne :

```css
@media (max-width: 768px) {
  .property-list {
    grid-template-columns: 1fr;
  }
}
```

### Question — Pourquoi `App.css` a-t-il été conservé ?

**Réponse :** Il sert maintenant de feuille de styles générale pour
Kasa. Les anciens styles de démonstration Vite ont été remplacés par les
styles du header, de la page, des cartes, de la page 404 et du footer.

### Question — Pourquoi le footer prend-il toute la largeur ?

**Réponse :** `#root` prend toute la largeur de l'écran. Le contenu
interne est limité et centré par des règles de largeur, mais le footer
reste en dehors de cette limite et peut donc occuper toute la fenêtre.

### Question — Pourquoi `white-space: nowrap` est-il utilisé dans le footer ?

**Réponse :** Cette règle empêche le texte `© 2020 Kasa. All rights
reserved` de revenir à la ligne sur mobile.

## Étape 4 — Page À propos et Collapse

### Question — Pourquoi commencer par la page À propos ?

**Réponse :** Elle est plus simple que la page détail : elle utilise une
bannière et plusieurs panneaux repliables, sans galerie ni recherche
d'un logement particulier dans l'API.

### Question — Comment la route `/about` est-elle reliée à la page ?

**Réponse :**

```jsx
import About from '../pages/About/About'

<Route path="/about" element={<About />} />
```

L'import rend le composant disponible et `Route` associe l'URL au
composant.

### Question — Pourquoi créer un composant `Collapse` ?

**Réponse :** Les quatre sections ont le même comportement. Un composant
réutilisable évite de répéter quatre fois la logique d'ouverture et de
fermeture.

### Question — Quelles props reçoit `Collapse` ?

**Réponse :**

```jsx
function Collapse({ title, children }) {
```

`title` contient le titre de la barre. `children` contient le JSX placé
entre les balises ouvrante et fermante du composant.

### Question — Pourquoi `isOpen` commence-t-il à `false` ?

**Réponse :**

```jsx
const [isOpen, setIsOpen] = useState(false)
```

La maquette demande que les panneaux soient fermés au chargement.
`false` représente donc l'état fermé.

### Question — Comment le clic inverse-t-il l'état ?

**Réponse :**

```jsx
onClick={() => setIsOpen((previous) => !previous)}
```

`previous` représente la valeur précédente. `!previous` produit sa
valeur opposée :

```text
false → true → false
```

### Question — Comment le contenu s'ouvre-t-il progressivement ?

**Réponse :** Le contenu reste dans le DOM, mais sa hauteur est réduite
à zéro lorsqu'il est fermé. La classe `collapse--open` change
`grid-template-rows` de `0fr` à `1fr`, et `transition` anime ce changement.

```jsx
<div className="collapse__content">
  <div className="collapse__content-inner">{children}</div>
</div>
```

### Question — Pourquoi utiliser un bouton ?

**Réponse :** Un `<button>` est prévu pour les actions utilisateur. Il
fonctionne naturellement au clavier et peut recevoir `aria-expanded`.

```jsx
<button type="button" aria-expanded={isOpen}>
```

### Question — Pourquoi utiliser `map()` dans `About` ?

**Réponse :** Les quatre sections sont stockées dans un tableau. `map()`
crée un `Collapse` pour chaque objet :

```jsx
{sections.map((section) => (
  <Collapse key={section.title} title={section.title}>
    <p>{section.content}</p>
  </Collapse>
))}
```

### Question — Comment le chevron change-t-il de direction ?

**Réponse :** Le chevron est créé avec des bordures CSS. La classe
`collapse--open`, ajoutée lorsque `isOpen` vaut `true`, applique une
rotation différente. `transition` rend cette rotation progressive.

## Étape 5 — Galerie et fiche logement

### Question — Comment une carte ouvre-t-elle la fiche ?

**Réponse :** `Card` utilise `Link` et construit une URL avec
`property.id` :

```jsx
<Link to={`/housing/${property.id}`}>
```

### Question — Comment `Housing` récupère-t-il l'identifiant ?

**Réponse :** `useParams()` lit la valeur de `:id` dans la route
`/housing/:id`.

### Question — Comment la galerie change-t-elle d'image ?

**Réponse :** `currentIndex` indique l'image affichée. Le bouton suivant
augmente l'index et le bouton précédent le diminue. Le modulo permet de
passer de la dernière image à la première, ou inversement.

### Question — Pourquoi les boutons peuvent-ils être masqués ?

**Réponse :** Une seule image ne nécessite aucune navigation. Le JSX
rend donc les boutons seulement si `pictures.length > 1`.

### Question — Que se passe-t-il avec un identifiant invalide ?

**Réponse :** Si `find()` ne trouve aucun logement, `useNavigate()` envoie
l'utilisateur vers la route d'erreur.

## Vérification de l'étape 5

### Question — Comment vérifier que l'étape 3 est fonctionnelle ?

**Réponse :**

```bash
cd /Users/jeremy/developement/kasa/front
npm run build
npm run lint
```

Il faut aussi vérifier dans le navigateur :

- la bannière et son image ;
- les logements, leurs images et leurs titres ;
- le chargement et le message d'erreur ;
- trois colonnes sur desktop ;
- une colonne sur mobile ;
- le footer ;
- une URL inconnue pour la page 404.

## Déploiement : ce que nous avons compris

### Question — GitHub Pages peut-il lancer le backend ?

**Réponse :** Non. GitHub Pages publie les fichiers statiques du
frontend, mais ne lance pas automatiquement le serveur API.

### Question — Pourquoi `localhost` ne fonctionnera-t-il pas en ligne ?

**Réponse :** Dans un navigateur, `localhost` désigne l'ordinateur qui
consulte le site. Sur GitHub Pages, il ne désignera pas le backend local
du développeur.

### Question — Que faudrait-il pour une vraie version en ligne ?

**Réponse :**

1. construire et publier le frontend ;
2. héberger le backend sur un serveur public ;
3. remplacer l'URL `localhost` par l'URL publique de l'API ;
4. configurer CORS pour autoriser le frontend ;
5. gérer correctement le routage sur l'hébergeur.

## Révision express

1. Quel fichier contient les routes ?
2. Que représente `:id` ?
3. Quel hook déclenche l'appel API ?
4. Quel état contient les logements ?
5. Pourquoi `loading` est-il nécessaire ?
6. Pourquoi `key={property.id}` est-il préférable à `key={index}` ?
7. Quelle différence y a-t-il entre `property` et `key` ?
8. Quel composant affiche un logement ?
9. Quelle route affiche la page 404 ?
10. Pourquoi l'API locale ne fonctionne-t-elle pas directement sur GitHub Pages ?

### Réponses courtes

1. `Router.jsx`.
2. Un paramètre dynamique de l'URL.
3. `useEffect`.
4. `properties`.
5. Pour représenter l'attente de la réponse.
6. L'identifiant reste stable si la liste change.
7. `property` transmet les données ; `key` aide React à suivre la liste.
8. `Card`.
9. `path="*"`.
10. Parce que `localhost` désigne l'ordinateur du visiteur.

## Prochaine étape

La prochaine étape du projet est de vérifier le rendu dans le navigateur,
le responsive et les interactions, puis de préparer les tests unitaires.
