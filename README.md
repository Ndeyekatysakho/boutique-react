# boutique-react

Mini-boutique en React et TypeScript : catalogue de produits, recherche, filtre par catégorie et panier.

## Lancer le projet

```bash
npm install
npm run dev
```

## Comparaison des deux ateliers

### 1. Combien de fois appelait-on afficherPanier() ou afficherCatalogue() ?

Dans l'atelier 1 : afficherPanier() était appelée 7 fois et afficherCatalogue() 2 fois. afficherCatalogue était aussi branchée 2 fois sur des événements (recherche et catégorie). Dans l'atelier 2 : aucune, car React met l'écran à jour automatiquement quand un état change.

### 2. Quels fichiers sont identiques, et pourquoi ?

types.ts, catalogue.ts, outils.ts et panier.ts. Ils contiennent les types, les données et les calculs, mais ne touchent pas à l'affichage.

### 3. Un avantage et une difficulté de React

Avantage : l'écran se met à jour tout seul, et chaque partie de la page a son propre composant.

Difficulté : faire passer les fonctions d'un composant à l'autre avec les props, comme onAjouter.