### Table of Contents
- [Callback Version](#callback-version)
- [Promise Version](#promise-version)

##### Callback Version 

*Parâmetros:*

*Retorno:*

```TypeScript
    getPhysicalActivities(query: string, callback: (err, result) => any): void

    getPhysicalActivitiesLogs(resource: string, date_start: number, date_end: number, callback: (err, result) => any): void

    getSleep(query: string, callback: (err, result) => any): void

    getWeights(query: string, callback: (err, result) => any): void

    getBodyFats(query: string, callback: (err, result) => any): void

    getEnviroments(query: string, callback: (err, result) => any): void 
```

##### Promise Version 

*Parâmetros:*

*Retorno:*

```TypeScript
    getPhysicalActivities(query: string): Promise<any>

    getPhysicalActivitiesLogs(resource: string, date_start: number, date_end: number): Promise<any>

    getSleep(query: string): Promise<any>

    getWeights(query: string): Promise<any>

    getBodyFats(query: string): Promise<any>

    getEnviroments(query: string): Promise<any>  
```