### Table of Contents

- Event subscribe

  - [FitbitLastSyncEvent](#method-to-subscribe-in-FitbitLastSyncEvent)
  - [FitbitAuthErrorEvent](#method-to-subscribe-in-FitbitAuthErrorEvent)
  - [FitbitRevokeEvent](#method-to-subscribe-in-FitbitRevokeEvent)
  - [PhysicalActivitySyncEvent](#method-to-subscribe-in-physicalactivitysyncevent) 
  - [SleepSyncEvent](#method-to-subscribe-in-sleepsyncevent) 
  - [WeightSyncEvent](#method-to-subscribe-in-weightsyncevent) 
  - [LogSyncEvent](#method-to-subscribe-in-logsyncevent)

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

##### Method to subscribe in FitbitLastSyncEvent.

```TypeScript
subFitbitLastSync(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("ds.app")

function subCallback(message){
    console.log(message)
}

ocariot.subFitbitLastSync(subCallback)
```

> Message received

```
{
    event_name: 'FitbitLastSyncEvent',
    timestamp: '2020-05-05T11:41:54.579Z',
    fitbit: {
        child_id: '5a62be07de34500146d9c544',
        last_sync: '2020-04-29T14:40:00Z'   
    }
}
```

---

##### Method to subscribe in FitbitAuthErrorEvent.

```TypeScript
subFitbitAuthError(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("ds.app")

function subCallback(message){
    console.log(message)
}

ocariot.subFitbitAuthError(subCallback)
```

> Message received

```
{
    event_name: 'FitbitAuthErrorEvent',
    timestamp: '2020-05-05T11:44:21.628Z',
    fitbit: {
        child_id: '5a62be07de34500146d9c544',
        error: {
            code: 1500,
            message: 'An internal server error has occurred.',
            description: 'Check all parameters of the operation being requested.'
        }
    }
}
```

---

##### Method to subscribe in FitbitRevokeEvent.

```TypeScript
subFitbitRevoke(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("ds.app")

function subCallback(message){
    console.log(message)
}

ocariot.subFitbitRevoke(subCallback)
```

> Message received

```
{
    event_name: 'FitbitRevokeEvent',
    timestamp: '2020-05-05T11:46:14.731Z',
    fitbit: {
        child_id: '5a62be07de34500146d9c544'
    }
}
```

---

##### Method to subscribe in PhysicalActivitySyncEvent.

```TypeScript
subSyncPhysicalActivity(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("ds.app")

function subCallback(message){
    console.log(message)
}

ocariot.subSyncPhysicalActivity(subCallback)
```

> Message received

```
{
    event_name: 'PhysicalActivitySyncEvent',
    timestamp: '2020-05-05T11:29:21.632Z',
    physicalactivity: [
        {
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
    ]
}
```

---

##### Method to subscribe in SleepSyncEvent.

```TypeScript
subSyncSleep(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("ds.app")

function subCallback(message){
    console.log(message)
}

ocariot.subSyncSleep(subCallback)
```

> Message received

```
{
    event_name: 'SleepSyncEvent',
    timestamp: '2020-05-05T11:30:38.443Z',
    sleep: [
        {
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
    ]
}
```

---

##### Method to subscribe in WeightSyncEvent.

```TypeScript
subSyncWeight(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("ds.app")

function subCallback(message){
    console.log(message)
}

ocariot.subSyncWeight(subCallback)
```

> Message received

```
{
    event_name: 'WeightSyncEvent',
    timestamp: '2020-05-05T11:30:56.813Z',
    weight: [
        {
            id: '5eb1484430843827631d053f',
            timestamp: '2020-05-05T14:40:00',
            value: 70.2,
            unit: 'kg',
            child_id: '5a62be07d6f33400146c9b61',
            body_fat: 20.1
        }
    ]
}
```

---

##### Method to subscribe in LogSyncEvent.

```TypeScript
subSyncLog(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("ds.app")

function subCallback(message){
    console.log(message)
}

ocariot.subSyncLog(subCallback)
```

> Message received

```
{
    event_name: 'LogSyncEvent',
    timestamp: '2020-05-05T11:31:35.358Z',
    log: [
        {
            id: '5a62be07de34500146d9c544',
            date: '2020-05-05',
            value: 200,
            type: 'calories',
            child_id: '5a62be07de34500146d9c624'
        }
    ]
}
```