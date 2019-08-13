*Parâmetro:*

- `\<resourceName>: any` - Messagem que será encaminhada atráves do barramento;

*Retorno:*

- `Promise<void>` - A Promise não retornará nada, caso o subscribe no evento tenha sido realizada com sucesso. Em caso de erro, um exceção será retornada.

```TypeScript
    pubSavePhysicalActivity(activity: any): Promise<void>
```
---
```TypeScript
    pubUpdatePhysicalActivity(activity: any): Promise<void>
```
---
```TypeScript
    pubDeletePhysicalActivity(activity: any): Promise<void>
```
---
```TypeScript
    pubSaveSleep(sleep: any): Promise<void>
```
---
```TypeScript
    pubUpdateSleep(sleep: any): Promise<void>
```
---
```TypeScript
    pubDeleteSleep(sleep: any): Promise<void>
```
---
```TypeScript
    pubSaveWeight(weight: any): Promise<void>
```
---
```TypeScript
    pubDeleteWeight(weight: any): Promise<void>
```
---
```TypeScript
    pubSaveBodyFat(bodyfat: any): Promise<void>
```
---
```TypeScript
    pubDeleteBodyFat(bodyfat: any): Promise<void>
```

```TypeScript
    pubSaveEnvironment(environment: any): Promise<void>
```

```TypeScript
    pubDeleteEnvironment(environment: any): Promise<void>
```
