### Table of Contents
- [Callback Version](#callback-version)
   - [Solicitar recurso Children](#método-para-solicitar-o-recurso-Children)
   - [Solicitar recurso Families](#método-para-solicitar-o-recurso-Families)
   - [Solicitar recurso FamilyChildren](#método-para-solicitar-o-recurso-FamilyChildren)
   - [Solicitar recurso Educators](#método-para-solicitar-o-recurso-Educators)
   - [Solicitar recurso EducatorChildrenGroups](#método-para-solicitar-o-recurso-EducatorChildrenGroups)
   - [Solicitar recurso HealthProfessionals](#método-para-solicitar-o-recurso-HealthProfessionals)
   - [Solicitar recurso HealthProfessionalChildrenGroups](#método-para-solicitar-o-recurso-HealthProfessionalChildrenGroups)
   - [Solicitar recurso Applications](#método-para-solicitar-o-recurso-Applications)
   - [Solicitar recurso Institutions](#método-para-solicitar-o-recurso-Institutions)
- [Promise Version](#promise-version)
   - [Solicitar recurso Children](#método-para-solicitar-o-recurso-Children-1)
   - [Solicitar recurso Families](#método-para-solicitar-o-recurso-Families-1)
   - [Solicitar recurso FamilyChildren](#método-para-solicitar-o-recurso-FamilyChildren-1)
   - [Solicitar recurso Educators](#método-para-solicitar-o-recurso-Educators-1)
   - [Solicitar recurso EducatorChildrenGroups](#método-para-solicitar-o-recurso-EducatorChildrenGroups-1)
   - [Solicitar recurso HealthProfessionals](#método-para-solicitar-o-recurso-HealthProfessionals-1)
   - [Solicitar recurso HealthProfessionalChildrenGroups](#método-para-solicitar-o-recurso-HealthProfessionalChildrenGroups-1)
   - [Solicitar recurso Applications](#método-para-solicitar-o-recurso-Applications-1)
   - [Solicitar recurso Institutions](#método-para-solicitar-o-recurso-Institutions-1)

#### Callback Version 
*Parâmetros:*

- `query: string` - O parâmetro query é uma string e deve seguir à nomenclatura de query strings da API REST. https://github.com/nutes-uepb/query-strings-parser/wiki/3.4-Filtering. Com isso, é possível realizar filtragens por recursos fornecidos por uma determinada função;
- `callback: (err, result) => void` - Função que será executada quando a ocorrência de um erro for registrado ou quando obtiver a resposta da requisição realizada;
    - `err: Error` - Caso ocorra algum erro, este parâmetro do callback o retornará; 
    - `result: any` - Objeto recebido como resultado da requisição realizada;
- `familyId: number` - Parâmetro utilizado ao requisitar o recurso [FamilyChildren](#método-para-solicitar-o-recurso-FamilyChildren), solicitando uma família com o respectivo id;
- `educatorId: number` - Parâmetro utilizado ao requisitar o recurso [EducatorChildrenGroups](#método-para-solicitar-o-recurso-EducatorChildrenGroups), solicitando um educador com o respectivo id;
- `healthProfessionalId: number` - Parâmetro utilizado ao requisitar o recurso [HealthProfessionalChildrenGroups](#método-para-solicitar-o-recurso-HealthProfessionalChildrenGroups), solicitando um profissional de saúde com o respectivo id;

*Retorno:*
- `void` - As funções executadas não terão retorno. Possíveis erros de conexão com o barramento serão retornados no primeiro parâmetro do callback.

##### Método para solicitar o recurso Children
```TypeScript
getChildren(query: string, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("activity.app")

function responseMessage(err, children) {
    if (err) {
        // Tratamento do erro
        console.log(err)
        return
    }
    // use o recurso weight
    console.log(children)
}

const query = "?id=5a62be07de34500146d9c544"

ocariot.getChildren(query, responseMessage)
```

Exemplo de resposta:
```TypeScript
[
  {
    "id": "5a62be07de34500146d9c544",
    "username": "BR9999",
    "gender": "male",
    "age": 11,
    "institution_id": "5a62be07de34500146d9c624",
    "last_login": "2018-11-19T14:40:00",
    "last_sync": "2018-11-19T14:40:00"
  }
]
```
---
##### Método para solicitar o recurso Families

```TypeScript
getFamilies(query: string, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("activity.app")

function responseMessage(err, families) {
    if (err) {
        // Tratamento do erro
        console.log(err)
        return
    }
    // use o recurso weight
    console.log(families)
}

const query = "?username=family01"

ocariot.getFamilies(query, responseMessage)
```
Exemplo de resposta:
```TypeScript
[
    {
        "id": "5a62be07de34500146d9c544",
        "username": "family01",
        "children": [
            {
                "id": "5a62be07de34500146d9c544",
                "username": "BR9999",
                "institution_id": "5a62be07de34500146d9c624"
            }
        ],
        "institution_id": "5a62be07de34500146d9c624",
        "last_login": "2018-11-19T14:40:00"
    }
]
```
---
##### Método para solicitar o recurso FamilyChildren

```TypeScript
getFamilyChildren(family_id: number, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("activity.app")

function responseMessage(err, children) {
    if (err) {
        // Tratamento do erro
        console.log(err)
        return
    }
    // use o recurso weight
    console.log(children)
}

ocariot.getFamilyChildren('5a62be07de34500146d9c544', responseMessage)
```
Exemplo de resposta:
```TypeScript
{
  "id": "5a62be07de34500146d9c544",
  "username": "family01",
  "children": [
    {
      "id": "5a62be07de34500146d9c544",
      "username": "BR9999",
      "institution_id": "5a62be07de34500146d9c624"
    }
  ],
  "institution_id": "5a62be07de34500146d9c624",
  "last_login": "2018-11-19T14:40:00"
}
```
---
##### Método para solicitar o recurso Educators

```TypeScript
getEducators(query: string, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("activity.app")

function responseMessage(err, educators) {
    if (err) {
        // Tratamento do erro
        console.log(err)
        return
    }
    // use o recurso weight
    console.log(educators)
}

const query = "?institution_id=5a62be07de34500146d9c624"

ocariot.getEducators(query, responseMessage)
```
Exemplo de resposta:
```TypeScript
[
    {
        "id": "5a62be07de34500146d9c544",
        "username": "educator01",
        "children_groups": [
            {
                "id": "5a62be07de34500146d9c544",
                "name": "Group One",
                "school_class": "4th Grade",
                "children": [
                    {
                        "id": "5a62be07de34500146d9c544",
                        "username": "BR9999",
                        "institution_id": "5a62be07de34500146d9c624"
                    }
                ]
            }
        ],
        "institution_id": "5a62be07de34500146d9c624",
        "last_login": "2018-11-19T14:40:00"
    }
]
```
---
##### Método para solicitar o recurso EducatorChildrenGroups

```TypeScript
getEducatorChildrenGroups(educator_id: number, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("activity.app")

function responseMessage(err, childrenGroups) {
    if (err) {
        // Tratamento do erro
        console.log(err)
        return
    }
    // use o recurso weight
    console.log(childrenGroups)
}

ocariot.getEducatorChildrenGroups('5a62be07de34500146d9c544', responseMessage)
```
Exemplo de resposta:
```TypeScript
[
    {
        "id": "5a62be07de34500146d9c544",
        "name": "Group One",
        "school_class": "4th Grade",
        "children": [
            {
                "id": "5a62be07de34500146d9c544",
                "username": "BR9999",
                "institution_id": "5a62be07de34500146d9c624"
            }
        ]
    }
]
```
---
##### Método para solicitar o recurso HealthProfessionals

```TypeScript
getHealthProfessionals(query: string, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("activity.app")

function responseMessage(err, healthProfessionals) {
    if (err) {
        // Tratamento do erro
        console.log(err)
        return
    }
    // use o recurso weight
    console.log(healthProfessionals)
}

const query = "?username=healthprofessional01"

ocariot.getHealthProfessionals(query, responseMessage)
```
Exemplo de resposta:
```TypeScript
[
  {
    "id": "5a62be07de34500146d9c544",
    "username": "healthprofessional01",
    "children_groups": [
      {
        "id": "5a62be07de34500146d9c544",
        "name": "Group One",
        "school_class": "4th Grade",
        "children": [
          {
            "id": "5a62be07de34500146d9c544",
            "username": "BR9999",
            "institution_id": "5a62be07de34500146d9c624"
          }
        ]
      }
    ],
    "institution_id": "5a62be07de34500146d9c624",
    "last_login": "2018-11-19T14:40:00"
  }
]
```
---
##### Método para solicitar o recurso HealthProfessionalChildrenGroups

```TypeScript
getHealthProfessionalChildrenGroups(healthprofessional_id: number, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("activity.app")

function responseMessage(err, childrenGroups) {
    if (err) {
        // Tratamento do erro
        console.log(err)
        return
    }
    // use o recurso weight
    console.log(childrenGroups)
}

ocariot.getHealthProfessionalChildrenGroups("5a62be07de34500146d9c624", responseMessage)
```
Exemplo de resposta:
```TypeScript
[
  {
    "id": "5a62be07de34500146d9c544",
    "name": "Group One",
    "school_class": "4th Grade",
    "children": [
      {
        "id": "5a62be07de34500146d9c544",
        "username": "BR9999",
        "institution_id": "5a62be07de34500146d9c624"
      }
    ]
  }
]
```
---
##### Método para solicitar o recurso Applications

```TypeScript
getApplications(query: string, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("activity.app")

function responseMessage(err, applications) {
    if (err) {
        // Tratamento do erro
        console.log(err)
        return
    }
    // use o recurso weight
    console.log(applications)
}

const query = "?username=APPBR01&institution_id=5a62be07de34500146d9c624"

ocariot.getApplications(query, responseMessage)
```
Exemplo de resposta:
```TypeScript
[
  {
    "id": "5a62be07de34500146d9c544",
    "username": "APPBR01",
    "application_name": "Raspberry Pi 3 Model B+",
    "institution_id": "5a62be07de34500146d9c624",
    "last_login": "2018-11-19T14:40:00"
  }
]
```
---
##### Método para solicitar o recurso Institutions

```TypeScript
getInstitutions(query: string, callback: (err, result) => void): void
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("activity.app")

function responseMessage(err, institution) {
    if (err) {
        // Tratamento do erro
        console.log(err)
        return
    }
    // use o recurso weight
    console.log(institution)
}

const query = "?id=5a62be07de34500146d9c544"

ocariot.getInstitutions(query, responseMessage)
```
Exemplo de resposta:
```TypeScript
[
  {
    "id": "5a62be07de34500146d9c624",
    "type": "Institute of Scientific Research",
    "name": "NUTES/UEPB",
    "address": "Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600",
    "latitude": -7.2100766,
    "longitude": -35.9175756
  }
]
```
---

#### Promise Version 

*Parâmetros:*

- `query: string` - O parâmetro query é uma string e deve seguir à nomenclatura de query strings da API REST. https://github.com/nutes-uepb/query-strings-parser/wiki/3.4-Filtering. Com isso, é possível realizar filtragens por recursos fornecidos por uma determinada função;
- `familyId: number` - Parâmetro utilizado ao requisitar o recurso [FamilyChildren](#método-para-solicitar-o-recurso-FamilyChildren-1), solicitando uma família com o respectivo id;
- `educatorId: number` - Parâmetro utilizado ao requisitar o recurso [EducatorChildrenGroups](#método-para-solicitar-o-recurso-EducatorChildrenGroups-1), solicitando um educador com o respectivo id;
- `healthProfessionalId: number` - Parâmetro utilizado ao requisitar o recurso [HealthProfessionalChildrenGroups](#método-para-solicitar-o-recurso-HealthProfessionalChildrenGroups), solicitando um profissional de saúde com o respectivo id;

*Retorno:*
- ` Promise<any>` - Terá como retorno do objeto referente a requisição realizada. Possíveis erros de conexão com o barramento serão emitidos através deste Promise;

##### Método para solicitar o recurso Children

```TypeScript
getChildren(query: string): Promise<any>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("activity.app")

const query = "?id=5a62be07de34500146d9c544"

ocariot.getChildren(query)
    .then(children => {
        // use o recurso weight
        console.log(children)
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
    "username": "BR9999",
    "gender": "male",
    "age": 11,
    "institution_id": "5a62be07de34500146d9c624",
    "last_login": "2018-11-19T14:40:00",
    "last_sync": "2018-11-19T14:40:00"
  }
]
```
---
##### Método para solicitar o recurso Families

```TypeScript
getFamilies(query: string): Promise<any>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("activity.app")

const query = "?username=family01"

ocariot.getFamilies(query)
    .then(families => {
        // use o recurso weight
        console.log(families)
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
        "username": "family01",
        "children": [
            {
                "id": "5a62be07de34500146d9c544",
                "username": "BR9999",
                "institution_id": "5a62be07de34500146d9c624"
            }
        ],
        "institution_id": "5a62be07de34500146d9c624",
        "last_login": "2018-11-19T14:40:00"
    }
]
```
---
##### Método para solicitar o recurso FamilyChildren

```TypeScript
getFamilyChildren(family_id: number): Promise<any>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("activity.app")

ocariot.getFamilyChildren('5a62be07de34500146d9c544')
    .then(children => {
        // use o recurso weight
        console.log(children)
    })
    .catch(err => {
        // Tratamento do erro
        console.log(err)
    })
```
Exemplo de resposta:
```TypeScript
{
  "id": "5a62be07de34500146d9c544",
  "username": "family01",
  "children": [
    {
      "id": "5a62be07de34500146d9c544",
      "username": "BR9999",
      "institution_id": "5a62be07de34500146d9c624"
    }
  ],
  "institution_id": "5a62be07de34500146d9c624",
  "last_login": "2018-11-19T14:40:00"
}
```
---
##### Método para solicitar o recurso Educators

```TypeScript
getEducators(query: string): Promise<any>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("activity.app")

const query = "?institution_id=5a62be07de34500146d9c624"

ocariot.getEducators(query)
    .then(educators => {
        // use o recurso weight
        console.log(educators)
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
        "username": "educator01",
        "children_groups": [
            {
                "id": "5a62be07de34500146d9c544",
                "name": "Group One",
                "school_class": "4th Grade",
                "children": [
                    {
                        "id": "5a62be07de34500146d9c544",
                        "username": "BR9999",
                        "institution_id": "5a62be07de34500146d9c624"
                    }
                ]
            }
        ],
        "institution_id": "5a62be07de34500146d9c624",
        "last_login": "2018-11-19T14:40:00"
    }
]
```
---
##### Método para solicitar o recurso EducatorChildrenGroups

```TypeScript
getEducatorChildrenGroups(educator_id: number): Promise<any>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("activity.app")

ocariot.getEducatorChildrenGroups("5a62be07de34500146d9c544")
    .then(childrenGroups => {
        // use o recurso weight
        console.log(childrenGroups)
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
        "name": "Group One",
        "school_class": "4th Grade",
        "children": [
            {
                "id": "5a62be07de34500146d9c544",
                "username": "BR9999",
                "institution_id": "5a62be07de34500146d9c624"
            }
        ]
    }
]
```
---
##### Método para solicitar o recurso HealthProfessionals

```TypeScript
getHealthProfessionals(query: string): Promise<any>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("activity.app")

const query = "?username=healthprofessional01"

ocariot.getHealthProfessionals(query)
    .then(healthProfessionals => {
        // use o recurso weight
        console.log(healthProfessionals)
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
    "username": "healthprofessional01",
    "children_groups": [
      {
        "id": "5a62be07de34500146d9c544",
        "name": "Group One",
        "school_class": "4th Grade",
        "children": [
          {
            "id": "5a62be07de34500146d9c544",
            "username": "BR9999",
            "institution_id": "5a62be07de34500146d9c624"
          }
        ]
      }
    ],
    "institution_id": "5a62be07de34500146d9c624",
    "last_login": "2018-11-19T14:40:00"
  }
]
```
---
##### Método para solicitar o recurso HealthProfessionalChildrenGroups

```TypeScript
getHealthProfessionalChildrenGroups(healthprofessional_id: number): Promise<any>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("activity.app")

ocariot.getHealthProfessionalChildrenGroups("5a62be07de34500146d9c624")
    .then(childrenGroups => {
        // use o recurso weight
        console.log(childrenGroups)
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
    "name": "Group One",
    "school_class": "4th Grade",
    "children": [
      {
        "id": "5a62be07de34500146d9c544",
        "username": "BR9999",
        "institution_id": "5a62be07de34500146d9c624"
      }
    ]
  }
]
```
---
##### Método para solicitar o recurso Applications

```TypeScript
getApplications(query: string): Promise<any>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("activity.app")

const query = "?username=APPBR01&institution_id=5a62be07de34500146d9c624"

ocariot.getApplications(query)
    .then(applications => {
        // use o recurso weight
        console.log(applications)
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
    "username": "APPBR01",
    "application_name": "Raspberry Pi 3 Model B+",
    "institution_id": "5a62be07de34500146d9c624",
    "last_login": "2018-11-19T14:40:00"
  }
]
```
---
##### Método para solicitar o recurso Institutions

```TypeScript
getInstitutions(query: string): Promise<any>
```
Exemplo de utilização:
```TypeScript
import { RabbitMQClient } from "ocariot-pubsubjs"

const ocariot: RabbitMQClient = new RabbitMQClient("activity.app")

const query = "?id=5a62be07de34500146d9c544"

ocariot.getInstitutions(query)
    .then(institution => {
        // use o recurso weight
        console.log(institution)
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
    "id": "5a62be07de34500146d9c624",
    "type": "Institute of Scientific Research",
    "name": "NUTES/UEPB",
    "address": "Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600",
    "latitude": -7.2100766,
    "longitude": -35.9175756
  }
]
```