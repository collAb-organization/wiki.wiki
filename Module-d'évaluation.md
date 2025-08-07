# Module d'évaluation

## Objectif
Permettre aux utilisateurs d’évaluer leurs coéquipiers sur une échelle de 1 à 5. Cette fonctionnalité permet également de consulter la moyenne des évaluations reçues par chaque utilisateur, afin d’aider à déterminer s’il pourrait être un bon coéquipier.

---

## Technologies utilisées
- **React Native** (Expo)
- **react-native-vector-icons/FontAwesome**
- **Base de données locale** pour sauvegarder les évaluations

---

## Fonctionnement général

1. L'utilisateur se rend sur la page du profil de la personne.
2. Il clique sur le nombre d'étoiles représentant la note.
3. Une fois noté, il doit confirmer qu'il veut bien attribuer cette note puisqu'il ne pourra pas la changer par la suite.
4. La note affichée sur le profil de la personne est une moyenne de toutes les notes.

---

## Fichier principal

Le composant principal est situé ici :  
`src\components\Profile\ProfileView.tsx`

L'affichage de la note se fait sur la page :  
`src\components\Profile.tsx`
---
