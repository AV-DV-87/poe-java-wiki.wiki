[SonarQube](https://www.sonarqube.org/)

Permet d'analyser la qualité du code.

# Procédure : 

* unzip
* bin/installNTService.bat
* bin/startNTService.bat
* Accès par localhost:9000
* Login admin/admin
* Quality profil -> restore -> fichier XML
* Mettre le profil par défaut
* CMD positionné dans le dossier du projet commande sonar:sonar

# Réglages exclusions des JS et autres ressources :

* Analysis scope -> files -> global source file exclusion -> src/main/js