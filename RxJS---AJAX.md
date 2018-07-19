## Promise et function callback
Permet d'attendre une réponse et de déclencher des functions de callBack selon la réponse.
```TYPESCRIPT
req.Promise = httpClient.get('url');
req.success(()=>{})
   .error(()=>{}
```

## RxJS
Gestion d'un flux de données

++basé sur le modele promesse/callback

++promesse de flux de données (pas une seule réponses)

* Observable : données récupérée du flux
* Subscribe : subrscription à un observable
* Observer<T> : possibilité d'ajout de l'accusé de reception ou d'un event

## Ressources :
[Site officiel](http://reactivex.io/)

[Documentation offcielle](https://github.com/Reactive-Extensions/RxJS/tree/master/doc#getting-started-with-rxjs)


