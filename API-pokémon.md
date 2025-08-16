# API Pokémon (PokeAPI)

## Objectif
Permettre à l’utilisateur d’associer un **Pokémon** à son profil via le **PokeAPI**, avec :
- **Recherche instantanée** (auto-complétion sur les 151 Pokémon de la première génération),
- **Sélection aléatoire**,
- **Affichage** (nom, image et types).

Cet ajout a été pensé pour ajouter de la personnalité au profil de l'utilisateur et représenter l'inspiration que le design de l'application a qui était de se rapprocher de l'aspect des cartes pokémon.

## Technologies utilisées
- **React Native**
- **Hook personnalisé** `usePokeApi()` (fichier: `src/API/PokeAPI.ts`)
- **PokeAPI** – endpoints API REST publique

## Fonctionnement général

1. **Préchargement de la liste (151)**  
   Au début, `usePokeApi()` appelle  
   `GET https://pokeapi.co/api/v2/pokemon?limit=151`  
   ➜ Remplit `allPokemons` (noms en minuscules) pour la recherche locale.

2. **Recherche**  
   `searchPokemons(query)` filtre `allPokemons` par une chaîne (case-insensitive) et retourne jusqu’à 5 suggestions pour l’auto-complétion.

3. **Sélection aléatoire**  
   `getRandomPokemon()` choisit un nom dans `allPokemons` puis appelle `getPokemon(name)`.

4. **Détails d’un Pokémon**  
   `getPokemon(name)` appelle  
   `GET https://pokeapi.co/api/v2/pokemon/{name}`  
   ➜ Renvoie `{ id, name, image, types[] }` (images issue de celles de PokeAPI), utilisé par le UI.

5. **Intégration UI**  
   - **Sélecteur**: `src/components/EditProfile/PokemonSelector.tsx`  
     - champ de recherche + liste de suggestions  
     - bouton **Aléatoire**  
     - rendu de l’image et des types du Pokémon
   - **Flux profil**: `src/hooks/useProfileData.tsx`  
     - affiche les informations du Pokémon selon la recherche faites ou le pokémon aléatoire trouvé  
     - sauvgarde le nom du pokémon dans le profil de l'utilisateur

## Fichiers principaux
- `src/API/PokeAPI.ts` — Hook usePokeApi (liste, recherche, aléatoire, détail)
- `src/entities/Pokemon.ts` — Interface des données du Pokémon
- `src/components/EditProfile/PokemonSelector.tsx` — Composant du UI sélecteur (recherche + bouton aléatoire + image/types)
- `src/hooks/useProfileData.tsx` — Intégration au profil utilisateur (états, actions, persistance)
- `src/pages/EditProfile.tsx` — Page d’édition avec le composant PokemonSelector

## Ressources
- [PokeAPI](https://pokeapi.co/)