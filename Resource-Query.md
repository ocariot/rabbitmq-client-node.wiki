Through the methods described in this topic, it will be possible to make requests to microservices that provide queries to some resources under your responsibility. The requests made will wait for a response from a provider during the number of milliseconds previously defined in [connection options](https://github.com/ocariot/rabbitmq-client-node/wiki/Connection#IConnectionOption).

And, this library considers the provision of unmapped resources in any of the currently supported microservices, this through the [general method](https://github.com/ocariot/rabbitmq-client-node/wiki/General-Resource-Provider) to provide resources. Therefore, it is also necessary to offer a general method for making requests. In this way, making it possible to make requests for resources currently not available.

### Library get events

Below are links to pages that describe the `get` events already defined by the library, separated by microservice:

- [Account](https://github.com/ocariot/rabbitmq-client-node/wiki/Account-Microservice-Resource-Requester)

- [IoT Tracking](https://github.com/ocariot/rabbitmq-client-node/wiki/Activity-Microservice-Resource-Requester)

- [Data Sync Agent](https://github.com/ocariot/rabbitmq-client-node/wiki/Subscribe-DS-Agent)
    
- [Food](https://github.com/ocariot/rabbitmq-client-node/wiki/Subscribe-Food)

- [Notification](https://github.com/ocariot/rabbitmq-client-node/wiki/Subscribe-Notification)

- [General Event](https://github.com/ocariot/rabbitmq-client-node/wiki/General-Resource-Query)