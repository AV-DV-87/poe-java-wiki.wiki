# Injection de dépendances :

* Aussi bien des components que des services

* **Injection dans le constructeur** (pas en membre de classe comme JAVA)

* @Injectable pour le service + declaration d'un provider

Exemple :
```TYPESCRIPT
constructor(private httpClient : HttpClient){
    contenu du constructor
    
}
```
L'implémentation du service httpClient sera injecté à la construction de l'élément. La visibilité (dans ce cas private) va permettre la disponibilité de ce service en tant que membre de class dans cette classe.

**ATTENTION** nouveau service : si au niveau du app.module = singleton car une seule initialisation alors que provider: [''] de la classe 1 instance par instance de component.