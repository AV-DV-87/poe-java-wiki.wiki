1. Declarer HttClientModule de @Angular/common/http

2. Url de l'api à consommer dans environments.ts et environmentprod.ts

apiUrl : 'http://localhost:4200'

3.ENV dans le Service import de cette variable depuis environment.ts

```TYPESCRIPT
import { environment as ENV } from '../environments/environment';

constructor(private httpClient: HttpClient) {
    this.subject = new BehaviorSubject(new Array());
    this.mockUrl = ENV.apiUrl + '/assets/hero.json';
  }

loadMock() {
    //Reception d'un tableau de Hero
    this.httpClient.get<Array<Hero>>(this.mockUrl);
    //passer du flux de tableau à un flux de heros
    
  }
```

## Traitement d'Observable :


