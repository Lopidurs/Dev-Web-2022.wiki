# Description, intérêt et objectif

Un utilisateur connecté à son compte personnel doit pouvoir voir les différents cours proposés sur le site et pouvoir s'y inscrire. Les différents cours sont affichés pour tous dans la page de "cours" et l'inscription se fait avec son compte client.

Cela permet à l'administrateur d'avoir des cours proposés chaque semaine avec une inscription facile et rapide pour le client.


# Critères d'acceptation

## Validations fonctionnelles spécifiques à la US

* Les cours sont tous affichés sur la page de cours
* Un utilisateur non connecté ne peut pas s'inscrire à un cours.
* L'inscription est enregistrée après validation.
* Un fois que toutes les places sont prises, un utilisateur ne peut plus s'inscrire au cours.

## Validations génériques

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 50 %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée


# Apparence / Layout

## Emplacement

Pour l'utilisateur connecté, il faut aller sur la page de cours, accessible depuis n'importe quelle page du site via l'en-tête de navigation et le bouton "cours". Une fois dessus, les cours sont affichés avec leurs informations : titre, date, heure de début et de fin, description et nombre de places restantes. Un bouton en dessous de ces informations est affiché pour s'inscrire s'il reste des places.

## Maquettes

* Un utilisateur non connecté peut se connecter en cliquant sur le bouton dans l'en-tête en haut à droite 
<img width="576" alt="base site" src="https://user-images.githubusercontent.com/75579209/185894586-2ea15403-0d93-4918-9eb0-5f0175aa7985.png">

* Page de connexion où il entre ses identifiants
<img width="576" alt="connexion" src="https://user-images.githubusercontent.com/75579209/185894645-5b56a320-019e-48ff-9a2e-7c9c3df7d1aa.png">

* Page des cours accessible depuis tout le site via l'en-tête
<img width="576" alt="cours" src="https://user-images.githubusercontent.com/75579209/185896533-f929ab3e-b882-4fe7-9f62-11e81dec372d.png">



# Dépendances techniques

## Prérequis

* La US06 doit être réalisée pour pouvoir créer un liste de cours
* Les utilisateurs doivent pouvoir être créés.

## Utilisation de l'API

* post /lessons/ins/${props.data.id}

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

Lecture de la db sur la table des cours pour les afficher et écriture pour l'inscription aux cours sur la table de lien entre l'utilisateur et les cours. Cette table ne stocke que les id des users et des cours.

# Découpage en tâches

- Création de la page des cours en frontend
- Ajout de la page sur le reste du site
- Liaison de la page avec la db et le backend

+ Estimation du temps de réalisation : 4h

