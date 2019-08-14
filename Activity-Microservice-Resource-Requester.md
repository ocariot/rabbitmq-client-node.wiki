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

*Retorno:*

---
##### Método para solicitar o recurso PhysicalActivities
```TypeScript
    getPhysicalActivities(query: string, callback: (err, result) => any): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso PhysicalActivitiesLogs

```TypeScript
    getPhysicalActivitiesLogs(resource: string, date_start: number, date_end: number, callback: (err, result) => any): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso Sleep

```TypeScript
    getSleep(query: string, callback: (err, result) => any): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso Weights

```TypeScript
    getWeights(query: string, callback: (err, result) => any): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso BodyFats

```TypeScript
    getBodyFats(query: string, callback: (err, result) => any): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso Enviroments

```TypeScript
    getEnviroments(query: string, callback: (err, result) => any): void 
```
Exemplo de utilização:
```TypeScript
```
---

#### Promise Version 

*Parâmetros:*

*Retorno:*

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