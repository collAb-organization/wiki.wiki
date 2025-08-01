# Description du fonctionnement du pipeline

Dans le but de maintenir une bonne qualité de code et de publier les artéfacts de compilation, nous avons mis en place un pipeline CI/CD integré à GitHub actions. Le pipeline est actuellement configuré pour être exécuté à chaque _commit_ sur une branche dont un _Pull request_ est en cours. Les actions à poser sont définies dans `.github/workflows/buildAndroid.yml`

## Linting

À l'aide du fichier .eslintrc.js, une tâche de _linting_ de base est exécutée pour s'assurer qu'il n'y a pas de références vers des modules inexistants et que les fichiers .js, .ts et .stx soient valides. Par souci de rétrocompatibilité, nous effectuons cette étape sur node 18, 20 ainsi que la dernière en vigueur.

D'autres vérifications plus avancées pourront être ajoutées selon les besoins du projet.

## Build

Sur la plateforme EAS, nous compilons le code

> Avec le forfait gratuit de EAS, nous avons qu'à 30 builds par mois par compte.

## Test accès à la base de données

Une tâche s'assure que la base de donnée est toujours accessible en validant l'URL fourni avec le client de PostGreSQL.

