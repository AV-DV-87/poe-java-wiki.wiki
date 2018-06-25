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

# IoC
Inversion of Control : principe introduit par Spring 

# Injection de dépendances


# SOURCES
[Intro à Spring](https://www.edureka.co/blog/what-is-spring-framework/)