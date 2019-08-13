### Table of Contents
- [Publicação do evento PhysicalActivitySaveEvent](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-Activity-Message/_edit#m%C3%A9todo-para-publicar-o-evento-physicalactivitysaveevent-no-barramento)
- [Publicação do evento PhysicalActivityUpdateEvent](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-Activity-Message/_edit#m%C3%A9todo-para-publicar-o-evento-physicalactivityupdateevent-no-barramento)
- [Publicação do evento PhysicalActivityDeleteEvent](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-Activity-Message/_edit#m%C3%A9todo-para-publicar-o-evento-physicalactivitydeleteevent-no-barramento)
- [Publicação do evento SleepSaveEvent](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-Activity-Message/_edit#m%C3%A9todo-para-publicar-o-evento-sleepsaveevent-no-barramento)
- [Publicação do evento SleepUpdateEvent](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-Activity-Message/_edit#m%C3%A9todo-para-publicar-o-evento-sleepupdateevent-no-barramento)
- [Publicação do evento SleepDeleteEvent](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-Activity-Message/_edit#m%C3%A9todo-para-publicar-o-evento-sleepdeleteevent-no-barramento)
- [Publicação do evento WeightSaveEvent](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-Activity-Message/_edit#m%C3%A9todo-para-publicar-o-evento-weightsaveevent-no-barramento)
- [Publicação do evento WeightDeleteEvent](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-Activity-Message/_edit#m%C3%A9todo-para-publicar-o-evento-weightdeleteevent-no-barramento)
- [Publicação do evento BodyFatSaveEvent](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-Activity-Message/_edit#m%C3%A9todo-para-publicar-o-evento-bodyfatsaveevent-no-barramento)
- [Publicação do evento BodyFatDeleteEvent](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-Activity-Message/_edit#m%C3%A9todo-para-publicar-o-evento-bodyfatdeleteevent-no-barramento)
- [Publicação do evento EnvironmentSaveEvent](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-Activity-Message/_edit#m%C3%A9todo-para-publicar-o-evento-environmentsaveevent-no-barramento)
- [Publicação do evento EnvironmentDeleteEvent](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-Activity-Message/_edit#m%C3%A9todo-para-publicar-o-evento-environmentdeleteevent-no-barramento)

*Parâmetro:*

- `<resourceName>: any` - Messagem que será encaminhada atráves do barramento;

*Retorno:*

- `Promise<void>` - A Promise não retornará nada, caso o subscribe no evento tenha sido realizada com sucesso. Em caso de erro, um exceção será retornada.

---

##### Método para publicar o evento PhysicalActivitySaveEvent no barramento
```TypeScript
pubSavePhysicalActivity(activity: any): Promise<void>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Activity Tracking")

const message = {
    "id": "5a62be07de34500146d9c544",
    "name": "Walk",
    "start_time": "2018-12-14T12:52:59Z",
    "end_time": "2018-12-14T13:12:37Z",
    "duration": 1178000,
    "calories": 109,
    "steps": 1407,
    "levels": [
        {
            "name": "sedentary",
            "duration": 120000
        },
        {
            "name": "lightly",
            "duration": 60000
        },
        {
            "name": "fairly",
            "duration": 540000
        },
        {
            "name": "very",
            "duration": 420000
        }
    ],
    "heart_rate": {
        "average": 107,
        "out_of_range_zone": {
            "min": 30,
            "max": 91,
            "duration": 0
        },
        "fat_burn_zone": {
            "min": 91,
            "max": 127,
            "duration": 600000
        },
        "cardio_zone": {
            "min": 127,
            "max": 154,
            "duration": 0
        },
        "peak_zone": {
            "min": 154,
            "max": 220,
            "duration": 0
        }
    },
    "child_id": "5a62be07de34500146d9c544"
}

ocariot.pubSavePhysicalActivity(message)
```

---

##### Método para publicar o evento PhysicalActivityUpdateEvent no barramento
```TypeScript
pubUpdatePhysicalActivity(activity: any): Promise<void>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Activity Tracking")

const message = {
    "id": "5a62be07de34500146d9c544",
    "name": "Walk",
    "start_time": "2018-12-14T12:52:59Z",
    "end_time": "2018-12-14T13:12:37Z",
    "duration": 1178000,
    "calories": 109,
    "steps": 1407,
    "levels": [
        {
            "name": "sedentary",
            "duration": 120000
        },
        {
            "name": "lightly",
            "duration": 60000
        },
        {
            "name": "fairly",
            "duration": 540000
        },
        {
            "name": "very",
            "duration": 420000
        }
    ],
    "heart_rate": {
        "average": 107,
        "out_of_range_zone": {
            "min": 30,
            "max": 91,
            "duration": 0
        },
        "fat_burn_zone": {
            "min": 91,
            "max": 127,
            "duration": 600000
        },
        "cardio_zone": {
            "min": 127,
            "max": 154,
            "duration": 0
        },
        "peak_zone": {
            "min": 154,
            "max": 220,
            "duration": 0
        }
    },
    "child_id": "5a62be07de34500146d9c544"
}

ocariot.pubUpdatePhysicalActivity(message)

```

---

##### Método para publicar o evento PhysicalActivityDeleteEvent no barramento
```TypeScript
pubDeletePhysicalActivity(activity: any): Promise<void>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Activity Tracking")

const message = {
    "id": "5a62be07de34500146d9c544",
    "name": "Walk",
    "start_time": "2018-12-14T12:52:59Z",
    "end_time": "2018-12-14T13:12:37Z",
    "duration": 1178000,
    "calories": 109,
    "steps": 1407,
    "levels": [
        {
            "name": "sedentary",
            "duration": 120000
        },
        {
            "name": "lightly",
            "duration": 60000
        },
        {
            "name": "fairly",
            "duration": 540000
        },
        {
            "name": "very",
            "duration": 420000
        }
    ],
    "heart_rate": {
        "average": 107,
        "out_of_range_zone": {
            "min": 30,
            "max": 91,
            "duration": 0
        },
        "fat_burn_zone": {
            "min": 91,
            "max": 127,
            "duration": 600000
        },
        "cardio_zone": {
            "min": 127,
            "max": 154,
            "duration": 0
        },
        "peak_zone": {
            "min": 154,
            "max": 220,
            "duration": 0
        }
    },
    "child_id": "5a62be07de34500146d9c544"
}

ocariot.pubDeletePhysicalActivity(message)
```

---

##### Método para publicar o evento SleepSaveEvent no barramento
```TypeScript
pubSaveSleep(sleep: any): Promise<void>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Activity Tracking")

const message = {
    "id": "3bc1274329fb282470e45004",
    "start_time": "2018-08-18T01:40:30Z",
    "end_time": "2018-08-18T09:52:30Z",
    "duration": 29520000,
    "pattern": {
        "data_set": [
            {
                "start_time": "2018-08-18T01:40:30.00Z",
                "name": "restless",
                "duration": 60000
            },
            {
                "start_time": "2018-08-18T01:41:30.00Z",
                "name": "asleep",
                "duration": 360000
            },
            {
                "start_time": "2018-08-18T01:47:30.00Z",
                "name": "awake",
                "duration": 240000
            }
        ],
        "summary": {
            "asleep": {
                "count": 1,
                "duration": 360000
            },
            "awake": {
                "count": 1,
                "duration": 240000
            },
            "restless": {
                "count": 1,
                "duration": 60000
            }
        }
    },
    "type": "classic",
    "child_id": "5a62be07de34500146d9c544"
}

ocariot.pubSaveSleep(message)
```

---

##### Método para publicar o evento SleepUpdateEvent no barramento
```TypeScript
pubUpdateSleep(sleep: any): Promise<void>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Activity Tracking")

const message = {
    "id": "3bc1274329fb282470e45004",
    "start_time": "2018-08-18T01:40:30Z",
    "end_time": "2018-08-18T09:52:30Z",
    "duration": 29520000,
    "pattern": {
        "data_set": [
            {
                "start_time": "2018-08-18T01:40:30.00Z",
                "name": "restless",
                "duration": 60000
            },
            {
                "start_time": "2018-08-18T01:41:30.00Z",
                "name": "asleep",
                "duration": 360000
            },
            {
                "start_time": "2018-08-18T01:47:30.00Z",
                "name": "awake",
                "duration": 240000
            }
        ],
        "summary": {
            "asleep": {
                "count": 1,
                "duration": 360000
            },
            "awake": {
                "count": 1,
                "duration": 240000
            },
            "restless": {
                "count": 1,
                "duration": 60000
            }
        }
    },
    "type": "classic",
    "child_id": "5a62be07de34500146d9c544"
}

ocariot.pubUpdateSleep(message)
```

---

##### Método para publicar o evento SleepDeleteEvent no barramento
```TypeScript
pubDeleteSleep(sleep: any): Promise<void>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Activity Tracking")

const message = {
    "id": "3bc1274329fb282470e45004",
    "start_time": "2018-08-18T01:40:30Z",
    "end_time": "2018-08-18T09:52:30Z",
    "duration": 29520000,
    "pattern": {
        "data_set": [
            {
                "start_time": "2018-08-18T01:40:30.00Z",
                "name": "restless",
                "duration": 60000
            },
            {
                "start_time": "2018-08-18T01:41:30.00Z",
                "name": "asleep",
                "duration": 360000
            },
            {
                "start_time": "2018-08-18T01:47:30.00Z",
                "name": "awake",
                "duration": 240000
            }
        ],
        "summary": {
            "asleep": {
                "count": 1,
                "duration": 360000
            },
            "awake": {
                "count": 1,
                "duration": 240000
            },
            "restless": {
                "count": 1,
                "duration": 60000
            }
        }
    },
    "type": "classic",
    "child_id": "5a62be07de34500146d9c544"
}

ocariot.pubDeleteSleep(message)

```
---

##### Método para publicar o evento WeightSaveEvent no barramento
```TypeScript
pubSaveWeight(weight: any): Promise<void>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Activity Tracking")

const message = {
    "id": "5a62be07de34500146d9c544",
    "timestamp": "2019-06-20T14:40:00Z",
    "value": 70.2,
    "unit": "kg",
    "child_id": "5a62be07de34500146d9c544",
    "body_fat": 20.1
}

ocariot.pubSaveWeight(message)
```

---

##### Método para publicar o evento WeightDeleteEvent no barramento
```TypeScript
pubDeleteWeight(weight: any): Promise<void>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Activity Tracking")

const message = {
    "id": "5a62be07de34500146d9c544",
    "timestamp": "2019-06-20T14:40:00Z",
    "value": 70.2,
    "unit": "kg",
    "child_id": "5a62be07de34500146d9c544",
    "body_fat": 20.1
}

ocariot.pubDeleteWeight(message)
```

---

##### Método para publicar o evento BodyFatSaveEvent no barramento
```TypeScript
pubSaveBodyFat(bodyfat: any): Promise<void>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Activity Tracking")

const message = {
    "id": "5a62be07de34500146d9c544",
    "timestamp": "2019-06-20T14:40:00Z",
    "value": 20.2,
    "unit": "%",
    "child_id": "5a62be07de34500146d9c544"
}

ocariot.pubSaveBodyFat(message)
```

---

##### Método para publicar o evento BodyFatDeleteEvent no barramento
```TypeScript
pubDeleteBodyFat(bodyfat: any): Promise<void>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Activity Tracking")

const message = {
    "id": "5a62be07de34500146d9c544",
    "timestamp": "2019-06-20T14:40:00Z",
    "value": 20.2,
    "unit": "%",
    "child_id": "5a62be07de34500146d9c544"
}

ocariot.pubDeleteBodyFat(message)

```

---

##### Método para publicar o evento EnvironmentSaveEvent no barramento
```TypeScript
pubSaveEnvironment(environment: any): Promise<void>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Activity Tracking")

const message = {
    "id": "5a62be07de34500146d9c544",
    "institution_id": "5a62be07de34500146d9c624",
    "location": {
        "local": "indoor",
        "room": "Bloco H sala 01",
        "latitude": -7.2100766,
        "longitude": -35.9175756
    },
    "temperature": {
        "value": 28.6,
        "unit": "°C"
    },
    "humidity": {
        "value": 42.2,
        "unit": "%"
    },
    "climatized": true,
    "timestamp": "2018-11-19T14:40:00Z"
}

ocariot.pubSaveEnvironment(message)
```

---

##### Método para publicar o evento EnvironmentDeleteEvent no barramento
```TypeScript
pubDeleteEnvironment(environment: any): Promise<void>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Activity Tracking")

const message = {
    "id": "5a62be07de34500146d9c544",
    "institution_id": "5a62be07de34500146d9c624",
    "location": {
        "local": "indoor",
        "room": "Bloco H sala 01",
        "latitude": -7.2100766,
        "longitude": -35.9175756
    },
    "temperature": {
        "value": 28.6,
        "unit": "°C"
    },
    "humidity": {
        "value": 42.2,
        "unit": "%"
    },
    "climatized": true,
    "timestamp": "2018-11-19T14:40:00Z"
}

ocariot.pubDeleteEnvironment(message)
```
