### Table of Contents

- Event publication

  - [SendNotificationEvent](#method-to-publish-the-sendnotificationevent-event-to-the-bus)

*Parameter:*

- `<resourceName>: any` - Message that will be forwarded through the bus;

*Return:*

- `Promise<void>` - Promise will not return anything if the event has been successfully published. In case of an error, an exception will be returned.

---

##### Method to publish the SendNotificationEvent event to the bus

```TypeScript
pubSendNotification(notification: any): Promise<void>
```

Example of use 1 (**iot:miss_data** notification):

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('notification.app')

const message = {
    'notification_type': 'iot:miss_data',
    'institution_id': '5a62be07de34500146d9c624',
    'days_since': 11,
    'sensor_type': 'temperature',
    'location': {
         'local': 'indoor',
         'room': 'Bloco H sala 01'
    }
}

ocariot.pubSendNotification(message)
```

Example of use 2 (**monitoring:miss_child_data** notification):

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('notification.app')

const message = {
    'notification_type': 'monitoring:miss_child_data',
    'id': '5e98658864ec4852bb25c0f6',
    'days_since': 9
}

ocariot.pubSendNotification(message)
```

---