# Description du fonctionnement du pipeline

Dans le but de maintenir une bonne qualité de code et de publier les artéfacts de compilation, nous avons mis en place un pipeline CI/CD intégré à GitHub actions. Le pipeline est actuellement configuré pour être exécuté à chaque _commit_ sur une branche dont un _Pull request_ est en cours. Les actions à poser sont définies dans `.github/workflows/buildAndroid.yml`

## Linting

À l'aide du fichier .eslintrc.js, une tâche de _linting_ de base est exécutée pour s'assurer qu'il n'y a pas de références vers des modules inexistants et que les fichiers .js, .ts et .stx soient valides. Par souci de rétrocompatibilité, nous effectuons cette étape sur node 18, 20 ainsi que la dernière en vigueur.

D'autres vérifications plus avancées pourront être ajoutées selon les besoins du projet.

## Build

Sur la plateforme EAS, nous compilons le code et créons l'archive .aab du code fourni. En cas d'erreur, le _build_ échouera, ce qui rendra la complétion du _pull request_ impossible.     

> Avec le forfait gratuit de EAS, nous n'avons droit qu'à 30 builds par mois par compte. Après cette limite, la tâche de compilation échouera.      Pour éviter ce problème, dès l'atteinte de la limite, l'équipe suggère de changer de compte (Voir secrets.expo_token) et de project_id dans `app.json`

## Test accès à la base de données

Une tâche s'assure que la base de données est toujours accessible en validant l'URL fourni avec le client de PostGreSQL.

