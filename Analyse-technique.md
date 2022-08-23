# Architecture 
![image](https://user-images.githubusercontent.com/62069633/181957720-1812cb1c-d83f-436e-8ff5-66c59257eed3.png)

React va, si besoin, discuter grâce à des POST et des GET avec Express JS qui fait le lien avec le backend: NodeJS. Node ira ensuite récupérer, si besoin, des infos dans la base de donné et les renverra avec les autres infos qu'a besoin React.
# Backend

**Express**

1. Justification du choix 

Dans un soucis de facilité et de cohérence du code nous avons décidé de réaliser une application Full-Stack JS. Les deux grands piliers des frameworks Backend JS sont Express et KOA.
Les avantages de KOA:  
- Flexible et personnalisable  
- Intégration de middleware et services tiers facile  
- Léger  

Les avantages d'Express:  
- Minimaliste  
- Très flexible  
- Configuration considérer comme "standard" dans un environnement nodeJs  
- Grande documentation  

Nous avons choisi Express car sa grande documentation et sa popularité nous aiderons dans le développement de notre application. De plus notre application étant relativement simple les nouvelles technologies apporté par KOA ne nous serviront pas.  

2. Organisation du code

├───config
├───middleware
├───models
└───routes

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

Pour le backend nous nous sommes aider de Sequelize qui est un ORM JS pour (entre autre) MySQL. Lorsque la requête arrive nous la traitons dans la route et grâce aux fonctions fournit par Sequelize nous récupérons les informations de la DB et les renvoyons vers le backend


# Base de données : MySQL

1. Justification du choix 

La base de données est faite en MySQL car c'est un gestionnaire de base de données relationnelles qui est populaire et facile d'accès. Il a une documentation qui est assez développée et son utilisation est intuitive et ressemble beaucoup au gestionnaire utilisé en première année.

2. Diagrammes

![image](https://user-images.githubusercontent.com/75579209/185960291-7b39aa58-20c2-490c-89e3-ef39f8cb5507.png)

Les tables sont au nombre de 7, il y a une table pour les users, une pour les cours avec une qui fait la liaison et une pour les commandes avec une qui fait la liaison. Grâce aux tables agenda_users et commande_users on garantit l'atomicité des données.

De plus il y a deux tables, galerie_site et galerie qui stockent les images du site. La galerie sert à garder toutes les images upload sur le server et galerie_site, celles qui sont affichées sur le site.

# Frontend 

## 1. Justification du choix du framework JS

Les trois grands framework frontend sont Vue.js, React et angular.

Avantages Angular:  

Nous avons choisi *React* comme librairie/framework car il est simple d'utilisation, permet de facilement rajouter d'autres librairies si il y a besoins d'étoffé ses fonctionnalités et est le framework sur lequel l'équipe avait le plus d'expérience se qui réduira les "couts".

## 2. Justification du choix pour la mise en oeuvre du CSS (Framework?)

Pour le CSS nous avons décider d'intégrer React-Bootstrap qui nous permet d'intégrer pleins de composant stylisé Bootstrap et notamment le carrousel qui a été utilisé pour l'accueil. 

## 3. Organisation du code

├───public  
└───src  
    ├───assets  
    ├───components  
    ├───pages  
    ├───styles  
    └───tests
Chaque dossier contient  se qu'on attends de lui:  
- le dossier assets contient toutes les photos utilisé  
- le dossier components, tous les composants  
- le dossiers pages, toutes les pages  
- le dossier styles, toutes les pages css  
- le dossier tests, tous les tests du frontend  

Toutes les pages (à l'exception de connexion et inscription) sont constitués de composants et ont leur propre feuilles css (en plus de la feuille index.css qui est responsable du style global).  
 
## 4. Apparence

![image](https://user-images.githubusercontent.com/62069633/181944479-29f2bbfe-32de-47d0-9273-202797daf023.png)
![image](https://user-images.githubusercontent.com/62069633/181944625-902e12b3-f9ad-4bc3-affd-b38d5e6071c4.png)
![image](https://user-images.githubusercontent.com/62069633/181944718-65221e6c-ce0f-412d-b0ef-aa749ccebdc5.png)
![image](https://user-images.githubusercontent.com/62069633/181946192-2d5f97cf-fc7c-4d4f-8367-7655d3b3c744.png)
![image](https://user-images.githubusercontent.com/62069633/181944981-4a6f7cc7-41a4-4f4a-a49a-95b1238b6f30.png)
![image](https://user-images.githubusercontent.com/62069633/181945106-69220b2e-d1fa-4747-bbb9-230be7036ba6.png)

L'entièreté du site est responsive et le style final est relativement proche de celui des maquettes même si plus épurer et plus claire.


## 5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]