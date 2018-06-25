# CONTEXT SPRING
Il comprend tous les autres : 
* spring-core
* spring-beans
* spring-aop
* spring-expression

(AOP aspect oriented programmation)

# Vocabulaire
Application context = container beans de Spring

# Installation : 
* récupération des dépendances sur mvn repository.
* configuration d'une Servlet dans java/resources/spring-dispatcher-servlet.xml [metadata config](https://docs.spring.io/spring/docs/5.0.7.RELEASE/spring-framework-reference/core.html#beans-factory-metadata)

```Exemple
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


# RESSOURCES

* [Documentation Spring](https://docs.spring.io/spring/docs/5.0.7.RELEASE/spring-framework-reference/)