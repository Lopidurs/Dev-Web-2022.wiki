# Description, intérêt et objectif

L'administrateur du site doit pouvoir se connecter sur son compte "admin" afin de gérer les différents paramètres. Il pourra avoir accès à un onglet de création de cours, à la liste des cours proposés, à la liste des devis demandés et à la liste des clients.

Une page de connexion commune aux utilisateurs clients et à l'administrateur est disponible. Les champs de connexion sont ceux de l'adresse email et du mot de passe. Une fois connecté, il est redirigé vers la page d'administration.

# Critères d'acceptation

## Validations fonctionnelles spécifiques à la US

* Etant donné qu'il n'y a qu'un seul administrateur, le compte doit être unique.
* Etant donné que je dois me connecter, une adresse email et un mot de passe me sont demandés et sont vérifiés.
* Etant donné que je suis administrateur, j'ai des droits plus élevés que les clients.


## Validations génériques

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 50 %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée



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

La base de données doit être implémentée avec la table où les comptes sont enregistrés.

## Utilisation de l'API

* /connexion
* get /clients/login
* post /clients/verify

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

Lecture de la database, pour vérifier les identifiants de l'admin. Les colonnes "email" et "password" sont celles qui sont lues.

# Découpage en tâches

- Créer de la page de connexion.
- Créer la page admin.
- Lier la page de connexion au lien de l'en-tête pour qu'elle soit accessible.
- Lier la page admin au reste du site.
- Création du compte "admin" dans la database.

+ Estimation du temps de réalisation : 4h

