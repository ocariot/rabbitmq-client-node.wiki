*Parâmetro:*

- *callback: (message: any) => void* - Função que será executada quando uma mensagem for direcionado pelo exchange para o atual subsribe;

*Retorno:*

- *Promise<void>* -  A Promise não retornará nada, caso o subscribe no evento tenha sido realizada com sucesso. Em caso de erro, um exceção será retornada.


```TypeScript
    subSavePhysicalActivity(callback: (message: any) => void): Promise<void>

    subUpdatePhysicalActivity(callback: (message: any) => void): Promise<void>

    subDeletePhysicalActivity(callback: (message: any) => void): Promise<void>

    subSaveSleep(callback: (message: any) => void): Promise<void>

    subUpdateSleep(callback: (message: any) => void): Promise<void>

    subDeleteSleep(callback: (message: any) => void): Promise<void>
    
    subSaveWeight(callback: (message: any) => void): Promise<void>

    subDeleteWeight(callback: (message: any) => void): Promise<void>

    subSaveBodyFat(callback: (message: any) => void): Promise<void>

    subDeleteBodyFat(callback: (message: any) => void): Promise<void>

    subSaveEnvironment(callback: (message: any) => void): Promise<void>

    subDeleteEnvironment(callback: (message: any) => void): Promise<void>
```
