*Parâmetros:*

*Retorno:*

```TypeScript
    provideChildren(listener: (query: string) => any): any

    provideFamilies(listener: (query: string) => any): any

    provideFamilyChildren(listener: (family_id: string) => any): any

    provideEducators(listener: (query: string) => any): any

    provideEducatorChildrenGroups(listener: (educator_id: string) => any): any

    provideHealthProfessionals(listener: (query: string) => any): any

    provideHealthProfessionalChildrenGroups(listener: (healthprofessional_id: string) => any): any

    provideApplications(listener: (query: string) => any): any

    provideInstitutions(listener: (query: string) => any): any
```