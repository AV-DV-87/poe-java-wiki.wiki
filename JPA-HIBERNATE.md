# INTRODUCTION

* Gestion des pool de connections
* Utilisation de JAVA seulement pour effectuer des requêtes SQL
* Gestion des transactions (en opposition à une transaction = un commit)
    * intégrité des données = transaction (complète) sinon rollback

## JTA (JAVA TRANSACTION API)
La solution standard de gestion des transactions = **Obligatoire**
    * attention différentes solutions avec des dimensionnement différents

## REPOSITORY
Classe de DAO amélioré qui utilise le Bean EntityManager
Possibilité de faire des requêtes personnalisés directement en codant un méthode :

[SPRING - correspondance méthode - SQL](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#jpa.query-methods.query-creation)

## Entitty Manager de Srping :
    * EntityManagerFactory
        * "Name"
            * Persistence Unit (autre context avec tous ce qui a été persisté)

EntityManager manipule seulement les entités présentes dans la persistence context = notion de mise en cache pour améliorer les performances. Il n'y a pas d'opérations directes sur a BDD.

## Autres alternatives à Hibernate
* EclipseLink
* OpenJPA (OpenSource)

# CONFIGURATION
1. **Dépendances MAVEN** :
    * spring-data-jpa --> Repositories
    * hibernate-core --> implémentation de l'API JEE JPA
    * mysql-connectorJ --> driver JDBC

2. **Ajout du persistence.xml** dossier resources/META-INF/ : config unique d'accès à la BDD pour Hibernate

Eléments clés :
* Persistence unit
    * provider --> lien vers la persistence hibernate dans l'exemple
    * chemin vers orm.xml (CLASSPATH)
    * properties
        * connexion
        * dialect (traduction mySQL)
        * hbm2ddl (lang spé schema de BDD)

Exemple :
  
```XML
<!-- Fichier de configuration standard pour JPA. Ce fichier permet de décrire l'implémentation, le moteur JPA utilisé pour la connexion à
la base de données ainsi que les paramètres de cette connexion. Il y a aussi un élément permettant d'indiquer ou est le fichier ORM. -->
<persistence xmlns="http://java.sun.com/xml/ns/persistence"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://java.sun.com/xml/ns/persistence http://java.sun.com/xml/ns/persistence/persistence_2_0.xsd"
             version="2.0">
             <!-- non unique et important qui permet même d'y accéder à  distance -->
             <persistence-unit name="blog">
             
             	<!-- fourni les éléments d'entity manager -->
             	<provider>
             		org.hibernate.jpa.HibernatePersistenceProvider
             	</provider>
             	<!-- lien avec l'ORM.xml -->
             	<mapping-file>META-INF/orm.xml</mapping-file>
             	<!-- éléments de connection à la BDD -->
             	<properties>
             		<property name="hibernate.connection.driver.class" 
             		value="com.mysql.jdbc.Driver" />
             		<property name="hibernate.connection.url" 
             		value="jdbc:mysql://localhost:3306/blog?useSSL=false"/>
             		<property name="hibernate.connection.user" 
             		value="root"/>
             		<property name="hibernate.connection.password" 
             		value="root"/>
             		<property name="hibernate.dialect" 
             		value="org.hibernate.dialect.MySQL57Dialect"/>
             		
             	</properties>
             </persistence-unit>
</persistence>
```
3. **Ajout du orm.xml** dossier resources/META-INF :
Téléchargement de l'entête spécifique:

    * Eléments clés
        * Une entité par table SQL
            * id -> PK
            * attributes

Exemple :
```XML
<?xml version="1.0" encoding="UTF-8"?>
<!-- Fichier de configuration ORM (Object-Relational Mapping) qui décrit 
	le lien entre les objets Java et les tables relationnelles de la base de 
	données. Il faut déclarer un élément entity pour chaque objet Java utilisé 
	et configurer le lien des attributs Java avec les différentes colonnes de 
	la base de données. -->
<entity-mappings version="2.0"
	xmlns="http://java.sun.com/xml/ns/persistence/orm"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://java.sun.com/xml/ns/persistence/orm http://java.sun.com/xml/ns/persistence/orm_2_0.xsd">

	<entity class="fr.gtm.blog.domain.Article">
		<table name="article" />
		<attributes>
			<id name="id">
				<column name="article_id" />
				<generated-value strategy="IDENTITY" />
			</id>
			<basic name="title" />
			<basic name="description" />
		</attributes>
	</entity>
</entity-mappings>
```
4. **Intégration JPA avec Spring Data :**
    
ApplicationContext.xml --> class de Spring qui porte le context de bean

* Ajouter le **Namespace JPA**
* Element de **repositories**
    * base-package = package qui contient les repositories
* Créer une interface Repository par entité
    * Hériter de JpaRepository<T, ID>
        * type de l'entité
        * type de la propriété id de l'entité
* **Bean id="entityManagerFactory"** -->persistence
    * LocalContainerEntityManagerFactoryBean --> creation objet de persistence
    * property persistenceUnitName
* **Bean id="JpaTransactionManager"**
    * class : JpaTransactionManager
    * property (ref) : entityManagerFactory


Exemple :

```XML
<?xml version="1.0" encoding="UTF-8"?>
<!-- Déclaration du conteneur de beans léger : ApplicationContext de Spring -->
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:context="http://www.springframework.org/schema/context"
	xmlns:jpa="http://www.springframework.org/schema/data/jpa"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/context
        http://www.springframework.org/schema/context/spring-context.xsd
        http://www.springframework.org/schema/data/jpa
        http://www.springframework.org/schema/data/jpa/spring-jpa.xsd">
        
    <context:component-scan base-package="fr.gtm.blog.business" />
    
	<!-- Déclaration d'un bean (scope=singleton) permettant d'injecter une instance
	unique du service qui manipule les objets d'articles partout où demandé (@Autowired). -->
	<bean id="articleService" class="fr.gtm.blog.business.ArticleService">
		<constructor-arg>
			<value>3</value>
		</constructor-arg>
	</bean>
	
	<bean id="entityManagerFactory"
		class="org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean">
		<property name="persistenceUnitName" value="blog" />
	</bean>
	
	<bean id="transactionManager"
		class="org.springframework.orm.jpa.JpaTransactionManager">
		<property name="entityManagerFactory" ref="entityManagerFactory" />	
	</bean>
	
	<jpa:repositories base-package="fr.gtm.blog.dao" />
</beans>
```

