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

*Retorno:*

##### Método para solicitar o recurso Children
```TypeScript
    getChildren(query: string, callback: (err, result) => any): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso Families

```TypeScript
    getFamilies(query: string, callback: (err, result) => any): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso FamilyChildren

```TypeScript
    getFamilyChildren(family_id: number, callback: (err, result) => any): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso Educators

```TypeScript
    getEducators(query: string, callback: (err, result) => any): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso EducatorChildrenGroups

```TypeScript
    getEducatorChildrenGroups(educator_id: number, callback: (err, result) => any): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso HealthProfessionals

```TypeScript
    getHealthProfessionals(query: string, callback: (err, result) => any): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso HealthProfessionalChildrenGroups

```TypeScript
    getHealthProfessionalChildrenGroups(healthprofessional_id: number, callback: (err, result) => any): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso Applications

```TypeScript
    getApplications(query: string, callback: (err, result) => any): void
```
Exemplo de utilização:
```TypeScript
```
---
##### Método para solicitar o recurso Institutions

```TypeScript
    getInstitutions(query: string, callback: (err, result) => any): void
```
Exemplo de utilização:
```TypeScript
```
---

#### Promise Version 

*Parâmetros:*

*Retorno:*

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