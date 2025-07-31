# Messagerie (Stream Chat)

## Objectif
Permettre aux utilisateurs d'initier une conversation privée avec un autre utilisateur via l'API **Stream Chat**, de manière sécurisée et dynamique.

---

## Technologies utilisées
- **React Native** (Expo)
- **Stream Chat** (`stream-chat` & `stream-chat-expo`)
- **Base de données locale** pour archiver les relations de chat

---

## Fonctionnement général

1. **Connexion à Stream Chat**  
   Lors de l’ouverture de la page de chat, l’utilisateur courant est connecté à Stream Chat grâce à un token de développement (`client.devToken`). Cela permet une configuration rapide sans authentification côté serveur.

2. **Création du channel**  
   - Un ID unique de channel est généré à partir des deux identifiants d’utilisateurs (triés par ordre alphabétique).
   - Un canal de type `messaging` est créé si besoin (si on en a pas déjà un pour cette conversation), puis surveillé (`watch()`).
   - L'autre utilisateur est **temporairement connecté** à Stream pour être ajouté comme membre du canal (cela contourne les restrictions de rôle sur la plateforme de Stream-Chat).

3. **Archivage local**  
   Une fois le channel créé, la combinaison `(userA, userB)` est enregistrée deux fois (dans les deux directions) dans une table locale `userChatArchiveTable` via `addUserChatArchive`.

4. **Affichage du chat**  
   Une fois prêt :
   - Le nom de l’utilisateur contacté s’affiche en haut de la page.
   - Les messages sont rendus avec `<MessageList />` et l’entrée via `<MessageInput />`.

---

## Fichier principal

Le composant principal est situé ici :  
`src/screens/ChatScreen.tsx`

---

## Ressources
- [Documentation officielle Stream Chat](https://getstream.io/chat/docs)
- [Guide d'implémentation Stream Chat](https://getstream.io/chat/docs/react-native/)
- [API Reference](https://getstream.io/chat/docs/javascript/)


---

## Installation

```bash
npm install stream-chat stream-chat-expo

