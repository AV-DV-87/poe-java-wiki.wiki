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


