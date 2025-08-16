# Utilisation de Firebase

## Objectif
Firebase est utilisé dans l’application pour deux principales raisons :
1. **Authentification** des utilisateurs (via Firebase Authentication).
2. **Base de données en temps réel**...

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

La communication avec cette base de données se fait grâce au UserPicturesService (find-my-teammates/src/services/UserPicturesService.ts). Ce dernier offre des fonctions permettant de retourner la photo de profil d’un utilisateur en fonction de son identifiant unique et d’enregistrer la photo nouvellement prise d’un utilisateur. Comme l’affichage dans les pages se fait grâce à la photo sous forme base64, la fonction retourne ce format, qui est également celui dans lequel elle est enregistrée sur Firebase.

Pour permettre l’affichage, il faut utiliser une balise de type Image avec un URI spécifiant le base64 de la photo. Le résultat ressemble à ce qui suit :

<Image source={{ uri: data:image/jpeg;base64,${image en base64}}} style={styles.image} />

Du côté de Firebase, notre Realtime Database enregistre les photos sous le format suivant :

{
	Users:{
		1: {
Photo: [photo de profil de l’utilisateur 1 sous forme base64]
		},
		2 : {
			Photo : [photo de profil de l’utilisateur 2 sous forme base64]
		},
		3 :{
			Photo : [photo de profil de l’utilisateur 3 sous forme base64]
		},
		…
}

L’accès à la base de données se fait grâce à la configuration contenue dans le fichier firebaseConfig.ts. 


## Installation
```bash
npm install firebase
```

## Ressources
- [Firebase Auth Documentation](https://firebase.google.com/docs/auth)
- [Firebase Realtime Database](https://firebase.google.com/docs/database)
