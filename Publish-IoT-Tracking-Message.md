### Table of Contents

- Event publication

  - [PhysicalActivitySaveEvent](#method-to-publish-the-physicalactivitysaveevent-event-to-the-bus)
  - [PhysicalActivityUpdateEvent](#method-to-publish-the-physicalactivityupdateevent-event-to-the-bus)
  - [PhysicalActivityDeleteEvent](#method-to-publish-the-physicalactivitydeleteevent-event-to-the-bus)
  - [SleepSaveEvent](#method-to-publish-the-sleepsaveevent-event-to-the-bus)
  - [SleepUpdateEvent](#method-to-publish-the-sleepupdateevent-event-to-the-bus)
  - [SleepDeleteEvent](#method-to-publish-the-sleepdeleteevent-event-to-the-bus)
  - [WeightSaveEvent](#method-to-publish-the-weightsaveevent-event-to-the-bus)
  - [WeightDeleteEvent](#method-to-publish-the-weightdeleteevent-event-to-the-bus)
  - [EnvironmentSaveEvent](#method-to-publish-the-environmentsaveevent-event-to-the-bus)
  - [EnvironmentDeleteEvent](#method-to-publish-the-environmentdeleteevent-event-to-the-bus)
  - [LogSaveEvent](#method-to-publish-the-logsaveevent-event-to-the-bus)

*Parameter:*

- `<resourceName>: any` - Message that will be forwarded through the bus;

*Return:*

- `Promise<void>` - Promise will not return anything if the event has been successfully published. In case of an error, an exception will be returned.

---

##### Method to publish the PhysicalActivitySaveEvent event to the bus

```TypeScript
pubSavePhysicalActivity(activity: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('iot.tracking.app')

const message = {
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

ocariot.pubSavePhysicalActivity(message)
```

---

##### Method to publish the PhysicalActivityUpdateEvent event to the bus

```TypeScript
pubUpdatePhysicalActivity(activity: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('iot.tracking.app')

const message = {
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

ocariot.pubUpdatePhysicalActivity(message)
```

---

##### Method to publish the PhysicalActivityDeleteEvent event to the bus

```TypeScript
pubDeletePhysicalActivity(activity: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('iot.tracking.app')

const message = {
    'id': '5a62be07de34500146d9c544'
}

ocariot.pubDeletePhysicalActivity(message)
```

---

##### Method to publish the SleepSaveEvent event to the bus

```TypeScript
pubSaveSleep(sleep: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('iot.tracking.app')

const message = {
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

ocariot.pubSaveSleep(message)
```

---

##### Method to publish the SleepUpdateEvent event to the bus

```TypeScript
pubUpdateSleep(sleep: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('iot.tracking.app')

const message = {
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

ocariot.pubUpdateSleep(message)
```

---

##### Method to publish the SleepDeleteEvent event to the bus

```TypeScript
pubDeleteSleep(sleep: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('iot.tracking.app')

const message = {
    'id': '3bc1274329fb282470e45004'
}

ocariot.pubDeleteSleep(message)

```
---

##### Method to publish the WeightSaveEvent event to the bus

```TypeScript
pubSaveWeight(weight: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('iot.tracking.app')

const message = {
    'id': '5a62be07de34500146d9c544',
    'timestamp': '2020-04-20T14:40:00Z',
    'value': 70.2,
    'unit': 'kg',
    'child_id': '5a62be07de34500146d9c544',
    'body_fat': 20.1
}

ocariot.pubSaveWeight(message)
```

---

##### Method to publish the WeightDeleteEvent event to the bus

```TypeScript
pubDeleteWeight(weight: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('iot.tracking.app')

const message = {
    'id': '5a62be07de34500146d9c544'
}

ocariot.pubDeleteWeight(message)
```

---

##### Method to publish the EnvironmentSaveEvent event to the bus

```TypeScript
pubSaveEnvironment(environment: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('iot.tracking.app')

const message = {
    'id': '5a62be07de34500146d9c544',
    'institution_id': '5a62be07de34500146d9c624',
    'location': {
        'local': 'indoor',
        'room': 'Bloco H sala 01',
        'latitude': '-7.2100766',
        'longitude': '-35.9175756'
    },
    'measurements': [
        {
            'type': 'temperature',
            'value': 35.6,
            'unit': '°C'
        },
        {
            'type': 'humidity',
            'value': 42.2,
            'unit': '%'
        }
    ],
    'climatized': true,
    'timestamp': '2020-04-19T14:40:00Z'
}

ocariot.pubSaveEnvironment(message)
```

---

##### Method to publish the EnvironmentDeleteEvent event to the bus

```TypeScript
pubDeleteEnvironment(environment: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('iot.tracking.app')

const message = {
    'id': '5a62be07de34500146d9c544'
}

ocariot.pubDeleteEnvironment(message)
```

Example of use 2 (with an array of environments):

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('iot.tracking.app')

const message = [
    {
        'id': '5a62be07de34500146d9c544',
        'institution_id': '5a62be07de34500146d9c624',
        'location': {
            'local': 'indoor',
            'room': 'Bloco H sala 01',
            'latitude': '-7.2100766',
            'longitude': '-35.9175756'
        },
        'measurements': [
            {
                'type': 'temperature',
                'value': 35.6,
                'unit': '°C'
            },
            {
                'type': 'humidity',
                'value': 42.2,
                'unit': '%'
            }
        ],
        'climatized': true,
        'timestamp': '2020-04-19T14:40:00Z'
    }
]

ocariot.pubDeleteEnvironment(message)
```

---

##### Method to publish the LogSaveEvent event to the bus

```TypeScript
pubSaveLog(log: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('iot.tracking.app')

const message = {
    'id': '5a62be07de34500146d9c544',
    'date': '2020-04-10',
    'value': 200,
    'type': 'calories',
    'child_id': '5a62be07de34500146d9c624'
}

ocariot.pubSaveLog(message)
```