# Collection

## Objectif
Permettre aux utilisateurs d'ajouter d'autres personnes dans leur liste de favoris. Permet aussi de garder un historique de nos conversations.

---

## Fonctionnalitées proposé
- **Page Favoris**
  - Un appuie rapide sur le carrée de la personne mene au profil de la personne
- **Page Chat**
  - Un appuie rapide sur le carrée de la personne mene a la page de conversation avec cette personne
- **Commun**
  - Un long appuie fais apparaite un menu ou nous pouvons : 
    - Voir le profil/voir la page de conversation
    - Supprimer la personne de sa liste respective
    - Bloquer la personne
---

## Détails importants

1. **Fonctionnalité de blocage**  
   Le blocage est fais a l'interne a l'aide d'une table dans notre base de données. Une persone bloqué est ajouté a la table et ensuite flitrer pour ne plus s'afficher dans la liste de l'utilisateur qui la bloqué. Également la personne qui s'est fais bloqué ne verra plus la personne qui l'a bloqué a aucun endroit dans l'application.

---

## Fichier principal

Les composants principaux sont situés ici :  
`src\pages\Collection.tsx`
`src\components\Menus\ChatContextMenu.tsx`
`src\components\Menus\ContextMenu.tsx`
---


