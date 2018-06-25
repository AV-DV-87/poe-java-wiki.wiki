# DIFFERENCES API - LIBRAIRIES - FRAMEWORK

API | LIBRAIRIE | FRAMEWORK
------------ | ------------- | -------------
Code Source | Code Source | Code Source
Base commune pour construire une application **standard**. | Choix de dev / boite à outils, pas standardisé mais diversifié, réutilisation de code | UN CADRE, un squelette de départ
Mise en commun des connaissances et amélioration de la maintenance | Un outils qui s'intègre au projet et pas l'inverse | Le framework impose la structure du projet en analysant/intégrant notre code source
Exple : Java.lang, Collection, JDBC, JSP-->JSF, JPA(impl de Hibernate) | Exple : Logback, Log4J, Bootstrap, MySQL connector, JUNIT (est devenu un framework), SLF4J, différentes librairies correspondant à JSF : Mojarra (oracle) et tous les ...Faces, ApacheMyFaces (apache) | Exple : Spring, Hibernate, Angular,

# Pourquoi Spring ?
* Architecture distribué nécessite une communication entre les couches donc nécessité de gérer les **contextes**.

Deux API fondamentales pour la communication entre couches : 
* RMI : Remote Method Invocation
* Java Messaging Service

![](https://docs.google.com/drawings/d/1ZNi7oFCCAKN_xMFVkGddbX5y9amKtC90t21VoKJ4GRw/edit?usp=sharing)

# IoC
Inversion of Control : principe introduit par Spring.

Plus d'implémentation à la main, c'est le framework qui impose les implémentations à effectuer.

Sans Framework = Implementation | Framework = Injection
------------ | -------------
1.Servlet | Dao -> DaoImpl (scope protoype)
IService service |
service = new ServiceImpl() |
2.Service | Service -> serviceImpl (Singleton)
IDao = dao |
dao = new DaoImpl |
3.DAO | Presentation : injection de service
Dao Impl |

# Injection de dépendances

Context : regroupe toutes les instances permettant de faire fonctionner l'application
* plusieurs instances DaoImpl
* une instance ServiceImpl
* ServletImpl
* + config

Toutes ces instances sont appelées des **Beans** et sont contenues dans un **Container de Beans**. Ces containers sont dit léger (lightweight container). Spring choisit quand ces beans sont créés ou détruits (cycle de vie des beans).

Ceci est possible grâce à **l'API CDI** de JEE.

__EJB__ est à l'inverse un container lourd.


# SOURCES
[Intro à Spring](https://www.edureka.co/blog/what-is-spring-framework/)