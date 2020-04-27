In order to exchange messages, the library uses direct type exchange, which in turn uses routing keys, where the message is routed to the queues whose binding connection key exactly matches the message routing key. For more details on these concepts see [here >>](https://www.cloudamqp.com/blog/2015-09-03-part4-rabbitmq-for-beginners-exchanges-routing-keys-bindings.html#direct-exchange).

But you don't have to worry about understanding all the concepts, because to publish on the message bus you don't have to worry about creating/managing connection, channel or exchange, the library will do all the heavy lifting for you. 

In addition, there are specific functions that define each event supported by the OCARIoT platform. Currently, events from the **Account**, **IoT Tracking**, **Data Sync Agent**, **Food** and **Notification** microservices are defined.

There is also a generic function that has the signature: `pub(routingKey: string, body: any): Promise<void>` that allows the publication of generic events, this is useful for publishing events that have not yet been registered in the library, however, in the ideal scenario, its use should be avoided , as it allows the publication of events that are not following the pre-defined pattern.

Every event published through registered functions has the message in the following pattern:

```js
{
   "event_name": string,
   "timestamp": string,
   "{RESOURCE}": object
}
```
- **event_name**: Camel case event name in format `{RESOURCE}{ACTION}Event`. 
  - **{RESOURCE}** - Resource name. For example, `User`.
  - **{ACTION}** - Action that the event represents. For example, `Delete`
  - **Exemplo:** `UserDeleteEvent`
    
- **timestamp**: Date and time of the moment when the event was published, in UTC format according to ISO 8601. For example, `2019-07-16T11:42:09.424Z`
- **{RESOURCE}**: Name of the lowercase resource that represents the event. For example, `user` or `physicalactivity`. Its value must be the object with the resource data.

Therefore, when the **Account** microservice publishes the `UserDeleteEvent` event, the published message will have the following format:

```js
{
  "event_name": "UserDeleteEvent",
  "timestamp": "2019-07-16T11:42:09.424Z",
  "user": {
    "id": "5da66923945259b3235a8c98",
    "type": "child",
    "username": "BR0001"
  }
}
```

The library itself is responsible for assembling the message in the established format, just pass as a parameter the resource that will be sent through the event. In cases where the generic function is used, you must assemble the message in the format illustrated above, to maintain the message exchange pattern.


### Library pub events

Each OCARIoT microservice is responsible for publishing events relevant to the resources of its own domain. Below are links to pages that describe the `publish` events already defined by the library, separated by microservice:

- [Account](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-Account-Message)

- [IoT Tracking](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-IoT-Tracking-Message)

- [Data Sync Agent](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-Data-Sync-Agent-Message)
    
- [Food](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-Food-Message)

- [Notification](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-Notification-Message)

- [General Event](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-General-Message)