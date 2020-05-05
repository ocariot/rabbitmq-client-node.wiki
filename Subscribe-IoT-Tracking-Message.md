### Table of Contents

- Event subscribe

  - [PhysicalActivitySaveEvent](#method-to-subscribe-in-physicalactivitysaveevent) 
  - [PhysicalActivityUpdateEvent](#method-to-subscribe-in-physicalactivityupdateevent) 
  - [PhysicalActivityDeleteEvent](#method-to-subscribe-in-physicalactivitydeleteevent) 
  - [SleepSaveEvent](#method-to-subscribe-in-sleepsaveevent) 
  - [SleepUpdateEvent](#method-to-subscribe-in-sleepupdateevent) 
  - [SleepDeleteEvent](#method-to-subscribe-in-sleepdeleteevent) 
  - [WeightSaveEvent](#method-to-subscribe-in-weightsaveevent) 
  - [WeightDeleteEvent](#method-to-subscribe-in-weightdeleteevent) 
  - [EnvironmentSaveEvent](#method-to-subscribe-in-environmentsaveevent) 
  - [EnvironmentDeleteEvent](#method-to-subscribe-in-environmentdeleteevent)
  - [LogSaveEvent](#method-to-subscribe-in-logsaveevent)

*Parameter:*

- *callback: (message: any) => void* - Function that will be executed when a message is directed by the exchange to the current subscribe;
- The structure of the message that will be returned in the callback is as follows:

```
{
   event_name: string,
   timestamp: string,
   <resourceName>: object
}
```

*Return:*

- *Promise<void>* -  Promise will not return anything if the subscription to the event was successful. In case of an error, an exception will be returned.

##### Method to subscribe in PhysicalActivitySaveEvent.

```TypeScript
subSavePhysicalActivity(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subSavePhysicalActivity(subCallback)
```

> Message received

```
{
    event_name: 'ChildSaveEvent',
    timestamp: '2020-04-28T10:50:50.736Z',
    child: {
        id: '5ea8078be629f33fb7a5e6f6',
        username: 'BR0001',
        institution_id: '5e99d29708cd525fb46d1ed7',
        gender: 'male',
        age: '9.586111111',
        age_calc_date: '2020-04-10',
        fitbit_status: 'none'
    }
}
```

---

##### Method to subscribe in PhysicalActivityUpdateEvent.

```TypeScript
subUpdatePhysicalActivity(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subUpdatePhysicalActivity(subCallback)
```

> Message received

```
{
    event_name: 'ChildSaveEvent',
    timestamp: '2020-04-28T10:50:50.736Z',
    child: {
        id: '5ea8078be629f33fb7a5e6f6',
        username: 'BR0001',
        institution_id: '5e99d29708cd525fb46d1ed7',
        gender: 'male',
        age: '9.586111111',
        age_calc_date: '2020-04-10',
        fitbit_status: 'none'
    }
}
```

---

##### Method to subscribe in PhysicalActivityDeleteEvent.

```TypeScript
subDeletePhysicalActivity(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subDeletePhysicalActivity(subCallback)
```

> Message received

```
{
    event_name: 'ChildSaveEvent',
    timestamp: '2020-04-28T10:50:50.736Z',
    child: {
        id: '5ea8078be629f33fb7a5e6f6',
        username: 'BR0001',
        institution_id: '5e99d29708cd525fb46d1ed7',
        gender: 'male',
        age: '9.586111111',
        age_calc_date: '2020-04-10',
        fitbit_status: 'none'
    }
}
```

---

##### Method to subscribe in SleepSaveEvent.

```TypeScript
subSaveSleep(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subSaveSleep(subCallback)
```

> Message received

```
{
    event_name: 'ChildSaveEvent',
    timestamp: '2020-04-28T10:50:50.736Z',
    child: {
        id: '5ea8078be629f33fb7a5e6f6',
        username: 'BR0001',
        institution_id: '5e99d29708cd525fb46d1ed7',
        gender: 'male',
        age: '9.586111111',
        age_calc_date: '2020-04-10',
        fitbit_status: 'none'
    }
}
```

---

##### Method to subscribe in SleepUpdateEvent.

```TypeScript
subUpdateSleep(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subUpdateSleep(subCallback)
```

> Message received

```
{
    event_name: 'ChildSaveEvent',
    timestamp: '2020-04-28T10:50:50.736Z',
    child: {
        id: '5ea8078be629f33fb7a5e6f6',
        username: 'BR0001',
        institution_id: '5e99d29708cd525fb46d1ed7',
        gender: 'male',
        age: '9.586111111',
        age_calc_date: '2020-04-10',
        fitbit_status: 'none'
    }
}
```

---

##### Method to subscribe in SleepDeleteEvent.

```TypeScript
subDeleteSleep(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subDeleteSleep(subCallback)
```

> Message received

```
{
    event_name: 'ChildSaveEvent',
    timestamp: '2020-04-28T10:50:50.736Z',
    child: {
        id: '5ea8078be629f33fb7a5e6f6',
        username: 'BR0001',
        institution_id: '5e99d29708cd525fb46d1ed7',
        gender: 'male',
        age: '9.586111111',
        age_calc_date: '2020-04-10',
        fitbit_status: 'none'
    }
}
```

---

##### Method to subscribe in WeightSaveEvent.

```TypeScript
subSaveWeight(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subSaveWeight(subCallback)
```

> Message received

```
{
    event_name: 'ChildSaveEvent',
    timestamp: '2020-04-28T10:50:50.736Z',
    child: {
        id: '5ea8078be629f33fb7a5e6f6',
        username: 'BR0001',
        institution_id: '5e99d29708cd525fb46d1ed7',
        gender: 'male',
        age: '9.586111111',
        age_calc_date: '2020-04-10',
        fitbit_status: 'none'
    }
}
```

---

##### Method to subscribe in WeightDeleteEvent.

```TypeScript
subDeleteWeight(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subDeleteWeight(subCallback)
```

> Message received

```
{
    event_name: 'ChildSaveEvent',
    timestamp: '2020-04-28T10:50:50.736Z',
    child: {
        id: '5ea8078be629f33fb7a5e6f6',
        username: 'BR0001',
        institution_id: '5e99d29708cd525fb46d1ed7',
        gender: 'male',
        age: '9.586111111',
        age_calc_date: '2020-04-10',
        fitbit_status: 'none'
    }
}
```

---

##### Method to subscribe in EnvironmentSaveEvent.

```TypeScript
subSaveEnvironment(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subSaveEnvironment(subCallback)
```

> Message received

```
{
    event_name: 'ChildSaveEvent',
    timestamp: '2020-04-28T10:50:50.736Z',
    child: {
        id: '5ea8078be629f33fb7a5e6f6',
        username: 'BR0001',
        institution_id: '5e99d29708cd525fb46d1ed7',
        gender: 'male',
        age: '9.586111111',
        age_calc_date: '2020-04-10',
        fitbit_status: 'none'
    }
}
```

---

##### Method to subscribe in EnvironmentDeleteEvent.

```TypeScript
subDeleteEnvironment(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subDeleteEnvironment(subCallback)
```

> Message received

```
{
    event_name: 'ChildSaveEvent',
    timestamp: '2020-04-28T10:50:50.736Z',
    child: {
        id: '5ea8078be629f33fb7a5e6f6',
        username: 'BR0001',
        institution_id: '5e99d29708cd525fb46d1ed7',
        gender: 'male',
        age: '9.586111111',
        age_calc_date: '2020-04-10',
        fitbit_status: 'none'
    }
}
```