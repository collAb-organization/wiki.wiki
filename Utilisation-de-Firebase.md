# Utilisation de Firebase

## Objectif
Firebase est utilisé dans l’application pour deux principales raisons :
1. **Authentification** des utilisateurs (via Firebase Authentication).
2. **Base de données en temps réel** pour l'enregistrement des photos de profil

## Authentification
### Technologies utilisées
- **Firebase Authentication** (`firebase/auth`) pour gérer l'enregistrement et la connexion
- **Firebase Core** (`firebase/app`) pour initialiser la configuration de Firebase

### Fonctionnement général
1. **Configuration Firebase**
   - `src/config/firebaseConfig.ts` initialise Firebase avec les clés (`apiKey`, `authDomain`, etc.).
   - `const auth = getAuth(app);` est exporté pour être utilisé dans tout le projet.

2. **Inscription** <br>
   - Les méthodes suivantes se retrouvent dans `src/context/AuthProvider.tsx` et sont utilisées dans `src/screens/LoginScreen.tsx`:
     - `createUserWithEmailAndPassword(auth, email, password)` crée un nouvel utilisateur.
     - `signUp(userName, school, userId)` crée un utilisateur qui est inséré dans la table **users** avec l'id généré par firebase (DB PostgreSQL via Drizzle).

3. **Connexion**
   - Méthodes supportées : **email + mot de passe**.
   - La méthode suivante suivante se retrouvent aussi dans `src/context/AuthProvider.tsx` et est utilisée dans `src/screens/LoginScreen.tsx`:
     - `signInWithEmailAndPassword(auth, email, password)` permet d’authentifier un utilisateur.

5. **Gestion de session**
   - La session est sauvegardé dans le hook personnalisé `useAuthenticationContext` se retrouvant dans `src/context/AuthProvider.tsx` qui surveille son état et qui est utilisé dans le reste des pages de l'application

### Fichiers principaux
- `src/config/firebaseConfig.ts` – configuration de Firebase
- `src/authentication/AuthenticationContext.tsx` – provider qui gère l’état de l'utilisateur et qui contient le hook personnalisé `useAuthenticationContext`
- `src/screens/LoginScreen.tsx` – écrans d’authentification

## Base de données temps réel
Les photos des utilisateurs sont enregistrées dans la base de données Realtime Database de Firebase. Ce sont les seules données qui ne se situent pas dans la base de données NeonDB. 

### Fonctionnement général

1. **Communication avec Firebase** <br>
   - Les méthodes suivantes se retrouvent dans `src/services/UserPicturesService.ts` :
     - `getUserPicture(userId)` retourne la photo de profil de l'utilisateur en base64 sous forme de chaîne de caractères.
     - `uploadUserPicture(userId, photoBase64)` insère la photo dans la base de données Realtime Database en l'associant à l'utilisateur.

2. **Structure des données**

Du côté de Firebase, notre Realtime Database enregistre les photos sous le format suivant :


 

    users:{

          1: {

              photo: [photo de profil de l’utilisateur 1 sous forme base64]
          },

          2 : {

              photo : [photo de profil de l’utilisateur 2 sous forme base64]

          },

          …

    }



3. **Affichage des images**

Pour permettre l’affichage, il faut utiliser une balise de type Image avec un URI spécifiant le base64 de la photo. Le résultat ressemble à ce qui suit :

`<Image source={{ uri: data:image/jpeg;base64,${image en base64}}} style={styles.image} />`



### Fichiers principaux
- `src/config/firebaseConfig.ts` – configuration de Firebase
- `src/services/UserPicturesService.ts` – service permettant d'accéder à la base de données Realtime Database

## Installation
```bash
npm install firebase
```

## Ressources
- [Firebase Auth Documentation](https://firebase.google.com/docs/auth)
- [Firebase Realtime Database](https://firebase.google.com/docs/database)
