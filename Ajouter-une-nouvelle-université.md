**Objectif**

Permettre aux développeurs d'ajouter de nouvelles écoles supportées

___________________________________________
## 1. Obtention d'information

Pour ajouter une nouvelle école dans le système, il faut commencer par obtenir les informations suivantes :

•	Le nom de l’école;

•	Deux ou trois sigles de cours donnés par cette école (incluant le cours et le groupe) pour remplir l’exemple dans la base de données (« LOG210-01, GTI320-02, etc. »)

•	Déterminer une expression régulière correspondant au format du courriel des membres du corps étudiant

•	Déterminer une expression régulière correspondant au format des sigles de cours donnés par cette école (incluant le cours et le groupe)

__________________________________________
## 2. Ajout de l'école
Ensuite, comme le système n’a pas encore de page ou de compte administratif, pour insérer les données, il faut les mettre directement dans la base de données. Il faut donc ouvrir l’interface de la base de données. Pour ce faire, il faut :
1.	Ouvrir le projet dans Visual Studio Code.
2.	Ouvrir un terminal.
3.	Se déplacer dans le dossier `find-my-teammates`.
4.	Exécuter la commande `npm install`.
5.	Exécuter la commande `npm run db`.
6.	Une fois exécutée, la commande affichera un URL local où il est possible de consulter la base de données. Il est à noter que cette base de données n’est pas locale et qu’il n’existe qu’une seule base de données. Comme l’application est en développement, ce n’est pas un problème, mais il faudra remédier à cela lorsque l’application sera aussi en production.
7.	Cliquer sur l’URL pour consulter la base de données.
8.	Naviguer dans la base de données jusqu’à la table `schools`.
9.	Cliquer sur le bouton pour ajouter une nouvelle entrée.
10.	Remplir cette entrée avec les informations obtenues plus tôt. Laisser l’id vide, il sera populé automatiquement.

__________________________________________

## 3. Ajout des programmes de l'école

Finalement, il faudra obtenir les programmes associés à cette école grâce à un script de scraping réalisé avec Puppeteer ([https://pptr.dev/](https://pptr.dev/)). Pour ce faire, il faudra :
1.	Modifier la fonction `populatePrograms` située dans le fichier DBPopulator.ts (`find-my-teammates/src/db/scripts/DBPopulator.ts`). 
2.	Dans ce fichier, il faudra instancier et appeler les fonctions d’un nouveau Scraper, similaire à celui situé dans le fichier ScrapeUqam.ts (`find-my-teammates/src/db/scripts/scrape/ScrapeUqam.ts`). 
3.	Ce script devra obtenir les données relatives aux différents programmes (minimalement le noms, le nombre de crédits et le cycle du programme). Ensuite, il devra insérer ces données dans la table `schools_programs` en s’assurant que ceux-ci soient associés à l’école précédemment insérée.
4.	Une fois le script terminé, il faudra le rouler avec la commande `npm run populate` à partir du dossier `find-my-teammates`.
