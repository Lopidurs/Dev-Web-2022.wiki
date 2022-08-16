[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

L'administrateur du site doit pouvoir se connecter sur son compte "admin" afin de gérer les différents paramètres. Il pourra avoir accès à la liste des devis demandés, à la liste des cours proposés et la modifier.

Une page de connexion commune aux utilisateurs clients et à l'administrateur est disponible. Les champs de connexion sont ceux de l'adresse email et du mot de passe. Une fois connecté, il est redirigé vers la page principale du site.

# Critères d'acceptation

[Les éléments qui doivent être validés pour que la US soit considérée comme "DONE"]

## Validations fonctionnelles spécifiques à la US

* L'administrateur clique sur le bouton "se connecter" et est redirigé vers la page de connexion. Il entre alors ses identifiants et se connecte au compte "admin".
* Il n'y a qu'un seul compte administrateur.
* L'adresse mail et le mot de passe sont vérifiés.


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
[Expliquer comment atteindre cette fonctionnalité en termes de navigation, de connexion, ...]

## Maquettes

[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]

# Dépendances techniques

## Prérequis

La base de données doit être implémentée, ainsi que la page de connexion, frontend et backend.

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

Lecture de la database, pour vérifier les identifiants de l'admin. Les colonnes "email" et "password" sont celles qui sont lues.

# Découpage en tâches

- Tâche 1
- Tâche 2
... 

+ Estimation du temps de réalisation

