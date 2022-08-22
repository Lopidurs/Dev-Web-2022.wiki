# Description, intérêt et objectif

Un utilisateur qui est connecté peut cliquer sur le bouton "Confection". Il est dirigé vers la page de création de devis avec un formulaire à remplir. 

* Type de vêtements souhaités : un menu déroulant divisé en 3 catégories principales avec chaque fois les types de vêtements disponibles : 
   * Homme : Vestes, Gilet, Pantalon, Chemise, Costume 3 pièces et Autre
   * Femme : Robe, Jupe, Chemise/chemiser et Autre
   * Enfant : Autre
* Pour quelle occasion : un menu déroulant avec les différents évènements proposés pour l'utilisation de la création : 
   * Mariage
   * Soirée
   * Déguisement
   * Travail
   * Vie de tous les jours
   * Autre
* Date butoir : la date pour laquelle la création devrait être finie
* Commentaire supplémentaire : un champ de texte pour différents commentaires en plus pour le devis

En plus de cela, l'utilisateur a la possibilité d'ajouter une photo à son devis en la prenant depuis les fichiers stockés sur son appareil.

Grâce à cette page de demande de devis, l'utilisateur peut facilement demander des devis en ligne avec les informations basiques.


# Critères d'acceptation

## Validations fonctionnelles spécifiques à la US

* Le bouton "confection" fonctionne depuis toutes les pages du site et redirige vers la page de devis.
* Les champs du formulaire fonctionnent et coïncident avec le formulaire envoyé.
* Si la date butoir n'est pas renseignée, le formulaire ne s'envoie pas.
* Une photo peut être ajoutée dans le devis.
* La demande de devis est bien envoyée et est liée au compte du client. 

## Validations génériques

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 50 %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée



# Apparence / Layout

## Emplacement
Un utilisateur connecté accède depuis l'en-tête du site à la page de confection via le bouton du même nom. Une fois sur cette page, il a un formulaire pour demander son devis. Il est composé de 4 champs : 
- Type de vêtements souhaité
- Pour quelle occasion
- Date butoire
- Commentaire supplémentaire 
Et il y a la possibilité de rajouter une photo au devis avec un bouton au dessus de l'envoi de la demande.

## Maquettes

* En-tête et pied de site, visible depuis toutes les pages, le bouton qui redirige vers la confection se situe dans l'en-tête : 
<img width="576" alt="base site" src="https://user-images.githubusercontent.com/75579209/185408170-9a079aeb-c6b9-4ad3-91ad-f46300d48e43.png">

* Page de devis avec les champs de formulaire et le bouton envoyer : 
<img width="576" alt="devis" src="https://user-images.githubusercontent.com/75579209/185408464-51435e00-48ae-4f6a-ab6b-d09794935a97.png">


# Dépendances techniques

## Prérequis

La base de données doit être fonctionnelle, avec une table pour les clients, une pour les devis et une liant les clients aux devis.
La possibilité de faire des comptes client doit être implémenté.

## Utilisation de l'API

* /confection

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

Il y a une écriture et lecture sur la base de données. La lecture est faite pour savoir l'id du compte client qui fait la demande de devis et une écriture de la table orders sur les colonnes order_id, type, occasion, date, comment et img. Les informations du formulaire de devis sont ajoutées.

La table orders_users est aussi modifée, avec en écriture l'id du client et l'id de la commande pour que le devis soit relié au client.

# Découpage en tâches

- Création de la page "confection" avec le formulaire
- Lier la page au reste du site
- Créer le backend et le lier à la page

+ Estimation du temps de réalisation : 4h

