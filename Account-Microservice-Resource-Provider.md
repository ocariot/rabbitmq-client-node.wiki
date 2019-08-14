### Table of Contents
- [Fornecimento do recurso Children](#método-para-prover-o-recurso-children)
- [Fornecimento do recurso Families](#método-para-prover-o-recurso-Families)
- [Fornecimento do recurso FamilyChildren](#método-para-prover-o-recurso-FamilyChildren)
- [Fornecimento do recurso Educators](#método-para-prover-o-recurso-Educators)
- [Fornecimento do recurso EducatorChildrenGroups](#método-para-prover-o-recurso-EducatorChildrenGroups)
- [Fornecimento do recurso HealthProfessionals](#método-para-prover-o-recurso-HealthProfessionals)
- [Fornecimento do recurso HealthProfessionalChildrenGroups](#método-para-prover-o-recurso-HealthProfessionalChildrenGroups)
- [Fornecimento do recurso Applications](#método-para-prover-o-recurso-Applications)
- [Fornecimento do recurso Institutions](#método-para-prover-o-recurso-Institutions)

*Parâmetros:*

 - `listener` - Parâmetro referente a implementação do recurso fornecido por algum dos métodos listados a seguir;
 - `query: string` - O parâmetro query é uma string e deve seguir à nomenclatura de query strings da API REST. https://github.com/nutes-uepb/query-strings-parser/wiki/3.4-Filtering. Com isso, é possível realizar filtragens por recursos fornecidos por uma determinada função;
 - `family_id: number` - Parâmetro utilizado ao prover o recurso [FamilyChildren](#método-para-prover-o-recurso-FamilyChildren), retornanado para requisição realizada uma família com o respectivo id;
 - `educator_id: number` - Parâmetro utilizado ao prover o recurso [EducatorChildrenGroups](#método-para-prover-o-recurso-EducatorChildrenGroups), retornanado para requisição realizada um educador com o respectivo id;
 - `healthprofessional_id: number` - Parâmetro utilizado ao prover o recurso [HealthProfessionalChildrenGroups](#método-para-prover-o-recurso-HealthProfessionalChildrenGroups), retornanado para requisição realizada um profissional de saúde com o respectivo id;
 
 *Retorno:*
 - `void` - As funções executadas não terão retorno. Possíveis erros de conexão com o barramento deverão ser tratados.

##### Método para prover o recurso Children.
```TypeScript
    provideChildren(listener: (query: string) => any): void
```
Exemplo de utilização:

```TypeScript
```
---
##### Método para prover o recurso Families.
```TypeScript
    provideFamilies(listener: (query: string) => any): void
```
Exemplo de utilização:

```TypeScript
```
---
##### Método para prover o recurso FamilyChildren.
```TypeScript
    provideFamilyChildren(listener: (family_id: string) => any): void
```
Exemplo de utilização:

```TypeScript
```
---
##### Método para prover o recurso Educators.
```TypeScript
    provideEducators(listener: (query: string) => any): void
```
Exemplo de utilização:

```TypeScript
```
---
##### Método para prover o recurso EducatorChildrenGroups.
```TypeScript
    provideEducatorChildrenGroups(listener: (educator_id: string) => any): void
```
Exemplo de utilização:

```TypeScript
```
---
##### Método para prover o recurso HealthProfessionals.
```TypeScript
    provideHealthProfessionals(listener: (query: string) => any): void
```
Exemplo de utilização:

```TypeScript
```
---
##### Método para prover o recurso HealthProfessionalChildrenGroups.
```TypeScript
    provideHealthProfessionalChildrenGroups(listener: (healthprofessional_id: string) => any): void
```
Exemplo de utilização:

```TypeScript
```
---
##### Método para prover o recurso Applications.
```TypeScript
    provideApplications(listener: (query: string) => any): void
```

---
##### Método para prover o recurso Institutions.
```TypeScript
    provideInstitutions(listener: (query: string) => any): void
```
