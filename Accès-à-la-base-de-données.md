# Accès à la base de données

## Objectif
Offrir une couche d’accès aux données **simple, typée et sécurisée** pour l’application, basée sur **Drizzle ORM** et une base **PostgreSQL (Neon serverless)**.  
Cette couche encapsule les opérations CRUD sur les entités clés (utilisateurs, compétences, tags, favoris, cours/groupes, etc.) et centralise la configuration (URL de connexion, schéma).

## Technologies utilisées
- **Drizzle ORM** (`drizzle-orm`) – ORM TypeScript minimaliste et typé
- **Driver Neon HTTP** (`drizzle-orm/neon-http` + `@neondatabase/serverless`) – connexion HTTP(s) à PostgreSQL
- **Expo Constants** (`expo-constants`) – injection de `DATABASE_URL` via `app.config.js`
- **TypeScript** – typages statiques pour le schéma et les fonctions d’accès

## Fonctionnement général
1. **Configuration & initialisation**  
   - L’URL de la base est passée via l’**extra** d’Expo :  
     `app.config.js` → `expo.extra.db_url = process.env.DATABASE_URL`  
   - Dans `src/db/DataManipulator.ts`, on crée le client Drizzle à l'aide de `src/services/config.ts`:  
     ```ts
     import { Db } from "@services/config";

     const db = new Db();
     let dbInstance = await db.getDb();
     ```
   - ⚠️ Assure-toi d’avoir `.env` avec `DATABASE_URL=postgresql://neondb_owner:npg_n0piCQFZP8vO@ep-polished-pine-a5ys8bzz-pooler.us-east-2.aws.neon.tech/neondb?sslmode=require`

2. **Schéma des tables**  
   - Le schéma est centralisé dans `src/db/schema.ts` (types générés par Drizzle).
   - Tables : `users`, `user_skills`, `cours_groupes`, `user_cours_groupe`, `user_tags`, `user_favorites`, `schools`, `schools_programs`, `user_chat_archive`, `blocked_users`, `rating`, `user_preferences`, `user_compatibilities`, `suggestion_logs`, `user_weights`.

3. **Couche d’accès (DataManipulator)**  
   - `src/db/DataManipulator.ts` expose des fonctions **pures** pour chaque besoin :  
     - **Lecture** : `getUsers`, `getUser`, `getUserId`, `getUserByFirebaseId`,  
       `getUserSkills`, `getUserTags`, `getUserFavorites`, etc.
     - **Écriture** : `addUser`, `addUserSkill`, `addUserTag`, `addUserFavorite`, etc.
     - **Mise à jour** : `updateUser`, `updateUserCoursGroupe`, etc.
     - **Suppression** : `deleteUser`, `deleteUserSkill`, `deleteUserTag`, etc.
   - Les filtres utilisent les opérateurs Drizzle (`eq`, `and`, `gt`, `gte`, `lt`, `lte`, `ne`), assurant des **requêtes typées** et lisibles.

4. **Auth & identité**  
   - Le lien entre un utilisateur Firebase et la base de données se fait via `user.firebase_uid` (unique).

## Diagramme de classes
```mermaid
classDiagram
  %% Tables principales
  class Users {
    +id PK
    +name
    +dept
    +firebase_uid UNIQUE
    +schoolId FK
  }

  class UserSkills {
    +id PK
    +user_id FK
    +skill
  }

  class UserTags {
    +id PK
    +user_id FK
    +tag
  }

  class UserCoursGroupes {
    +id PK
    +user_id FK
    +cours_groupe
    +team_status
  }

  class UserFavorites {
    +id PK
    +user_id FK
    +user_favorite_id FK
    +relatedUserCourGroupeId
  }

  class Schools {
    +id PK
    +name
  }

  class SchoolsPrograms {
    +id PK
    +school_id FK
    +name
  }

  class UserChatArchive {
    +id PK
    +user_id FK
    +user_chat_id FK
  }

  class BlockedUsers {
    +id PK
    +user_id FK
    +blocked_user_id FK
  }

  class Rating {
    +id PK
    +Rating_user_id FK
    +Rated_user_id FK
    +Rating
  }

  class UserPreferences {
    +id PK
    +user_id FK
    +cours_groupe
  }

  class UserCompatibilities {
    +id PK
    +user_id_1 FK
    +user_id_2 FK
    +cours_groupe
  }

  class SuggestionLogs {
    +id PK
    +user_id FK
    +suggested_user_id FK
  }

  class UserWeights {
    +id PK
    +user_id FK
    +cours_groupe
  }

  %% Relations
  Users "1" --> "0..*" UserSkills
  Users "1" --> "0..*" UserTags
  Users "1" --> "0..*" UserCoursGroupes
  Users "1" --> "0..*" UserFavorites
  Users "1" --> "0..*" UserChatArchive
  Users "1" --> "0..*" BlockedUsers
  Users "1" --> "0..*" Rating
  Users "1" --> "0..*" UserPreferences
  Users "1" --> "0..*" UserCompatibilities
  Users "1" --> "0..*" SuggestionLogs
  Users "1" --> "0..*" UserWeights
  Schools "1" --> "0..*" SchoolsPrograms
  Schools "1" --> "0..*" Users
```

## Fichiers principaux

- `src/db/DataManipulator.ts` – **Toutes** les fonctions d’accès (CRUD, filtres)
- `src/db/schema.ts` – Schéma Drizzle (définition des tables/colonnes)
- `src/services/config.ts` - Config de l'URL de la base de données et de Drizzle
- `drizzle.config.ts` – Config Drizzle Kit (chemin du schéma, dialecte)
- `app.config.js` – Injection de `DATABASE_URL` dans `expo.extra.db_url`
- `.env` – Variables d’environnement (ex. `DATABASE_URL`)

## Installation / Configuration
```bash
# Dépendances DB
npm install drizzle-orm @neondatabase/serverless

# Mettre à jour le schema de DB
npx drizzle-kit push # -> Après avoir mis à jour db/schema

# Studio Drizzle en local
npm run db   # -> ouvre Drizzle Studio (configuré dans package.json)
```
➡️ Après l'exécution de la commande pour Drizzle studio, il est possible d'ouvrir le lien donné. Cela permet d'afficher sur le web les tables ainsi que leurs données.

### .env
```bash
DATABASE_URL=postgresql://neondb_owner:npg_n0piCQFZP8vO@ep-polished-pine-a5ys8bzz-pooler.us-east-2.aws.neon.tech/neondb?sslmode=require
```

## Ressources
- [Drizzle ORM – Docs](https://orm.drizzle.team/docs/overview)
- [Neon Serverless Postgres](https://neon.com/docs/introduction)
- [Expo – Configuration & env](https://docs.expo.dev/workflow/configuration)