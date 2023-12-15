<img src="https://user-images.githubusercontent.com/143906787/273351956-2f3ca882-c375-48ba-9e39-10cebb44b9d1.JPG">

# TimeTravel, _Toute l'histoire dans votre poche_ Wiki ‐ Journal de conception

# TimeTravel, _Toute l'histoire dans votre poche_ Wiki 2 semaine 11
1.[Évolution du concept d’application](https://github.com/celianpth/TimeTravel/wiki/Wiki-2-semaine-11#%C3%A9volution-du-concept-dapplication)

2.[Fonctionnalité](https://github.com/celianpth/TimeTravel/wiki/Wiki-2-semaine-11#fonctionnalit%C3%A9)

3.[Test d'utilisabilité ](https://github.com/celianpth/TimeTravel/wiki/Wiki-%E2%80%90-Journal-de-conception#test-dutilisabilit%C3%A9)

## Évolution du concept d’application

1.Changement : 

Il est plus judicieux de permettre aux utilisateurs d'importer leurs propres photos plutôt que d'inclure une fonctionnalité de prise de photos dans la barre de menu. C'est particulièrement vrai pour des utilisateurs comme Jean Rossignol, qui préfèrent utiliser une application avec laquelle ils sont déjà familiers. Il suffira de rendre l'importation de photos plus accessible, directement depuis la page dédiée aux monuments.

<img src="https://user-images.githubusercontent.com/143906787/285706293-6dbeac90-0f15-4e27-acb2-623339f48aed.png?">

2.Changement :

La mise en place d'un système de connexion/inscription s'avère indispensable car lors de la création de wireframe nous n'avions pas pensé à réaliser ces deux pages. Ces pages revêtent un rôle central au sein de l'application en offrant à l'utilisateur une expérience plus conviviale. Elles permettent non seulement de définir un nom ou un pseudonyme, facilitant ainsi les échanges avec ses amis au sein de l'application, mais aussi de téléverser des informations supplémentaires sur les monuments de manière plus conviviale, incluant des images, des fichiers audio, du texte, et bien plus encore.

<img src="https://user-images.githubusercontent.com/143906787/290873056-d243afa3-b301-40f4-9214-ad0bb74a77bf.jpg?">

3.Changement : 

Lors de l'élaboration des wireframes, nous avons initialement opté pour l'utilisation de Google Maps. Toutefois, afin de garantir le respect des droits d'auteur, nous avons décidé de migrer vers OpenStreetMap pour intégrer des cartes dans notre interface. Cette transition s'aligne parfaitement avec notre engagement envers l'accessibilité, notamment pour les utilisateurs plus âgés, car OpenStreetMap offre une interface conviviale et une expérience de navigation plus intuitive, favorisant ainsi une utilisation aisée par les personnes âgées. En choisissant OpenStreetMap, nous plaçons le confort et la facilité d'utilisation au cœur de notre conception pour offrir une expérience positive à toutes les générations d'utilisateurs.

<img src="https://user-images.githubusercontent.com/143906787/290872812-923699b0-5127-47f7-90d0-1ed7f82028e9.jpg?">

## Fonctionnalité / Journal de conception
**Fonctionnalités déjà développées ou entamées :**
- Interface de connexion, fonctionnel et lié à la base de données (Firebase authentification il y a aussi une gestion des erreurs)
- Interface d'inscription fonctionnel et lié à la base de données (Firebase authentification il y a aussi une gestion des erreurs)
- Interface permettant à l'utilisateur de voir sa position, et de se déplacer à l'aide d'une map interactive. (Openstreetmap)
- L'utilisateur peut voir certains monuments pré intégrés à l'application, et généré une page Monument.
- Un exemple de description d'un monument est présent sur l'application
- Possibilité d'écouter un reportage audio concernant le monument que l'on observe 
- Possibilité de noter un monument à l'aide d'une jauge de 1 à 5 étoiles
- Interface messages/notifications où l'on peut voir toutes nos conversations avec nos amis. Cette page est statique pour le moment, c'est à dire que les données qui y sont ne sont pas encore chargées par la base de données
- Interface de messages privés avec un autre utilisateur. Cette page est aussi statique pour le moment
- Demander l'autorisation à l'utilisateur d'utiliser sa position 
- Possibilité de cliquer sur la map pour afficher la page concernant le monument en question  

**Fonctionnalités à ajouter :**
- Interface de quizz 
- Charger dynamiquement les discussions et messages privés avec les autres utilisateurs avec la base de données
- Interface permettant d'ajouter un ami 

## Test d’utilisabilité

Lors de la mise en place des tests d'utilisabilité lors de l'inscription la personne devait se connecter par la suite donc rentrer ses identifiants 2 fois (redondance), c'est pourquoi nous avons autorisé la connexion directement après l'inscription.   

Pour le système d'inscription et de connexion lorsqu'on mettait une adresse mail qui était mal écrite la connexion se réalisait quand même c'est pourquoi on a rajouté un système de gestion d'erreurs, qui vérifie si l'adresse mail est bien écrite ainsi que la mise en place d'un nombre de caractères minimum pour le mot de passe.
 
Quand nous avions montrez la version de test il n'y avait pas de système d'Onclick sur la map pour avoir accès à la localisation exact d'un point c'est pourquoi nous ne le prenons pas en compte comme un problème d’utilisabilité.

<img src="https://user-images.githubusercontent.com/143906787/290866909-afc57ff8-33d4-4a72-8975-37855cecb8be.JPG?">

Pour la réalisation du SUS nous avions fait que 5 questions et pas 10 mais en adaptant la formule on trouve 78,5.