<img src="https://user-images.githubusercontent.com/143906787/273351956-2f3ca882-c375-48ba-9e39-10cebb44b9d1.JPG">

# TimeTravel, _Toute l'histoire dans votre poche_ Wiki 2 semaine 11
1.[Évolution du concept d’application](https://github.com/celianpth/TimeTravel/wiki/Wiki-2-semaine-11#%C3%A9volution-du-concept-dapplication)

2.[Fonctionnalité](https://github.com/celianpth/TimeTravel/wiki/Wiki-2-semaine-11#fonctionnalit%C3%A9)

3.[Utilisation](https://github.com/celianpth/TimeTravel/wiki/Wiki-2-semaine-11#utilisation)

## Évolution du concept d’application

1.Changement : 

Il est plus judicieux de permettre aux utilisateurs d'importer leurs propres photos plutôt que d'inclure une fonctionnalité de prise de photos dans la barre de menu. C'est particulièrement vrai pour des utilisateurs comme Jean Rossignol, qui préfèrent utiliser une application avec laquelle ils sont déjà familiers. Il suffira de rendre l'importation de photos plus accessible, directement depuis la page dédiée aux monuments.

<img src="https://user-images.githubusercontent.com/143906787/285706293-6dbeac90-0f15-4e27-acb2-623339f48aed.png?">

2.Changement :

La mise en place d'un système de connexion/inscription s'avère indispensable car lors de la création de wireframe nous n'avions pas pensé à réaliser ces deux pages. Ces pages revêtent un rôle central au sein de l'application en offrant à l'utilisateur une expérience plus conviviale. Elles permettent non seulement de définir un nom ou un pseudonyme, facilitant ainsi les échanges avec ses amis au sein de l'application, mais aussi de téléverser des informations supplémentaires sur les monuments de manière plus conviviale, incluant des images, des fichiers audio, du texte, et bien plus encore.

<img src="https://user-images.githubusercontent.com/143906787/285714995-764b1e95-369a-48a7-984e-bd39bf5816e3.jpg?">

3.Changement : 

Lors de l'élaboration des wireframes, nous avons initialement opté pour l'utilisation de Google Maps. Toutefois, afin de garantir le respect des droits d'auteur, nous avons décidé de migrer vers OpenStreetMap pour intégrer des cartes dans notre interface. Cette transition s'aligne parfaitement avec notre engagement envers l'accessibilité, notamment pour les utilisateurs plus âgés, car OpenStreetMap offre une interface conviviale et une expérience de navigation plus intuitive, favorisant ainsi une utilisation aisée par les personnes âgées. En choisissant OpenStreetMap, nous plaçons le confort et la facilité d'utilisation au cœur de notre conception pour offrir une expérience positive à toutes les générations d'utilisateurs.

<img src="https://user-images.githubusercontent.com/143906787/285715056-1dd9f411-1bdd-47c5-ad6b-d87a2cbdfac0.jpg?">

## Fonctionnalité / Journal de conception
**Fonctionnalités déjà développées ou entamées :**
- Interface de connexion, fonctionnel et lié à la base de données
- Interface d'inscription fonctionnel et lié à la base de données
- Interface permettant à l'utilisateur de voir sa position, et de se déplacer à l'aide d'une map intéractive.
- L'utilisateur peut voir certains monuments pré intégrés à l'application, mais la génération automatique de ceux-ci n'est pas encore fonctionnelle
- Un exemple de description d'un monument est présent sur l'application
- Possibilité d'écouter un reportage audio concernant le monument que l'on observe 
- Possibilité de noter un monument à l'aide d'une jauge de 1 à 5 étoiles
- Interface messages/notifications où l'on peut voir toutes nos conversations avec nos amis. Cette page est statique pour le moment, c'est à dire que les données qui y sont ne sont pas encore chargées par la base de données
- Interface de messages privés avec un autre utilisateur. Cette page est aussi statique pour le moment 

**Fonctionnalités à ajouter :**
- Demander l'autorisation à l'utilisateur d'utiliser sa position 
- Charger dynamiquement à l'aide d'une API et d'une localisation tous les monuments aux alentours 
- Possibilité de cliquer sur la map pour afficher la page concernant le monument en question 
- Interface de quizz 
- Charger dynamiquement les discussions et messages privés avec les autres utilisateurs avec la base de données
- Interface permettant d'ajouter un ami 

## Utilisation

Pour l'affichage de la map il faut autoriser dans l'émulateur l'accès à la localisation.