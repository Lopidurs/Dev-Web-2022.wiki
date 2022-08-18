# Description, intérêt et objectif

Un utilisateur non connecté du site doit pouvoir se créer un compte client afin de pouvoir demander un devis ou s'inscrire à un cours. Une page d'inscription est accessible depuis toute page du site. Elle demande de remplir un formulaire avec les informations suivantes : 
- Nom
- Prénom
- E-mail
- Numéro de téléphone
- Mot de passe
- Vérification du mot de passe
Une fois le formulaire rempli, l'utilisateur peut cliquer sur le bouton s'inscrire et avoir accès à son compte.


# Critères d'acceptation

[Les éléments qui doivent être validés pour que la US soit considérée comme "DONE"]

## Validations fonctionnelles spécifiques à la US

* La page de connexion est accessible via l'en-tête depuis tout le site.
* Lorsque l'utilisateur remplis les champs d'inscription, son compte est créé et il y a accès avec son adresse mail et son mot de passe.
* Les champs "mot de passe" et "vérification du mot de passe" sont comparés pour vérifier qu'ils sont identiques.
* Lorsque l'utilisateur clique sur le bouton d'inscription et qu'il a oublié de remplir un champ, son formulaire n'est pas envoyé.
* Lorsque l'utilisateur veut se créer un compte à partir d'une adresse mail déjà encodée dans la base de donnée, celui-ci est refusé.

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
Le bouton d'inscription est accessible depuis toutes les pages dans l'en-tête du site pour l'utilisateur non connecté. L'utilisateur est alors redirigé vers la page d'inscription avec le formulaire à remplir.

## Maquettes

* En-tête et bas de page communs à toutes les pages du site. Le bouton "s'inscrire" se trouve en haut à droite et est accessible depuis tout le site.
<img width="576" alt="base site" src="https://user-images.githubusercontent.com/75579209/185354175-aecc8f71-2527-4906-91ba-0cd5844b2826.png">

* Page d'inscription avec le formulaire.
<img width="576" alt="inscription" src="https://user-images.githubusercontent.com/75579209/185369379-3f704aaa-1ccb-47db-bc95-d975a235a205.png">


# Dépendances techniques

## Prérequis

La page d'accueil du site doit être mise en place avec l'en-tête comprenant les boutons de navigation. La base de données doit être créée et reliée au site.

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

La base de données est utilisée en lecture et en écriture. 
* Lecture : dans la table users, la colonne mail est lue pour vérifier que l'adresse mail à ajouter n'est pas encore présente.
* Ecriture : dans la table users, si l'adresse mail est nouvelle, un nouveau compte est créé. Un user_id est donné pour ce compte et les champs last_name, first_name, password, email et phone sont remplis avec les informations récupérées du formulaire. 

# Découpage en tâches

- Créer la page de connexion avec le formulaire
- Relier la page au reste du site via les boutons d'en-tête
- Faire les routes entre la db et le formulaire

+ Estimation du temps de réalisation

