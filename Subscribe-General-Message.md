*Parâmetros:*

- `targetMicroservice: string` - Nome do microserviço do qual os eventos estarão sendo monitados;
- `routingKey: string` - Defini a regra que será utilizada pelo exchange para realizar o rotemento de messagens;
- `callback: (message: any) => void` - Função que será executada quando uma mensagem for direcionado pelo exchange para o atual subsribe;

*Retorno:*

- `Promise<void>` - A Promise não retornará nada, caso o subscribe no evento tenha sido realizada com sucesso. Em caso de erro, um exceção será retornada.

---
##### Método para publicação no barramento de eventos não mapeados.
```TypeScript
   sub(targetMicroservice: string, routingKey: string,
       callback: (message: any) => void): Promise<void>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Account")

function subCallback(message) {
    console.log(message)
}

ocariot.sub("Target Microservice Name", "routkey.message", subCallback)
```