* Mise en forme Angular (https://material.angular.io)
* Installer Bootstrapp : npm install bootstrap
* Installer jQuery : npm install jquery
* Installer popper.js : npm install popper.js

Ajouter dans le fichier Angular.json
***
`            "styles": [
              "src/styles.css",
              "node_modules/bootstrap/dist/css/bootstrap.min.css"
            ],
            "scripts": [
              "node_modules/jquery/dist/jquery.min.js",
              "node_modules/popper.js/dist/umd/popper.min.js",
              "node_modules/bootstrap/dist/js/bootstrap.min.js"
            ]`

***

* ng serve (--open -> ouvre la page localhost:4200) (--port=xxxx -> charge angular sur un nouveau port que le port de base 4200)
