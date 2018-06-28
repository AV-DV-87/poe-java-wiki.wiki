# ORM et gestion des relations entre entités :

[Documentation ObjectDB (non officielle)]( https://www.objectdb.com/api/java/jpa/annotations)

## Général :
Fonctionnement en annotations ORM :
    @typeDeRelation (optional = false) = attribut optional impose ou non la présence de cette colonne à la persistence
    @joinColumn(
    )
    public CustomerRecord getCustomerRecord(){ return customerRecord; } = le getter permettant de récupérer

Le Fetch? 
    Lazy? tant qu'on touche pas au getter ne récupère pas ce qui est lié 
    Eager? récupère tout ce qui est lié

## OneToOne :

**JAVA** : La relation est faite en intégrant un objet du type B dans la class A et à l'inverse on précisera "Mapped By" pour éviter de mettre un objet de type A dans la classe B.

**SQL** : la relation est faite avec une clé étrangère passé dans une colonne A dans B et B dans A

## OneToMany :
Pour une relation entre Adress et AdressLine (ligne qui constitue une adresse)
- (0,n) une adresse à 0 ou plusieurs ligne d'adresse
- (0,1) une adresse est lié à 0 ou 1 adresse

**JAVA :**
 
Class Adress à un attribut de type List<AdressLine> AdressLines
    -@oneToMany
    -type de Fetch
Class AdressLine à un attribut correspondant à l'id de l'adresse adress_id de type Int

**SQL :**


