<img src="https://user-images.githubusercontent.com/143906787/273351956-2f3ca882-c375-48ba-9e39-10cebb44b9d1.JPG">

# TimeTravel, _Toute l'histoire dans votre poche_ Wiki 2 semaine 11
1.[Évolution du concept d’application](https://github.com/celianpth/TimeTravel/wiki/Wiki-2-semaine-11#%C3%A9volution-du-concept-dapplication)

2.[Fonctionnalité](https://github.com/celianpth/TimeTravel/wiki/Wiki-2-semaine-11#fonctionnalit%C3%A9)

## Évolution du concept d’application

1.Changement : 
Il est plus avisé de laisser les utilisateurs importer leurs propres photos plutôt que d'utiliser la caméra dans la barre de menu, surtout pour les personnes âgées qui préfèrent utiliser une application qu'elles connaissent déjà. Il suffira simplement d'importer les photos.

<img src="[![image](https://github.com/celianpth/TimeTravel/assets/143906787/b7e38264-ee38-4bb8-bee0-bd238c40978a)](https://private-user-images.githubusercontent.com/143906787/285702967-6109f9c1-d9e4-4b37-b609-f81349b8273e.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTEiLCJleHAiOjE3MDEwNTE0OTEsIm5iZiI6MTcwMTA1MTE5MSwicGF0aCI6Ii8xNDM5MDY3ODcvMjg1NzAyOTY3LTYxMDlmOWMxLWQ5ZTQtNGIzNy1iNjA5LWY4MTM0OWI4MjczZS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBSVdOSllBWDRDU1ZFSDUzQSUyRjIwMjMxMTI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDIzMTEyN1QwMjEzMTFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT02NmMxYzlhOWNkN2U3NTI0ZmU4ZDA2OTQyNDZmMjM2YTZiNmM1OGNjYWQyODI5ODFmMWM5MTM3MGUwNzE3ZDRmJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.XDnlYVMkm2iMl4iwRPimudGJpkYyr51F7lkTM7fR41M)">

2.Changement :
Mise en place d'un system de connexion/inscription car lors de la création de wireframe nous n'avions pas pensé à réaliser ces deux pages qui sont un élément central de l'application car elle permet de donner un nom/pseudo à l'utilisateur pour qu'il puisse discuter avec ses amis sur l'application ainsi qu'uploader des informations (images, audio, texte, etc) supplémentaires sur les monuments.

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
