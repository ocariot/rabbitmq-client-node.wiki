*Parameters:*

- `routingKey: string` - Defines the rule that will be used by the exchange to perform message routing;
- `body: any` - Message that will be forwarded through the bus;

*Return:*

- `Promise<void>` - Promise will not return anything if the event has been successfully published. In case of an error, an exception will be returned.

---

##### Method to publish unmapped events to the event bus

```TypeScript
pub(routingKey: string, body: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("Target Microservice Name")

const message = {}

ocariot.pub('routkey.message', message)
```