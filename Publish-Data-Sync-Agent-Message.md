### Table of Contents

- Event publication

  - [FitbitLastSyncEvent](#method-to-publish-the-fitbitlastsyncevent-event-to-the-bus)
  - [FitbitAuthErrorEvent](#method-to-publish-the-fitbitautherrorevent-event-to-the-bus)
  - [FitbitRevokeEvent](#method-to-publish-the-fitbitrevokeevent-event-to-the-bus)
  - [PhysicalActivitySyncEvent](#method-to-publish-the-physicalactivitysyncevent-event-to-the-bus)
  - [SleepSyncEvent](#method-to-publish-the-sleepsyncevent-event-to-the-bus)
  - [WeightSyncEvent](#method-to-publish-the-weightsyncevent-event-to-the-bus)
  - [LogSyncEvent](#method-to-publish-the-logsyncevent-event-to-the-bus)

*Parameter:*

- `<resourceName>: any` - Message that will be forwarded through the bus;

*Return:*

- `Promise<void>` - Promise will not return anything if the event has been successfully published. In case of an error, an exception will be returned.

---

##### Method to publish the FitbitLastSyncEvent event to the bus

```TypeScript
pubFitbitLastSync(activity: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('ds.app')

const message = {
    'child_id': '5a62be07de34500146d9c544',
    'last_sync': '2020-04-25T14:40:00Z'   
}

ocariot.pubFitbitLastSync(message)
```

---

##### Method to publish the FitbitAuthErrorEvent event to the bus

```TypeScript
pubFitbitAuthError(activity: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('ds.app')

const message = {
    'child_id': '5a62be07de34500146d9c544',
    'error': {
        'code': 1500,
        'message': 'An internal server error has occurred.',
        'description': 'Check all parameters of the operation being requested.'
    }
}

ocariot.pubFitbitAuthError(message)
```

---

##### Method to publish the FitbitRevokeEvent event to the bus

```TypeScript
pubFitbitRevoke(activity: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('ds.app')

const message = {
    'child_id': '5a62be07de34500146d9c544'
}

ocariot.pubFitbitRevoke(message)
```

---

##### Method to publish the PhysicalActivitySyncEvent event to the bus

```TypeScript
pubSyncPhysicalActivity(activity: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('ds.app')

const message = [
    {
        'id': '5a62be07de34500146d9c544',
        'name': 'Walk',
        'start_time': '2020-04-14T12:52:59Z',
        'end_time': '2020-04-14T13:12:37Z',
        'duration': 1178000,
        'calories': 109,
        'steps': 1407,
        'distance': 800,
        'levels': [
            {
                'name': 'sedentary',
                'duration': 120000
            },
            {
                'name': 'lightly',
                'duration': 60000
            },
            {
                'name': 'fairly',
                'duration': 540000
            },
            {
                'name': 'very',
                'duration': 420000
            }
        ],
        'heart_rate': {
            'average': 107,
            'out_of_range_zone': {
                'min': 30,
                'max': 91,
                'duration': 0
            },
            'fat_burn_zone': {
                'min': 91,
                'max': 127,
                'duration': 600000
            },
            'cardio_zone': {
                'min': 127,
                'max': 154,
                'duration': 0
            },
            'peak_zone': {
                'min': 154,
                'max': 220,
                'duration': 0
            }
        },
        'child_id': '5a62be07de34500146d9c544'
    }
]

ocariot.pubSyncPhysicalActivity(message)
```

---

##### Method to publish the SleepSyncEvent event to the bus

```TypeScript
pubSyncSleep(sleep: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('ds.app')

const message = [
    {
        'id': '3bc1274329fb282470e45004',
        'start_time': '2020-04-18T01:40:30Z',
        'end_time': '2020-04-18T09:52:30Z',
        'duration': 660000,
        'pattern': {
            'data_set': [
                {
                    'start_time': '2020-04-18T01:40:30.00Z',
                    'name': 'restless',
                    'duration': 60000
                },
                {
                    'start_time': '2020-04-18T01:41:30.00Z',
                    'name': 'asleep',
                    'duration': 360000
                },
                {
                    'start_time': '2020-04-18T01:47:30.00Z',
                    'name': 'awake',
                    'duration': 240000
                }
            ],
            'summary': {
                'asleep': {
                    'count': 1,
                    'duration': 360000
                },
                'awake': {
                    'count': 1,
                    'duration': 240000
                },
                'restless': {
                    'count': 1,
                    'duration': 60000
                }
            }
        },
        'type': 'classic',
        'child_id': '5a62be07de34500146d9c544'
    }
]

ocariot.pubSyncSleep(message)
```

---

##### Method to publish the WeightSyncEvent event to the bus

```TypeScript
pubSyncWeight(weight: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('ds.app')

const message = [
    {
        'id': '5a62be07de34500146d9c544',
        'timestamp': '2020-04-20T14:40:00Z',
        'value': 70.2,
        'unit': 'kg',
        'child_id': '5a62be07de34500146d9c544',
       'body_fat': 20.1
    }
]

ocariot.pubSyncWeight(message)
```

---

##### Method to publish the LogSyncEvent event to the bus

```TypeScript
pubSyncLog(log: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('ds.app')

const message = [
    [
        {
            'date': '2020-04-10',
            'value': 800,
            'type': 'steps',
            'child_id': '5a62be07de34500146d9c624'
        }
    ],
    [
        {
            'date': '2020-04-10',
            'value': 200,
            'type': 'calories',
            'child_id': '5a62be07de34500146d9c624'
        }
    ],
    [
        {
            'date': '2020-04-10',
            'value': 5,
            'type': 'active_minutes',
            'child_id': '5a62be07de34500146d9c624'
        }
    ],
    [
        {
            'date': '2020-04-10',
            'value': 10,
            'type': 'lightly_active_minutes',
            'child_id': '5a62be07de34500146d9c624'
        }
    ],
    [
        {
            'date': '2020-04-10',
            'value': 20,
            'type': 'sedentary_minutes',
            'child_id': '5a62be07de34500146d9c624'
        }
    ]
]

ocariot.pubSyncLog(message)
```