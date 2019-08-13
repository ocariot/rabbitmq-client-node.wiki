*Parâmetros:*

- *routingKey: string* - Defini a regra que será utilizada pelo exchange para realizar o rotemento de messagens;
- *body: any* - Messagem que será encaminhada atráves do barramento;

*Retorno:*

- *Promise<void>* - A Promise não retornará nada, caso o subscribe no evento tenha sido realizada com sucesso. Em caso de erro, um exceção será retornada.

```TypeScript
    pub(routingKey: string, body: any): Promise<void>
```