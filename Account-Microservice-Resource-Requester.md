### Table of Contents
- [Callback Version](#callback-version)
   - [Solicitar recurso Children](#método-para-solicitar-o-recurso-Children)
   - [Solicitar recurso Families](#método-para-solicitar-o-recurso-Families)
   - [Solicitar recurso FamilyChildren](#método-para-solicitar-o-recurso-FamilyChildren)
   - [Solicitar recurso Educators](#método-para-solicitar-o-recurso-Educators)
   - [Solicitar recurso EducatorChildrenGroups](#método-para-solicitar-o-recurso-EducatorChildrenGroups)
   - [Solicitar recurso HealthProfessionals](#método-para-solicitar-o-recurso-HealthProfessionals)
   - [Solicitar recurso HealthProfessionalChildrenGroups](#método-para-solicitar-o-recurso-HealthProfessionalChildrenGroups)
   - [Solicitar recurso Applications](#método-para-solicitar-o-recurso-Applications)
   - [Solicitar recurso Institutions](#método-para-solicitar-o-recurso-Institutions)
- [Promise Version](#promise-version)
   - [Solicitar recurso Children](#método-para-solicitar-o-recurso-Children-1)
   - [Solicitar recurso Families](#método-para-solicitar-o-recurso-Families-1)
   - [Solicitar recurso FamilyChildren](#método-para-solicitar-o-recurso-FamilyChildren-1)
   - [Solicitar recurso Educators](#método-para-solicitar-o-recurso-Educators-1)
   - [Solicitar recurso EducatorChildrenGroups](#método-para-solicitar-o-recurso-EducatorChildrenGroups-1)
   - [Solicitar recurso HealthProfessionals](#método-para-solicitar-o-recurso-HealthProfessionals-1)
   - [Solicitar recurso HealthProfessionalChildrenGroups](#método-para-solicitar-o-recurso-HealthProfessionalChildrenGroups-1)
   - [Solicitar recurso Applications](#método-para-solicitar-o-recurso-Applications-1)
   - [Solicitar recurso Institutions](#método-para-solicitar-o-recurso-Institutions-1)

#### Callback Version 
*Parâmetros:*

- `query: string` - O parâmetro query é uma string e deve seguir à nomenclatura de query strings da API REST. https://github.com/nutes-uepb/query-strings-parser/wiki/3.4-Filtering. Com isso, é possível realizar filtragens por recursos fornecidos por uma determinada função;
- `callback: (err, result) => void` - Função que será executada quando a ocorrência de um erro for registrado ou quando obtiver a resposta da requisição realizada;
    - `err: Error` - Caso ocorra algum erro, este parâmetro do callback o retornará; 
    - `result: any` - Objeto recebido como resultado da requisição realizada;
- `familyId: number` - Parâmetro utilizado ao requisitar o recurso [FamilyChildren](#método-para-solicitar-o-recurso-FamilyChildren), solicitando uma família com o respectivo id;
- `educatorId: number` - Parâmetro utilizado ao requisitar o recurso [EducatorChildrenGroups](#método-para-solicitar-o-recurso-EducatorChildrenGroups), solicitando um educador com o respectivo id;
- `healthProfessionalId: number` - Parâmetro utilizado ao requisitar o recurso [HealthProfessionalChildrenGroups](#método-para-solicitar-o-recurso-HealthProfessionalChildrenGroups), solicitando um profissional de saúde com o respectivo id;

*Retorno:*
- `void` - As funções executadas não terão retorno. Possíveis erros de conexão com o barramento serão retornados no primeiro parâmetro do callback.

##### Método para solicitar o recurso Children
```TypeScript
getChildren(query: string, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso Families

```TypeScript
getFamilies(query: string, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso FamilyChildren

```TypeScript
getFamilyChildren(family_id: number, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso Educators

```TypeScript
getEducators(query: string, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso EducatorChildrenGroups

```TypeScript
getEducatorChildrenGroups(educator_id: number, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso HealthProfessionals

```TypeScript
getHealthProfessionals(query: string, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso HealthProfessionalChildrenGroups

```TypeScript
getHealthProfessionalChildrenGroups(healthprofessional_id: number, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso Applications

```TypeScript
getApplications(query: string, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso Institutions

```TypeScript
getInstitutions(query: string, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
```
---

#### Promise Version 

*Parâmetros:*

- `query: string` - O parâmetro query é uma string e deve seguir à nomenclatura de query strings da API REST. https://github.com/nutes-uepb/query-strings-parser/wiki/3.4-Filtering. Com isso, é possível realizar filtragens por recursos fornecidos por uma determinada função;
- `familyId: number` - Parâmetro utilizado ao requisitar o recurso [FamilyChildren](#método-para-solicitar-o-recurso-FamilyChildren-1), solicitando uma família com o respectivo id;
- `educatorId: number` - Parâmetro utilizado ao requisitar o recurso [EducatorChildrenGroups](#método-para-solicitar-o-recurso-EducatorChildrenGroups-1), solicitando um educador com o respectivo id;
- `healthProfessionalId: number` - Parâmetro utilizado ao requisitar o recurso [HealthProfessionalChildrenGroups](#método-para-solicitar-o-recurso-HealthProfessionalChildrenGroups), solicitando um profissional de saúde com o respectivo id;

*Retorno:*
- ` Promise<any>` - Terá como retorno do objeto referente a requisição realizada. Possíveis erros de conexão com o barramento serão emitidos através deste Promise;

##### Método para solicitar o recurso Children

```TypeScript
getChildren(query: string): Promise<any>
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso Families

```TypeScript
getFamilies(query: string): Promise<any>
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso FamilyChildren

```TypeScript
getFamilyChildren(family_id: number): Promise<any>
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso Educators

```TypeScript
getEducators(query: string): Promise<any>
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso EducatorChildrenGroups

```TypeScript
getEducatorChildrenGroups(educator_id: number): Promise<any>
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso HealthProfessionals

```TypeScript
getHealthProfessionals(query: string): Promise<any>
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso HealthProfessionalChildrenGroups

```TypeScript
getHealthProfessionalChildrenGroups(healthprofessional_id: number): Promise<any>
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso Applications

```TypeScript
getApplications(query: string): Promise<any>
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso Institutions

```TypeScript
getInstitutions(query: string): Promise<any>
```
Exemplo de utilização:
```TypeScript
```