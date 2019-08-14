### Table of Contents
- [Callback Version](#callback-version)
   - [Solicitar recurso PhysicalActivities](#método-para-solicitar-o-recurso-PhysicalActivities)
   - [Solicitar recurso PhysicalActivitiesLogs](#método-para-solicitar-o-recurso-PhysicalActivitiesLogs)
   - [Solicitar recurso Sleep](#método-para-solicitar-o-recurso-Sleep)
   - [Solicitar recurso Weights](#método-para-solicitar-o-recurso-Weights)
   - [Solicitar recurso BodyFats](#método-para-solicitar-o-recurso-BodyFats)
   - [Solicitar recurso Enviroments](#método-para-solicitar-o-recurso-Enviroments)
- [Promise Version](#promise-version)
   - [Solicitar recurso PhysicalActivities](#método-para-solicitar-o-recurso-PhysicalActivities-1)
   - [Solicitar recurso PhysicalActivitiesLogs](#método-para-solicitar-o-recurso-PhysicalActivitiesLogs-1)
   - [Solicitar recurso Sleep](#método-para-solicitar-o-recurso-Sleep-1)
   - [Solicitar recurso Weights](#método-para-solicitar-o-recurso-Weights-1)
   - [Solicitar recurso BodyFats](#método-para-solicitar-o-recurso-BodyFats-1)
   - [Solicitar recurso Enviroments](#método-para-solicitar-o-recurso-Enviroments-1)

#### Callback Version 

*Parâmetros:*

- `query: string` - O parâmetro query é uma string e deve seguir à nomenclatura de query strings da API REST. https://github.com/nutes-uepb/query-strings-parser/wiki/3.4-Filtering. Com isso, é possível realizar filtragens por recursos fornecidos por uma determinada função;
- `callback: (err, result) => void` - Função que será executada quando a ocorrência de um erro for registrado ou quando obtiver a resposta da requisição realizada;
    - `err: Error` - Caso ocorra algum erro, este parâmetro do callback o retornará; 
    - `result: any` - Objeto recebido como resultado da requisição realizada;
- `resource: number` - Parâmetro utilizado ao requisitar o recurso [PhysicalActivitiesLogs](#método-para-solicitar-o-recurso-PhysicalActivitiesLogs), referente ao nome do recurso que se deseja soliticar os logs emitidos;
- `dateStart: number` - Parâmetro utilizado ao requisitar o recurso [PhysicalActivitiesLogs](#método-para-solicitar-o-recurso-PhysicalActivitiesLogs), referente a data inicial que deseja-se soliticar os logs emitidos;
- `dateEnd: number` -  Parâmetro utilizado ao prover o recurso [PhysicalActivitiesLogs](#método-para-solicitar-o-recurso-PhysicalActivitiesLogs), referente a data final que deseja-se soliticar os logs emitidos;

*Retorno:*
- `void` - As funções executadas não terão retorno. Possíveis erros de conexão com o barramento serão retornados no primeiro parâmetro do callback.

---
##### Método para solicitar o recurso PhysicalActivities
```TypeScript
getPhysicalActivities(query: string, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso PhysicalActivitiesLogs

```TypeScript
getPhysicalActivitiesLogs(resource: string, date_start: number, date_end: number, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso Sleep

```TypeScript
getSleep(query: string, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso Weights

```TypeScript
getWeights(query: string, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso BodyFats

```TypeScript
getBodyFats(query: string, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso Enviroments

```TypeScript
getEnviroments(query: string, callback: (err, result) => void): void 
```
Exemplo de utilização:
```TypeScript
```
---

#### Promise Version 
*Parâmetros:*

- `query: string` - O parâmetro query é uma string e deve seguir à nomenclatura de query strings da API REST. https://github.com/nutes-uepb/query-strings-parser/wiki/3.4-Filtering. Com isso, é possível realizar filtragens por recursos fornecidos por uma determinada função;
- `resource: number` - Parâmetro utilizado ao requisitar o recurso [PhysicalActivitiesLogs](#método-para-solicitar-o-recurso-PhysicalActivitiesLogs-1), referente ao nome do recurso que se deseja soliticar os logs emitidos;
- `dateStart: number` - Parâmetro utilizado ao requisitar o recurso [PhysicalActivitiesLogs](#método-para-solicitar-o-recurso-PhysicalActivitiesLogs-1), referente a data inicial que deseja-se soliticar os logs emitidos;
- `dateEnd: number` -  Parâmetro utilizado ao prover o recurso [PhysicalActivitiesLogs](#método-para-solicitar-o-recurso-PhysicalActivitiesLogs-1), referente a data final que deseja-se soliticar os logs emitidos;

*Retorno:*
- ` Promise<any>` - Terá como retorno do objeto referente a requisição realizada. Possíveis erros de conexão com o barramento serão emitidos através deste Promise;

---
##### Método para solicitar o recurso PhysicalActivities
```TypeScript
getPhysicalActivities(query: string): Promise<any>
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso PhysicalActivitiesLogs

```TypeScript
getPhysicalActivitiesLogs(resource: string, date_start: number, date_end: number): Promise<any>
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso Sleep

```TypeScript
getSleep(query: string): Promise<any>
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso Weights

```TypeScript
getWeights(query: string): Promise<any>
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso BodyFats

```TypeScript
getBodyFats(query: string): Promise<any>
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso Enviroments

```TypeScript
getEnviroments(query: string): Promise<any>  
```
Exemplo de utilização:
```TypeScript
```