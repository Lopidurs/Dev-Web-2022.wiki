# Description, intérêt et objectif

L'administrateur du site doit pouvoir gérer les cours présentés afin d'en ajouter pour proposer aux clients les différents cours disponibles. Cela permet d'offrir aux différents clients la possibilité de connaitre les horaires de cours et de facilement s'inscrire avec leur compte.
L'administrateur aura droit à une page de création de cours où il pourra entrer les informations suivantes : 
* Titre
* Date
* Heure de début
* Heure de fin
* Description
* Nombre de places


# Critères d'acceptation

## Validations fonctionnelles spécifiques à la US

* Un cours ne peut pas être créé si tous les champs du formulaire ne sont pas remplis
* L'heure de fin d'un cours ne peut pas être avant l'heure de début
* Une fois le cours ajouté, celui-ci s'affiche dans la liste des cours proposés

## Validations génériques


* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 50 %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée


# Apparence / Layout

## Emplacement

Cette page est réservée à l'administrateur du site, il doit tout d'abord se connecter via la page de connexion commune et entrer ses identifiants. Cette page est accessible en cliquant sur le bouton placé dans le coin supérieur droit du site : "se connecter". Ensuite, une fois sur la page de connexion, il y a le formulaire avec le champ adresse mail et le champ mot de passe à remplir et cliquer sur le bouton "se connecter" en dessous du formulaire.

Une fois connecté, l'administrateur sera redirigé vers sa page d'administration avec les différents onglets qui lui sont réservés : création de cours, liste de cours, liste de devis, liste des clients.

L'onglet de création de cours est le premier qui lui soit proposé. Il pourra alors créer son cours en remplissant le formulaire et valider en cliquant sur le bouton "créer le cours".

## Maquettes

* Depuis n'importe quelle page du site il est possible d'accéder au bouton de connexion en haut à droite : 
<img width="576" alt="base site" src="https://user-images.githubusercontent.com/75579209/185873697-dd376472-fc0a-4cc0-947a-e883b0fd65c6.png">

* Page de connexion où il faut entrer ses identifiants : 
<img width="576" alt="connexion" src="https://user-images.githubusercontent.com/75579209/185873805-d944e0c0-0ee2-4442-b6fc-3cb3fe5d470e.png">

* Page réservée à l'administrateur avec la création du cours : 
<img width="576" alt="créationCours" src="https://user-images.githubusercontent.com/75579209/185873890-b733da8b-d6e4-4cef-b7f9-5f9e18680cdf.png">


# Dépendances techniques

## Prérequis

* La système de compte et la connexion à ceux-ci doit être en place.
* Un compte avec les droits administrateur doit être créé


## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

La base de données est lues pour la connexion au compte administrateur, la page des users est lue avec la colonne d'adresse mail et de mot de passe et ensuite celle des droits accordés.

Ensuite pour la création du cours, le cours est écrit dessus. Un id lui est attribué et les nom, date, heure de début et fin, description et nombre de places sont récupérés du formulaire de création de cours.

# Découpage en tâches

- Création du frontend de la page avec le formulaire
- Implémentation de la page dans le site
- Création du backend et lier avec la base de données

+ Estimation du temps de réalisation

