# REST (REpresentational State Transfert)

![](https://github.com/AV-DV-87/poe-java-wiki/blob/master/niveau-rest.png)

[Article-différents niveau API](https://martinfowler.com/articles/richardsonMaturityModel.html)

## Niv 0

Utilisation de requête HTTP côté FRONT pour récupérer des données renvoyées par un Webservice (BACK) sous forme de JSON ou XML.

## Niv 1

Niv 0 et distinction des webservices selon les paramètres ajoutées dans l'url :

Exemple Blog :

http://localhost:8080/blog/api/article/

    ---create

    ---list

Article est le point d'entrée de ressource (endpoint) et il peut être suivi d'action correspondant souvent à celle du CRUD.

## Niv 2 

Niv1 + distinction des méthodes HTTP utilisées : GET POST PUT... selon les méthodes du CRUD ciblées

CRUD | HTTP METHOD
------------ | -------------
créer | -> POST
read | -> GET
update | -> PUT
delete | -> DELETE

## Niv 3

Niv 2 + envoi de la list des ressources possibles grâce à des entêtes...

Elle permet un niveau de précision élevé et l'application côté client à la main sur l'ensemble des ressources des WebServices

# UTILISATION BLOG

## Librairie pour Parser - Converter - Mapper

Elle doit s'intégrer à Spring et correspond à une transformation des POJO en JSON.

1. Pour le JSON on va utiliser **JACKSON et JACKSON ANNOTATION**

pom.xml
```XML
<dependency>
	<groupId>com.fasterxml.jackson.core</groupId>
	<artifactId>jackson-databind</artifactId>
	<version>2.9.6</version>
</dependency>
<dependency>
	<groupId>com.fasterxml.jackson.core</groupId>
	<artifactId>jackson-annotations</artifactId>
	<version>2.9.6</version>
</dependency>
```

2. Ajout du Servlet Mapping dans le Web.xml

```XML
<servlet-mapping>
		<servlet-name>spring-dispatcher</servlet-name>
		<url-pattern>*.html</url-pattern>
		<!-- URL de nos webservices -->
		<url-pattern>*.ws</url-pattern>
</servlet-mapping>
```

Possibilité de mettre les webservice en .ws ou .data

3. Création d'un webservice (Class JAVA) :

ArticleWebService.java
```JAVA
package fr.gtm.blog.web;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import fr.gtm.blog.business.ArticleService;
import fr.gtm.blog.domain.Article;

@RestController
@RequestMapping("/api/article")
public class ArticleWebService {
	
	@Autowired
	private ArticleService service;
	
//	@ResponseBody si on reste en @Controller, à mettre sur chaque méthode
	//RequestBody tous les paramètres dans un objet JAVA
	
	@PostMapping({"","/"})
	public Article create(@RequestBody Article article) {
		return this.service.create(article);
	}
	
}

```

# POSTMAN
logiciel de simulation et test de requête HTTP 
[Postman](https://www.getpostman.com/apps)










