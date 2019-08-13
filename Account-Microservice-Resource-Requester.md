### Table of Contents
- [Callback Version](#callback-version)
- [Promise Version](#promise-version)

##### Callback Version 

*Parâmetros:*

*Retorno:*

```TypeScript
    getChildren(query: string, callback: (err, result) => any): void

    getFamilies(query: string, callback: (err, result) => any): void

    getFamilyChildren(family_id: number, callback: (err, result) => any): void

    getEducators(query: string, callback: (err, result) => any): void

    getEducatorChildrenGroups(educator_id: number, callback: (err, result) => any): void

    getHealthProfessionals(query: string, callback: (err, result) => any): void

    getHealthProfessionalChildrenGroups(healthprofessional_id: number, callback: (err, result) => any): void

    getApplications(query: string, callback: (err, result) => any): void

    getInstitutions(query: string, callback: (err, result) => any): void
```

##### Promise Version 

*Parâmetros:*

*Retorno:*

```TypeScript

    getChildren(query: string): Promise<any>

    getFamilies(query: string): Promise<any>

    getFamilyChildren(family_id: number): Promise<any>

    getEducators(query: string): Promise<any>

    getEducatorChildrenGroups(educator_id: number): Promise<any>

    getHealthProfessionals(query: string): Promise<any>

    getHealthProfessionalChildrenGroups(healthprofessional_id: number): Promise<any>

    getApplications(query: string): Promise<any>

    getInstitutions(query: string): Promise<any>


```