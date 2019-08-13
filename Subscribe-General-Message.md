*Parâmetros:*

- *targetMicroservice: string* - Nome do microserviço do qual os eventos estarão sendo monitados;
- *routingKey: string* - Defini a regra que será utilizada pelo exchange para realizar o rotemento de messagens;
- *callback: (message: any) => void* - Função que será executada quando uma mensagem for direcionado pelo exchange para o atual subsribe;

*Retorno:*

- *Promise<void>* - A Promise não retornará nada, caso o subscribe no evento tenha sido realizada com sucesso. Em caso de erro, um exceção será retornada.

 ```TypeScript
   sub(targetMicroservice: string, routingKey: string,
       callback: (message: any) => void): Promise<void>
```