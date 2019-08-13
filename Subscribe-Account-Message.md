*Parâmetro:*

- *callback: (message: any) => void* - Função que será executada quando uma mensagem for direcionado pelo exchange para o atual subsribe;

*Retorno:*

- *Promise<void>* - A Promise não retornará nada, caso o subscribe no evento tenha sido realizada com sucesso. Em caso de erro, um exceção será retornada.


```TypeScript
    subUpdateChild(callback: (message: any) => void): Promise<void>

    subUpdateFamily(callback: (message: any) => void): Promise<void>

    subUpdateEducator(callback: (message: any) => void): Promise<void>

    subUpdateHealthProfessional(callback: (message: any) => void): Promise<void>

    subUpdateApplication(callback: (message: any) => void): Promise<void>

    subDeleteUser(callback: (message: any) => void): Promise<void>

    subDeleteInstitution(callback: (message: string) => void): Promise<void>
```