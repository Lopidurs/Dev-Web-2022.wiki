# Description, intérêt et objectif

L'administrateur du site doit pouvoir se connecter sur son compte "admin" afin de gérer les différents paramètres. Il pourra avoir accès à la liste des devis demandés, à la liste des cours proposés et la modifier.

Une page de connexion commune aux utilisateurs clients et à l'administrateur est disponible. Les champs de connexion sont ceux de l'adresse email et du mot de passe. Une fois connecté, il est redirigé vers la page principale du site.

# Critères d'acceptation

## Validations fonctionnelles spécifiques à la US

* L'administrateur clique sur le bouton "se connecter" et est redirigé vers la page de connexion. Il entre alors ses identifiants et se connecte au compte "admin".
* Il n'y a qu'un seul compte administrateur.
* L'adresse mail et le mot de passe sont vérifiés.
* Les autorisations de l'administrateur sont plus élevées que les clients.


## Validations génériques

[Les critères choisis par votre équipe et applicables à toutes vos US. 

Par ex :

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min XX %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée
* ... ]


# Apparence / Layout

## Emplacement

Pour accéder à la page de connexion il faut cliquer sur le bouton "se connecter" présent à droite dans l'en-tête du site.
L'administrateur sera alors redirigé vers la page de connexion où il devra entrer ses identifiants, adresse mail et mot de passe et cliquer sur le bouton se connecter.

## Maquettes

* En-tête et bas de page communs à toutes les pages du site. Le bouton "se connecter" se trouve en haut à droite et est accessible depuis tout le site.
<img width="576" alt="base site" src="https://user-images.githubusercontent.com/75579209/185354175-aecc8f71-2527-4906-91ba-0cd5844b2826.png">

* Page de connexion au site, commune à l'administrateur et au client non connecté. Il y a deux champs, un pour l'adresse mail et un pour le mot de passe, et un bouton de connexion en dessous de ceux-ci. Une fois connecté, l'utilisateur est redirigé vers la page d'accueil.
<img width="576" alt="connexion" src="https://user-images.githubusercontent.com/75579209/185355956-4ff34cb3-b998-45e9-8cea-ca4593707bc0.png">


# Dépendances techniques

## Prérequis

La base de données doit être implémentée avec la table où les comptes sont enregistrés, ainsi que la page de connexion.

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

Lecture de la database, pour vérifier les identifiants de l'admin. Les colonnes "email" et "password" sont celles qui sont lues.

# Découpage en tâches

- Création du compte "admin" dans la database.

+ Estimation du temps de réalisation

