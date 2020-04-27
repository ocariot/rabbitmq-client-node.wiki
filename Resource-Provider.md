This section will demonstrate how to provide resources on the bus.

In general, all resources that are provided through specific methods, that is, referring to the microservices currently supported by the platform, should be implemented considering that the return of these will be the response sent to the respective requestor of the resource.

Currently, provide methods are defined for some resources of **Account**, **IoT Tracking**, **Food** and **Data Processing** microservices.

In addition to these methods, a general method that has the signature `provide(name: string, func: (...any) => any): void` was created, making it possible to provide other message events that are not pre-defined in the library.

### Library provide events

Below are links to pages that describe the `provide` events already defined by the library, separated by microservice:

- [Account](https://github.com/ocariot/rabbitmq-client-node/wiki/Account-Microservice-Resource-Provider)

- [IoT Tracking](https://github.com/ocariot/rabbitmq-client-node/wiki/Activity-Microservice-Resource-Provider)

- [Data Sync Agent](https://github.com/ocariot/rabbitmq-client-node/wiki/Subscribe-DS-Agent)
    
- [Food](https://github.com/ocariot/rabbitmq-client-node/wiki/Subscribe-Food)

- [Notification](https://github.com/ocariot/rabbitmq-client-node/wiki/Subscribe-Notification)

- [General Event](https://github.com/ocariot/rabbitmq-client-node/wiki/General-Resource-Provider)