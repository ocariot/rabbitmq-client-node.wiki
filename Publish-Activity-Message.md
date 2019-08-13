*Parâmetro:*

- `\<resourceName>: any` - Messagem que será encaminhada atráves do barramento;

*Retorno:*

- `Promise<void>` - A Promise não retornará nada, caso o subscribe no evento tenha sido realizada com sucesso. Em caso de erro, um exceção será retornada.
---
##### Método para publicar dos dados atualizados de uma criança.
```TypeScript
    pubSavePhysicalActivity(activity: any): Promise<void>
```
Exemplo de utilização:

---
```TypeScript
    pubUpdatePhysicalActivity(activity: any): Promise<void>
```
Exemplo de utilização:

---
```TypeScript
    pubDeletePhysicalActivity(activity: any): Promise<void>
```
Exemplo de utilização:

---
```TypeScript
    pubSaveSleep(sleep: any): Promise<void>
```
Exemplo de utilização:

---
```TypeScript
    pubUpdateSleep(sleep: any): Promise<void>
```
Exemplo de utilização:

---
```TypeScript
    pubDeleteSleep(sleep: any): Promise<void>
```
Exemplo de utilização:

---
```TypeScript
    pubSaveWeight(weight: any): Promise<void>
```
Exemplo de utilização:

---
```TypeScript
    pubDeleteWeight(weight: any): Promise<void>
```
Exemplo de utilização:

---
```TypeScript
    pubSaveBodyFat(bodyfat: any): Promise<void>
```
Exemplo de utilização:

---
```TypeScript
    pubDeleteBodyFat(bodyfat: any): Promise<void>
```
Exemplo de utilização:
---
```TypeScript
    pubSaveEnvironment(environment: any): Promise<void>
```
---
```TypeScript
    pubDeleteEnvironment(environment: any): Promise<void>
```
