=================installation=================================================

installer:

-node js 8.x.x lts	 => platform javascript v8

-visual studio code 	=> IDE

dans le CMD:

/workspace/$ npm install -g @angular/cli

			/workspace/$ = prompt
	    		npm = gestionnaire de ackage (dependences)
			install = installation globale sur le systeme

           $ ng new demo

			ng = commande-line-interface pour gérer les projet angular
			new = nouveau projet "demo"

	   $ cd demo
	   $ ng serve --open

			serve = démarre un serveur web sur localhost:4200 et deploi le projet sur l'url "/"
			open = ouvrir le navigateur

-------------------------------------------------------------------------------------------------------------------

==============package NPM======================
	
	- un dossier contenant "package.json"
	- packages installés dans node-modules
				       |- à ignorer par git
**Commandes Utiliser dans ontre projet:

	- npm -> init : Créer un projet NTM
	      -> install/uninstall -> gérer les dépendences
	      -> run = "nom_script":"commands"
	      -> start = "start"
	      -> view [nom_package]
	      -> search nom 

-------------------------------------------------------------------------------------------------------------------

=======================installer bootstrap dans un projet angular==============================================

/workspace/le-projet/$  npm install bootstrap

			npm install jquery
			
			npm install popper.js


dans le-projet : fichier-> {}angular.json

			"scripts": [
            "node_modules/jquery/dist/jquery.min.js",
            "node_modules/popper.js/dist/umd/popper.min.js",
            "node_modules/bootstrap/dist/js/bootstrap.min.js"
            ]

			 "styles": [
              "src/styles.css",
              "node_modules/bootstrap/dist/css/bootstrap.min.css"
            ],
		
--------------------------------------------------------------------------------------------------------------------

========================================Remarque===================================================

dans un projet Angular les images sont stockées dans le dossier "assets"	
			
			
