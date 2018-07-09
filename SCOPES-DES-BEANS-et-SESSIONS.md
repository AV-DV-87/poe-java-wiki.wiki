# SCHEMA BEANS SCOPE :

# EXEMPLE DE CRÉATION D'UN NOUVEAU COMPTE :
Exemple complet sur le repo : https://github.com/Elvynia/formation-proxibanque

**New-account JSP** :

* creation du lien et de la JSP 
* c:choose et c:when avec un test sur le result renvoyé après vérification pour afficher ou nom le formulaire
* creation du controller sur /compte pour la classe controller et /creation pour la méthode


***


**AccountController** :

* méthode de prepation du formulaire qui renvoi un MAV qui permettra de récupérer le résultats des traitements du SERVICE/COMPONENT 
    * les essais erreurs de l'utilisateur doivent être conservé dans le SESSION ATTRIBUTE

* Autres méthode avec un poste mapping pour valider le formulaire, le MAV préparé va pouvoir récupérer les données du formulaires et la liste de compte contenue grâce à l'objet Model model

* 

***


**AccountService** :

Récupères les valeurs et envoies les valeurs à vérifier vers le COMPONENT pour vérification en attendant un objet de type message en retour.


***

**** 



