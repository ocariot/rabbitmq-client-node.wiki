*Parâmetro:*

- *\<resourceName>: any* - Messagem que será encaminhada atráves do barramento;

*Retorno:*

- *Promise<void>* - A Promise não retornará nada, caso o subscribe no evento tenha sido realizada com sucesso. Em caso de erro, um exceção será retornada.

```TypeScript
    pubSavePhysicalActivity(activity: any): Promise<void>

    pubUpdatePhysicalActivity(activity: any): Promise<void>

    pubDeletePhysicalActivity(activity: any): Promise<void>

    pubSaveSleep(sleep: any): Promise<void>

    pubUpdateSleep(sleep: any): Promise<void>

    pubDeleteSleep(sleep: any): Promise<void>
    
    pubSaveWeight(weight: any): Promise<void>

    pubDeleteWeight(weight: any): Promise<void>

    pubSaveBodyFat(bodyfat: any): Promise<void>

    pubDeleteBodyFat(bodyfat: any): Promise<void>

    pubSaveEnvironment(environment: any): Promise<void>

    pubDeleteEnvironment(environment: any): Promise<void>
```
