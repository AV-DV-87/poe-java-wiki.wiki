# CONTEXT SPRING
Il comprend tous les autres : 
* spring-core
* spring-beans
* spring-aop
* spring-expression

(AOP aspect oriented programmation)

# Vocabulaire
Application context = container beans de Spring

# Configuration : 
* **Ajout des dépendances** sur mvn repository.
    * Spring context (beans, aop, core, expression)
    * Spring Web
* Creer un fichier XML de **context Spring** : 

configuration d'une Servlet dans java/resources/spring-dispatcher-servlet.xml ou applicationContext.xml [metadata config](https://docs.spring.io/spring/docs/5.0.7.RELEASE/spring-framework-reference/core.html#beans-factory-metadata)

```XML
<?xml version="1.0" encoding="UTF-8"?>
<!-- déclaration d'un container de beans léger -->
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd">

<!--     <bean id="..." class="...">
        collaborators and configuration for this bean go here
    </bean>

    <bean id="..." class="...">
        collaborators and configuration for this bean go here
    </bean>

    more bean definitions go here -->
    
    
    <!-- Déclaration d'un bean scope par défaut donc singleton permettant
    d'injecter une instance du service unique qui manipule les objets d'articles
    partout où nous en avons besoin (@Autowired) -->
    <bean id ="articleService" class="fr.avdv.blog.business.ArticleService"></bean>

</beans>
```
* Modification du démarrage de l'application web : 

Ajout d'un listener et des paramètres de context dans **web.xml** : 
```XML
<context-param>
		<description>
    	Configuration Spring : indiquer l'emplacement du fichier de configuration spring-beans 
    	</description>
		<param-name>contextConfigLocation</param-name>
		<param-value>classpath:///spring-dispatcher-servlet.xml</param-value>
		
	</context-param>
	<!-- Bootstrap the root application context as usual using ContextLoaderListener 
	Nécessite de mettre la dépendances à Spring web car le listener écoute le lancement
	du server web de tomcat-->
	<listener>
		<listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
	</listener>
</context-param>
```

# INJECTION

* Exemple d'injection direct du beans :
 
```JAVA
        @Autowired
	private ArticleService service;
```

# CAS PARTICULIER DE LA SERVLET
Récupération du contexte des beans Spring (root)

```JAVA
	public void init() throws ServletException {
		WebApplicationContext context = WebApplicationContextUtils.getWebApplicationContext(getServletContext());
		ctx = context.getAutowireCapableBeanFactory();
		ctx.autowireBean(this);
	}
```

# RESUME
![](https://github.com/AV-DV-87/poe-java-wiki/blob/master/Spring-framework.jpg)


# RESSOURCES

* [Documentation Spring](https://docs.spring.io/spring/docs/5.0.7.RELEASE/spring-framework-reference/)