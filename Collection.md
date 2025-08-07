# Collection

## Objectif  
Permettre aux utilisateurs d'ajouter d'autres personnes dans leur liste de favoris. Permet aussi de garder un historique de leurs conversations.

---

## Technologies utilisées
- **Base de données locale** pour sauvegarder l’historique des conversations, les favoris et gérer la possibilité de bloquer des utilisateurs

---

## Fonctionnalités proposées  
- **Onglet Favoris**  
  - Un appui rapide sur le carré de la personne mène à son profil.  
- **Onglet Chat**  
  - Un appui rapide sur le carré de la personne mène à la page de conversation avec celle-ci.  
- **Commun**  
  - Un appui long fait apparaître un menu où l’on peut :  
    - Voir le profil / voir la page de conversation  
    - Supprimer la personne de sa liste respective  
    - Bloquer la personne  

---

## Détails importants

1. **Fonctionnalité de blocage**  
   Le blocage est fait a l'interne à l’aide d’une table dans notre base de données. Une personne bloquée est ajoutée à la table, puis filtrée pour ne plus s’afficher dans la liste de l’utilisateur qui l’a bloquée. De plus, la personne qui a été bloquée ne verra plus l’utilisateur qui l’a bloquée, peu importe l’endroit dans l’application.

2. **Historique de chat**  
   L'historique ne conserve pas les conversations elles-mêmes : tout ce qui est lié au chat est géré par Stream-Chat. L'historique en base de données garde uniquement la relation entre les deux utilisateurs. Ainsi, on sait qu’une conversation a eu lieu entre eux, mais c’est la seule information enregistrée dans notre base de données.



---

## Fichier principal

Les composants principaux sont situés ici :  
`src\pages\Collection.tsx`  
`src\components\Menus\ChatContextMenu.tsx`  
`src\components\Menus\ContextMenu.tsx`

---
