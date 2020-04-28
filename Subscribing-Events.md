Similarly to the [Publishing Events](https://github.com/ocariot/rabbitmq-client-node/wiki/Publishing-Events) section, this section will demonstrate how to subscribe to message events published on the bus.

As previously seen, for the OCARIoT project some methods were defined, this time, methods for subscribing events referring to the **Account**, **IoT Tracking**, **Data Sync Agent**, **Food** and **Notification** microservices.

In addition to these methods, a general method that has the signature `sub(routingKey: string, callback: (message: any) => void): Promise<void>` was created, making it possible to subscribe to other message events that can be monitored on the bus by future microservices.

### Library sub events

Below are links to pages that describe the `subscribe` events already defined by the library, separated by microservice:

- [Account](https://github.com/ocariot/rabbitmq-client-node/wiki/Subscribe-Account-Message)

- [IoT Tracking](https://github.com/ocariot/rabbitmq-client-node/wiki/Subscribe-IoT-Tracking-Message)

- [Data Sync Agent](https://github.com/ocariot/rabbitmq-client-node/wiki/Subscribe-Data-Sync-Agent-Message)
    
- [Food](https://github.com/ocariot/rabbitmq-client-node/wiki/Subscribe-Food-Message)

- [Notification](https://github.com/ocariot/rabbitmq-client-node/wiki/Subscribe-Notification-Message)

- [General Event](https://github.com/ocariot/rabbitmq-client-node/wiki/Subscribe-General-Message)