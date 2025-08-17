# Améliorations à apporter

Dans le cadre de notre projet de fin d'étude, il y a plusieurs améliorations auxquelles nous avons pensé mais que nous n'avons pas eu l'occasion d'implémenter, faute de temps.

## Mécanisme de déconnexion

Présentement, l'utilisateur se connecte une fois à l'application sur l'appareil de son choix et est obligé d'utiliser ce compte indéfiniment.   Il faut mettre en place un bouton de déconnexion en cas de prêt de l'appareil ou d'un changement d'école ( donc un nouveau compte!).

## Tests

Un des aspects de l'application qui devrait être amélioré est l'implémentation d'une suite de test plus robustes.

### Tests d'intégration

Pour s'assurer de la qualité de l'intégration des différentes parties de l'application dorsale et des API utilisés, il faudrait créer des tests qui s'assurent du bon fonctionnement de :  
* L'accès à la base donnée PostgreSQL  
* L'API Pokemon
* L'algorithme de suggestion de coéquipiers   
* La messagerie   


### Tests unitaires

Il faudrait implémenter des tests pour valider la sortie des fonctions et _hooks_ principaux.

### Tests UI

Il serait assez intéressant de créer des tests style _GUI clicking_ à l'aide d'un module comme Selenium. De cette manière, le flot complet (tel que vu par un utilisateur) de certaines actions clés pourrait être validé à chaque ajout de fonctionnalité.

## Support multi-langues

Sachant que certaines universités québécoises sont anglophones, il faudrait donner la possibilité à l'utilisateur de choisir la langue de l'affichage. Cette fonctionnalité pourrait être réalisée sans trop de difficulté à l'aide du module [i18](https://react.i18next.com).

# Bogues connus

## Utilisation de l'application sur le simulateur

Pour une raison encore inconnue, par moment, l'utilisation du chat sur le simulateur iOS lance une erreur. Ce problème n'a jamais été observé sur les appareils physiques.

Le bouton de retour sur les appareils physiques Android ne semble pas fonctionner, mais fonctionne sur les simulateurs.