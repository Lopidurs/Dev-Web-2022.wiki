# Description, intérêt et objectif

L'administrateur connecté doit pouvoir avoir accès au compte administrateur pour voir les demandes de devis faites par les utilisateurs connectés et y répondre.
Cela permet au propriétaire du site de voir ses possibles commandes ainsi que leurs description et d'y répondre. La description donne le nom et prénom du client, ses coordonnées, le type de commande, l'occasion, la date désirée pour la récupérer, une courte description et une photo facultative.


# Critères d'acceptation

## Validations fonctionnelles spécifiques à la US

* Lorsque l'administrateur clique sur l'onglet de gestion des devis, celui-ci est redirigé vers la page des devis.
* Lorsque l'administrateur clique sur un devis, il y a une description du devis qui s'affiche.
* Lorsqu'un nouveau devis arrive, l'administrateur peut rafraichir sa page et celui-ci apparaitra.


## Validations génériques

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 50 %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée



# Apparence / Layout

## Emplacement
L'administrateur du site doit se connecter à son compte via le bouton "se connecter" dans l'en-tête du site. Il sera redirigé vers la page de connexion et devra y entrer ses identifiants. Une fois connecté il sera redirigé vers sa page d'administration avec les 4 onglets : Création de cours, Liste des cours, Liste des devis et Liste des clients.
En cliquant sur "Liste des devis", il aura alors la liste des devis affichée.

## Maquettes

* Page de connexion commune à tous les utilisateurs 
<img width="576" alt="connexion" src="https://user-images.githubusercontent.com/75579209/185918313-5502de9d-1009-40ac-829a-aeb3a081fdc0.png">

* Page de liste des devis pour l'administrateur 
<img width="576" alt="devisListe" src="https://user-images.githubusercontent.com/75579209/185918361-7ecce1fd-fb10-434d-a2e6-87c55692eb6b.png">


# Dépendances techniques

## Prérequis

* Le compte administrateur doit être créé
* La page de connexion doit être fonctionnelle


## Utilisation de l'API

* get /commands

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

La db est lue pour afficher les devis des clients sur la page de l'administrateur.

# Découpage en tâches

- Création du frontend de la page d'administration des devis
- Lier la page au reste du site
- Créer le backend et le lier


+ Estimation du temps de réalisation : 3h

