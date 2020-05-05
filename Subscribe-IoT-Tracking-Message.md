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

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("iot.tracking.app")

function subCallback(message){
    console.log(message)
}

ocariot.subSavePhysicalActivity(subCallback)
```

> Message received

```
{
    event_name: 'PhysicalActivitySaveEvent',
    timestamp: '2020-05-05T10:31:32.727Z',
    physicalactivity: {
        id: '5eb14084a94922207cb8768e',
        start_time: '2020-05-05T12:52:59',
        end_time: '2020-05-05T13:12:37',
        duration: 1178000,
        child_id: '5a62be07d6f33400146c9b61',
        name: 'Walk',
        calories: 109,
        steps: 1407,
        distance: 800,
        levels: [
            { name: 'sedentary', duration: 120000 },
            { name: 'lightly', duration: 60000 },
            { name: 'fairly', duration: 540000 },
            { name: 'very', duration: 420000 }
        ],
        heart_rate: {
            average: 107,
            out_of_range_zone: { min: 30, max: 91, duration: 0 },
            fat_burn_zone: { min: 91, max: 127, duration: 600000 },
            cardio_zone: { min: 127, max: 154, duration: 0 },
            peak_zone: { min: 154, max: 220, duration: 0 }
        }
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

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("iot.tracking.app")

function subCallback(message){
    console.log(message)
}

ocariot.subUpdatePhysicalActivity(subCallback)
```

> Message received

```
{
    event_name: 'PhysicalActivityUpdateEvent',
    timestamp: '2020-05-05T10:47:21.549Z',
    physicalactivity: {
        id: '5eb14084a94922207cb8768e',
        start_time: '2020-05-05T12:52:59',
        end_time: '2020-05-05T13:12:37',
        duration: 1178000,
        child_id: '5a62be07d6f33400146c9b61',
        name: 'Walk',
        calories: 109,
        steps: 1407,
        distance: 800,
        levels: [
            { name: 'sedentary', duration: 120000 },
            { name: 'lightly', duration: 60000 },
            { name: 'fairly', duration: 540000 },
            { name: 'very', duration: 420000 }
        ],
        heart_rate: {
            average: 107,
            out_of_range_zone: { min: 30, max: 91, duration: 0 },
            fat_burn_zone: { min: 91, max: 127, duration: 600000 },
            cardio_zone: { min: 127, max: 154, duration: 0 },
            peak_zone: { min: 154, max: 220, duration: 0 }
        }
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

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("iot.tracking.app")

function subCallback(message){
    console.log(message)
}

ocariot.subDeletePhysicalActivity(subCallback)
```

> Message received

```
{
    event_name: 'PhysicalActivityDeleteEvent',
    timestamp: '2020-05-05T10:48:59.223Z',
    physicalactivity: { 
        id: '5eb1429a30843827631d050e'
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

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("iot.tracking.app")

function subCallback(message){
    console.log(message)
}

ocariot.subSaveSleep(subCallback)
```

> Message received

```
{
    event_name: 'SleepSaveEvent',
    timestamp: '2020-05-05T10:53:18.338Z',
    sleep: {
        id: '5eb1459e30843827631d0534',
        start_time: '2020-05-05T01:40:30',
        end_time: '2020-05-05T09:52:30',
        duration: 29520000,
        child_id: '5a62be07d6f33400146c9b61',
        type: 'classic',
        pattern: {
            data_set: [
                {
                    start_time: '2018-08-18T01:40:30',
                    name: 'restless',
                    duration: 60000
                },
                {
                    start_time: '2018-08-18T01:41:30',
                    name: 'asleep',
                    duration: 360000
                },
                {
                    start_time: '2018-08-18T01:47:30',
                    name: 'restless',
                    duration: 240000
                },
                {
                    start_time: '2018-08-18T02:32:30',
                    name: 'awake',
                    duration: 180000
                }
            ],
            summary: {
                awake: { count: 1, duration: 180000 },
                asleep: { count: 1, duration: 360000 },
                restless: { count: 2, duration: 300000 }
            }
        }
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

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("iot.tracking.app")

function subCallback(message){
    console.log(message)
}

ocariot.subUpdateSleep(subCallback)
```

> Message received

```
{
    event_name: 'SleepUpdateEvent',
    timestamp: '2020-05-05T10:57:18.338Z',
    sleep: {
        id: '5eb1459e30843827631d0534',
        start_time: '2020-05-05T01:40:30',
        end_time: '2020-05-05T09:52:30',
        duration: 29520000,
        child_id: '5a62be07d6f33400146c9b61',
        type: 'classic',
        pattern: {
            data_set: [
                {
                    start_time: '2018-08-18T01:40:30',
                    name: 'restless',
                    duration: 60000
                },
                {
                    start_time: '2018-08-18T01:41:30',
                    name: 'asleep',
                    duration: 360000
                },
                {
                    start_time: '2018-08-18T01:47:30',
                    name: 'restless',
                    duration: 240000
                },
                {
                    start_time: '2018-08-18T02:32:30',
                    name: 'awake',
                    duration: 180000
                }
            ],
            summary: {
                awake: { count: 1, duration: 180000 },
                asleep: { count: 1, duration: 360000 },
                restless: { count: 2, duration: 300000 }
            }
        }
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

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("iot.tracking.app")

function subCallback(message){
    console.log(message)
}

ocariot.subDeleteSleep(subCallback)
```

> Message received

```
{
    event_name: 'SleepDeleteEvent',
    timestamp: '2020-05-05T11:01:20.316Z',
    sleep: { 
        id: '5eb145fb30843827631d0539'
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

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("iot.tracking.app")

function subCallback(message){
    console.log(message)
}

ocariot.subSaveWeight(subCallback)
```

> Message received

```
{
    event_name: 'WeightSaveEvent',
    timestamp: '2020-05-05T11:04:36.902Z',
    weight: {
        id: '5eb1484430843827631d053f',
        timestamp: '2020-05-05T14:40:00',
        value: 70.2,
        unit: 'kg',
        child_id: '5a62be07d6f33400146c9b61',
        body_fat: 20.1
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

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("iot.tracking.app")

function subCallback(message){
    console.log(message)
}

ocariot.subDeleteWeight(subCallback)
```

> Message received

```
{
    event_name: 'WeightDeleteEvent',
    timestamp: '2020-05-05T11:07:53.758Z',
    weight: {
        id: '5eb1484430843827631d053f'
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

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("iot.tracking.app")

function subCallback(message){
    console.log(message)
}

ocariot.subSaveEnvironment(subCallback)
```

> Message received

```
{
    event_name: 'EnvironmentSaveEvent',
    timestamp: '2020-05-05T11:09:40.770Z',
    environment: {
        id: '5eb1497430843827631d0540',
        institution_id: '5a62be07de34500146d9c624',
        location: {
            local: 'indoor',
            room: 'Bloco H sala 01',
            latitude: '-7.2100766',
            longitude: '-35.9175756'
        },
        measurements: [
            { type: 'temperature', value: 35.6, unit: '°C' },
            { type: 'humidity', value: 42.2, unit: '%' },
            { type: 'pm1', value: 0.57, unit: 'µm' },
            { type: 'pm2.5', value: 1.9, unit: 'µm' },
            { type: 'pm10', value: 7.9, unit: 'µm' }
        ],
        climatized: true,
        timestamp: '2020-05-05T14:40:00.000Z'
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

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("iot.tracking.app")

function subCallback(message){
    console.log(message)
}

ocariot.subDeleteEnvironment(subCallback)
```

> Message received

```
{
    event_name: 'EnvironmentDeleteEvent',
    timestamp: '2020-05-05T11:11:49.465Z',
    environment: {
        id: '5eb1497430843827631d0540'
    }
}
```

---

##### Method to subscribe in LogSaveEvent.

```TypeScript
subSaveLog(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("iot.tracking.app")

function subCallback(message){
    console.log(message)
}

ocariot.subSaveLog(subCallback)
```

> Message received

```
{
    event_name: 'LogSaveEvent',
    timestamp: '2020-05-05T11:17:14.247Z',
    log: {
        id: '5a62be07de34500146d9c544',
        date: '2020-05-05',
        value: 200,
        type: 'calories',
        child_id: '5a62be07de34500146d9c624'
    }
}
```