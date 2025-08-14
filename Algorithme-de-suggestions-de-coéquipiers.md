# Suggestion de coéquipiers

## Objectif

Proposer à un utilisateur les personnes les plus compatibles pour former une équipe dans un cours donné, en se basant sur leurs préférences déclarées.  
Le système ajuste dynamiquement les poids des critères en fonction de la **variance observée** sur les profils récemment ajoutés aux favoris :  
- Plus la variance d’un critère est faible, plus son poids augmente.  
Aucune logique de rejet n’est actuellement intégrée : une forte compatibilité ne garantit pas forcément un bon fonctionnement en réalité.

---

## Technologies utilisées

- **Base de données locale** pour stocker les préférences, les poids, et l’historique des interactions (`userFavoritesTable`, `suggestionLogsTable`, etc.)  
- **Vecteurs pondérés** représentant les préférences utilisateurs  
- **Similarité cosinus pondérée** pour calculer les scores de compatibilité  
- **Ajustement automatique des poids** basé sur la variance des critères des 5 derniers favoris

---

## Fonctionnement général

### 1. Calcul des compatibilités
Lors de l’appel à `calculateCompatibilitiesForUserInCourse(userId, coursGroupe)` :
- Récupération des préférences et des poids de tous les utilisateurs du groupe (`userPreferencesTable`, `userWeightsTable`)
- Conversion des préférences en vecteurs numériques (`userToVector`)
- Application de la **similarité cosinus pondérée**
- Insertion ou mise à jour du score dans `userCompatibilitiesTable`

---

### 2. Affichage des suggestions
- Récupération via `getCompatibilitiesForUserInCourse(userId, coursGroupe)`
- Résultats triés par score décroissant

---

### 3. Archivage des favoris
Lorsqu’un utilisateur sélectionne un coéquipier :
- Ajout dans `userFavoritesTable`
- Enregistrement de l’action dans `suggestionLogsTable`

---

### 4. Adaptation automatique des poids
Tous les 5 favoris :
- Exécution de `adaptUserWeights(userId, coursGroupe)`
- Calcul de la variance pour chaque critère sur les 5 derniers favoris
- Poids ajustés : plus la variance est faible, plus le poids augmente
- Mise à jour des poids personnalisés dans `userWeightsTable`

---

## Fichiers principaux
- **`DataManipulator.ts`** : contient les fonctions `calculateCompatibilitiesForUserInCourse`, `adaptUserWeights`, `addUserFavorite`, etc.  
- **`schema.ts`** : définit les tables PostgreSQL utilisées dans le système

---

## Tables PostgreSQL utilisées

| Table                  | Description                                                        |
|------------------------|--------------------------------------------------------------------|
| `user_preferences`     | Préférences déclarées d’un utilisateur pour un cours               |
| `user_compatibilities` | Scores de compatibilité entre deux utilisateurs                    |
| `user_weights`         | Poids personnalisés pour chaque critère d’un utilisateur           |
| `suggestion_logs`      | Journal des suggestions acceptées pour adaptation automatique      |
| `user_favorites`       | Historique des favoris choisis par l’utilisateur                   |

---

## Ressources
- [Cosine Similarity](https://www.sciencedirect.com/topics/computer-science/cosine-similarity#:~:text=Cosine%20similarity%20measures%20the%20similarity,document%20similarity%20in%20text%20analysis.)