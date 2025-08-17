# Guide du développeur / wiki de l'application Find My Teammates.

## Démarrer l'application

### Environnement de programmation

Vous aurez besoin de [NodeJS](https://nodejs.org). Nous recommandons la dernière version supportée. Les versions 18 et 20 sont également fonctionnelles avec notre application.

### Installation des dépendances

`cd find-my-teammates`   
`npm i`

### Variables d'environnements (.env)
À la racine du dossier `find-my-teammates`, vous devrez créer le fichier `.env`. Celui-ci devra suivre cette structure :
```
DATABASE_URL=postgresql://neondb_owner:npg_n0piCQFZP8vO@ep-polished-pine-a5ys8bzz-pooler.us-east-2.aws.neon.tech/neondb?sslmode=require
``` 

> Ce wiki étant dans un _repo_ public, nous ne donnerons pas la valeur à mettre ici pour des raisons de sécurité. Pour obtenir la valeur à 
> mettre ici, veuillez contacter les développeurs à une des adresses spécifiées en bas de page.

Une fois ces étapes complétées, vous pourrez démarrer l'application (à partir de find-my-teammates/) à l'aide de la commande suivante :        `npx expo start`

## Création d'un compte
À l'ouverture de l'application, vous devrez créer un compte. Le compte de développeur principal a pour email findmyteammates@gmail.com. Pour obtenir le mot de passe, il faut une fois de plus nous contacter. 



