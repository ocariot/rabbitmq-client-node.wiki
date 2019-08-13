*Parâmetros:*

- `routingKey: string` - Defini a regra que será utilizada pelo exchange para realizar o rotemento de messagens;
- `body: any` - Messagem que será encaminhada atráves do barramento;

*Retorno:*

- `Promise<void>` - A Promise não retornará nada, caso o subscribe no evento tenha sido realizada com sucesso. Em caso de erro, um exceção será retornada.
---
##### Método para publicação no barramento de eventos não mapeados.
```TypeScript
pub(routingKey: string, body: any): Promise<void>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Microservice Name")

const message = {}

ocariot.pub("routkey.message", message)
```