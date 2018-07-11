# Declaration annotation :

```JAVA

public @interface Positionnable {}

@Positionnable
public class Point {
    int x;
    int y;
}

```
Annotation qui a pour seule utilité, la valeur métier de savoir que Point est Positionnable = etiquette métier

# Méta annotations :

Annotations qui permettent de créer des annotations : 
* @Documented : prise en compte de l'annotation pour la génération de la DOC
* @Inherited : heritage d'annotation de la classe mère à la classe fille (exple : utilisé sur Positionnable) 
* @Retention : 
    * (ENUM)RetentionPolicy : 
        * SOURCE -> .java
        * RUNTIME -> .class
        * CLASS -> classpath
        à quel moment la rétention s'effectue @Retention(RetentionPolicy.SOURCE)
* @Target -> cible de cette annotation ENUM = FIELD METHOD PARAMETER TYPE_PARAMETER... @Target({TYPE, METOD})

# Nom de classe 
si il est en "able" = ce qu'il est capable de faire (Serializable, Runnable = possibilité de...)

