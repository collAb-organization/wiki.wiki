# Suggestion de coéquipiers

## Objectif

Suggérer à un utilisateur les personnes les plus compatibles pour former une équipe dans un cours donné, en se basant sur leurs préférences déclarées.  
Le système ajuste dynamiquement les poids des critères selon les utilisateurs marqués comme favoris.

---

## Technologies utilisées

- **Base de données locale** pour suivre les interactions utilisateur (`userFavoritesTable`, `suggestionLogsTable`)
- **Vecteurs pondérés** pour représenter les préférences
- **Similarité cosinus pondérée** pour le calcul des scores de compatibilité

---

## Fonctionnement général

### 1. Calcul des compatibilités

Lors de l’appel à `calculateCompatibilitiesForUserInCourse(userId, coursGroupe)` :

- Récupération des préférences et poids de tous les utilisateurs du groupe (`userPreferencesTable`, `userWeightsTable`)
- Transformation des préférences en vecteurs numériques (`userToVector`)
- Calcul de la similarité cosinus pondérée avec moyenne des poids (`weightedCosineSimilarity`)
- Insertion ou mise à jour du score dans `userCompatibilitiesTable`

---

### 2. Affichage des suggestions

- Les suggestions sont récupérées via `getCompatibilitiesForUserInCourse(userId, coursGroupe)`
- Résultats triés par `score` décroissant

---

### 3. Archivage des favoris

Lorsqu’un utilisateur sélectionne un coéquipier :

- Ajout dans `userFavoritesTable`
- Enregistrement dans `suggestionLogsTable`

---

### 4. Adaptation automatique des poids

Tous les 5 favoris :

- Exécution de `adaptUserWeights(userId, coursGroupe)`
- Moyenne des vecteurs de favoris récents
- Mise à jour des poids personnalisés dans `userWeightsTable`

---

## Fichiers principaux

- **`DataManipulator.ts`** : contient les fonctions `calculateCompatibilitiesForUserInCourse`, `adaptUserWeights`, `addUserFavorite`, etc.
- **`schema.ts`** : définit les tables PostgreSQL utilisées dans le système

---

## Tables PostgreSQL utilisées

| Table                  | Description                                                       |
|------------------------|-------------------------------------------------------------------|
| `user_preferences`     | Préférences déclarées d’un utilisateur pour un cours              |
| `user_compatibilities` | Scores de compatibilité entre deux utilisateurs                   |
| `user_weights`         | Poids personnalisés pour chaque critère d’un utilisateur          |
| `suggestion_logs`      | Journal des suggestions acceptées pour adaptation automatique     |
| `user_favorites`       | Historique des favoris choisis par l’utilisateur                  |

---

## Ressources

- [Cosine Similarity](https://www.sciencedirect.com/topics/computer-science/cosine-similarity#:~:text=Cosine%20similarity%20measures%20the%20similarity,document%20similarity%20in%20text%20analysis.)