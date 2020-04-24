### Table of Contents
- [Callback Version](#callback-version)
   - [Solicitar recurso PhysicalActivities](#método-para-solicitar-o-recurso-PhysicalActivities)
   - [Solicitar recurso PhysicalActivitiesLogs](#método-para-solicitar-o-recurso-PhysicalActivitiesLogs)
   - [Solicitar recurso Sleep](#método-para-solicitar-o-recurso-Sleep)
   - [Solicitar recurso Weights](#método-para-solicitar-o-recurso-Weights)
   - [Solicitar recurso BodyFats](#método-para-solicitar-o-recurso-BodyFats)
   - [Solicitar recurso Enviroments](#método-para-solicitar-o-recurso-Enviroments)
- [Promise Version](#promise-version)
   - [Solicitar recurso PhysicalActivities](#método-para-solicitar-o-recurso-PhysicalActivities-1)
   - [Solicitar recurso PhysicalActivitiesLogs](#método-para-solicitar-o-recurso-PhysicalActivitiesLogs-1)
   - [Solicitar recurso Sleep](#método-para-solicitar-o-recurso-Sleep-1)
   - [Solicitar recurso Weights](#método-para-solicitar-o-recurso-Weights-1)
   - [Solicitar recurso BodyFats](#método-para-solicitar-o-recurso-BodyFats-1)
   - [Solicitar recurso Enviroments](#método-para-solicitar-o-recurso-Enviroments-1)

#### Callback Version 

*Parâmetros:*

- `query: string` - O parâmetro query é uma string e deve seguir à nomenclatura de query strings da API REST. https://github.com/nutes-uepb/query-strings-parser/wiki/3.4-Filtering. Com isso, é possível realizar filtragens por recursos fornecidos por uma determinada função;
- `callback: (err, result) => void` - Função que será executada quando a ocorrência de um erro for registrado ou quando obtiver a resposta da requisição realizada;
    - `err: Error` - Caso ocorra algum erro, este parâmetro do callback o retornará; 
    - `result: any` - Objeto recebido como resultado da requisição realizada;
- `resource: number` - Parâmetro utilizado ao requisitar o recurso [PhysicalActivitiesLogs](#método-para-solicitar-o-recurso-PhysicalActivitiesLogs), referente ao nome do recurso que se deseja soliticar os logs emitidos;
- `dateStart: number` - Parâmetro utilizado ao requisitar o recurso [PhysicalActivitiesLogs](#método-para-solicitar-o-recurso-PhysicalActivitiesLogs), referente a data inicial que deseja-se soliticar os logs emitidos;
- `dateEnd: number` -  Parâmetro utilizado ao prover o recurso [PhysicalActivitiesLogs](#método-para-solicitar-o-recurso-PhysicalActivitiesLogs), referente a data final que deseja-se soliticar os logs emitidos;

*Retorno:*
- `void` - As funções executadas não terão retorno. Possíveis erros de conexão com o barramento serão retornados no primeiro parâmetro do callback.

---
##### Método para solicitar o recurso PhysicalActivities
```TypeScript
getPhysicalActivities(query: string, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

function responseMessage(err, activities) {
    if (err) {
        // Tratamento do erro
        console.log(err)
        return
    }
    // use o recurso weight
    console.log(activities)
}

const query = "?child_id=5a62be07de34500146d9c544&name=Walk"

ocariot.getPhysicalActivities(query, responseMessage)
```
Exemplo de resposta:
```TypeScript
[
    {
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
]
```
---
##### Método para solicitar o recurso PhysicalActivitiesLogs

```TypeScript
getPhysicalActivitiesLogs(resource: string, date_start: number, date_end: number, callback: (err, result) => void): void
```

Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

function responseMessage(err, logs) {
    if (err) {
        // Tratamento do erro
        console.log(err)
        return
    }
    // use o recurso weight
    console.log(logs)
}

ocariot.getPhysicalActivitiesLogs("steps", 1555977600, 1556323200, responseMessage)
```
Exemplo de resposta:
```TypeScript
[
  {
    "date": "2019-04-23",
    "value": 14100
  },
  {
    "date": "2019-04-24",
    "value": 15687
  },
  {
    "date": "2019-04-25",
    "value": 0
  },
  {
    "date": "2019-04-26",
    "value": 2901
  },
  {
    "date": "2019-04-27",
    "value": 8561
  }
]
```
---
##### Método para solicitar o recurso Sleep

```TypeScript
getSleep(query: string, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

function responseMessage(err, sleep) {
    if (err) {
        // Tratamento do erro
        console.log(err)
        return
    }
    // use o recurso weight
    console.log(sleep)
}

const query = "?type=classic&duration=ge:29520000"

ocariot.getSleep(query, responseMessage)
```

Exemplo de resposta:
```TypeScript
[
  {
    "id": "3bc1274329fb282470e45004",
    "start_time": "2018-08-18T01:40:30Z",
    "end_time": "2018-08-18T09:52:30Z",
    "duration": 660000,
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
]
```

---
##### Método para solicitar o recurso Weights

```TypeScript
getWeights(query: string, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

function responseMessage(err, weights) {
    if (err) {
        // Tratamento do erro
        console.log(err)
        return
    }
    // use o recurso weight
    console.log(weights)
}

const query = "?child_id=5a62be07de34500146d9c544&value=lt:50"

ocariot.getWeights(query, responseMessage)
```

Exemplo de resposta:
```TypeScript
[
    {
        "id": "5a62be07de34500146d9c544",
        "timestamp": "2019-06-20T14:40:00Z",
        "value": 40.2,
        "unit": "kg",
        "child_id": "5a62be07de34500146d9c544",
        "body_fat": 20.1
    },
    {
        "id": "5a62be07de34500146d9c544",
        "timestamp": "2019-07-20T10:10:50Z",
        "value": 40.5,
        "unit": "kg",
        "child_id": "5a62be07de34500146d9c544",
        "body_fat": 20.0
    }
]
```
---
##### Método para solicitar o recurso BodyFats

```TypeScript
getBodyFats(query: string, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

function responseMessage(err, bodyFats) {
    if (err) {
        // Tratamento do erro
        console.log(err)
        return
    }
    // use o recurso weight
    console.log(bodyFats)
}

const query = "?value=gt:20"

ocariot.getBodyFats(query, responseMessage)
```
Exemplo de resposta:
```TypeScript
[
    {
        "id": "5a62be07de34500146d9c544",
        "timestamp": "2019-06-20T14:40:00Z",
        "value": 20.2,
        "unit": "%",
        "child_id": "5a62be07de34500146d9c544"
    }
]
```
---
##### Método para solicitar o recurso Enviroments

```TypeScript
getEnviroments(query: string, callback: (err, result) => void): void 
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

function responseMessage(err, enviroments) {
    if (err) {
        // Tratamento do erro
        console.log(err)
        return
    }
    // use o recurso weight
    console.log(enviroments)
}

const query = "?institution_id=5a62be07de34500146d9c544"

ocariot.getEnviroments(query, responseMessage)
```
Exemplo de resposta:
```TypeScript
[
    {
        "id": "5a62be07de34500146d9c544",
        "institution_id": "5a62be07de34500146d9c544",
        "location": {
            "local": "indoor",
            "room": "Bloco H sala 01",
            "latitude": -7.2100766,
            "longitude": -35.9175756
        },
        "measurements": [
            {
                "type": "temperature",
                "value": 35.6,
                "unit": "°C"
            },
            {
                "type": "humidity",
                "value": 42.2,
                "unit": "%"
            }
        ],
        "climatized": true,
        "timestamp": "2018-11-19T14:40:00Z"
    }
]
```
---

#### Promise Version 
*Parâmetros:*

- `query: string` - O parâmetro query é uma string e deve seguir à nomenclatura de query strings da API REST. https://github.com/nutes-uepb/query-strings-parser/wiki/3.4-Filtering. Com isso, é possível realizar filtragens por recursos fornecidos por uma determinada função;
- `resource: number` - Parâmetro utilizado ao requisitar o recurso [PhysicalActivitiesLogs](#método-para-solicitar-o-recurso-PhysicalActivitiesLogs-1), referente ao nome do recurso que se deseja soliticar os logs emitidos;
- `dateStart: number` - Parâmetro utilizado ao requisitar o recurso [PhysicalActivitiesLogs](#método-para-solicitar-o-recurso-PhysicalActivitiesLogs-1), referente a data inicial que deseja-se soliticar os logs emitidos;
- `dateEnd: number` -  Parâmetro utilizado ao prover o recurso [PhysicalActivitiesLogs](#método-para-solicitar-o-recurso-PhysicalActivitiesLogs-1), referente a data final que deseja-se soliticar os logs emitidos;

*Retorno:*
- ` Promise<any>` - Terá como retorno do objeto referente a requisição realizada. Possíveis erros de conexão com o barramento serão emitidos através deste Promise;

---
##### Método para solicitar o recurso PhysicalActivitiesLogs

```TypeScript
getPhysicalActivities(query: string): Promise<any>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

const query = "?child_id=5a62be07de34500146d9c544&name=Walk"

ocariot.getPhysicalActivities(query)
    .then(activities => {
        // use o recurso weight
        console.log(activities)
    })
    .catch(err => {
        // Tratamento do erro
        console.log(err)
    })
```

Exemplo de resposta:
```TypeScript
[
    {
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
            },utilização
            "peak_zone": {
                "min": 154,
                "max": 220,
                "duration": 0
            }
        },
        "child_id": "5a62be07de34500146d9c544"
    }
]
```
---
##### Método para solicitar o recurso PhysicalActivities
```TypeScript
getPhysicalActivitiesLogs(resource: string, date_start: number, date_end: number): Promise<any>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

ocariot.getPhysicalActivitiesLogs("steps", 1555977600, 1556323200)
    .then(logs => {
        // use o recurso weight
        console.log(logs)
    })
    .catch(err => {
        // Tratamento do erro
        console.log(err)
    })
```
Exemplo de resposta:
```TypeScript
[
  {
    "date": "2019-04-23",
    "value": 14100
  },
  {
    "date": "2019-04-24",
    "value": 15687
  },
  {
    "date": "2019-04-25",
    "value": 0
  },
  {
    "date": "2019-04-26",
    "value": 2901
  },
  {
    "date": "2019-04-27",
    "value": 8561
  }
]
```

---
##### Método para solicitar o recurso Sleep

```TypeScript
getSleep(query: string): Promise<any>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

const query = "?type=classic&duration=ge:29520000"

ocariot.getSleep(query)
    .then(sleep => {
        // use o recurso weight
        console.log(sleep)
    })
    .catch(err => {
        // Tratamento do erro
        console.log(err)
    })
```

Exemplo de resposta:
```TypeScript
[
  {
    "id": "3bc1274329fb282470e45004",
    "start_time": "2018-08-18T01:40:30Z",
    "end_time": "2018-08-18T09:52:30Z",
    "duration": 660000,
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
]
```
---
##### Método para solicitar o recurso Weights

```TypeScript
getWeights(query: string): Promise<any>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

const query = "?child_id=5a62be07de34500146d9c544&value=lt:50"

ocariot
    .getWeights(query)
    .then(weights => {
        // use o recurso weight
        console.log(weights)
    })
    .catch(err => {
        // Tratamento do erro
        console.log(err)
    })
```

Exemplo de resposta:
```TypeScript
[
    {
        "id": "5a62be07de34500146d9c544",
        "timestamp": "2019-06-20T14:40:00Z",
        "value": 40.2,
        "unit": "kg",
        "child_id": "5a62be07de34500146d9c544",
        "body_fat": 20.1
    },
    {
        "id": "5a62be07de34500146d9c544",
        "timestamp": "2019-07-20T10:10:50Z",
        "value": 40.5,
        "unit": "kg",
        "child_id": "5a62be07de34500146d9c544",
        "body_fat": 20.0
    }
]
```
---
##### Método para solicitar o recurso BodyFats

```TypeScript
getBodyFats(query: string): Promise<any>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

const query = "?value=gt:20"

ocariot.getBodyFats(query)
    .then(bodyFats => {
        // use o recurso weight
        console.log(bodyFats)
    })
    .catch(err => {
        // Tratamento do erro
        console.log(err)
    })
```
Exemplo de resposta:
```TypeScript
[
    {
        "id": "5a62be07de34500146d9c544",
        "timestamp": "2019-06-20T14:40:00Z",
        "value": 20.2,
        "unit": "%",
        "child_id": "5a62be07de34500146d9c544"
    }
]
```
---
##### Método para solicitar o recurso Enviroments

```TypeScript
getEnviroments(query: string): Promise<any>  
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

const query = "?institution_id=5a62be07de34500146d9c544"

ocariot.getEnviroments(query)
    .then(enviroments => {
        // use o recurso weight
        console.log(enviroments)
    })
    .catch(err => {
        // Tratamento do erro
        console.log(err)
    })
```

Exemplo de resposta:
```TypeScript
[
    {
        "id": "5a62be07de34500146d9c544",
        "institution_id": "5a62be07de34500146d9c544",
        "location": {
            "local": "indoor",
            "room": "Bloco H sala 01",
            "latitude": -7.2100766,
            "longitude": -35.9175756
        },
        "measurements": [
            {
                "type": "temperature",
                "value": 35.6,
                "unit": "°C"
            },
            {
                "type": "humidity",
                "value": 42.2,
                "unit": "%"
            }
        ],
        "climatized": true,
        "timestamp": "2018-11-19T14:40:00Z"
    }
]
```