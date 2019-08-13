### Table of Contents
- [Incrição no evento ChildUpdateEvent](#método-para-inscrever-se-no-evento-ChildUpdateEvent)
- [Incrição no evento FamilyUpdateEvent](#método-para-inscrever-se-no-evento-FamilyUpdateEvent)
- [Incrição no evento EducatorUpdateEvent](#método-para-inscrever-se-no-evento-EducatorUpdateEvent)
- [Incrição no evento HealthProfessionalUpdateEvent](#método-para-inscrever-se-no-evento-HealthProfessionalUpdateEvent)
- [Incrição no evento ApplicationUpdateEvent](#método-para-inscrever-se-no-evento-ApplicationUpdateEvent)
- [Incrição no evento UserDeleteEvent](#método-para-inscrever-se-no-evento-UserDeleteEvent)
- [Incrição no evento InstitutionDeleteEvent](#método-para-inscrever-se-no-evento-InstitutionDeleteEvent)

*Parâmetro:*

- *callback: (message: any) => void* - Função que será executada quando uma mensagem for direcionado pelo exchange para o atual subsribe;
- A estrutura da messagem que será retornada no callback estará no seguinte formato:
```
{
   event_name: string,
   timestamp: string,
   <resourceName>: object
}
```

*Retorno:*

- *Promise<void>* - A Promise não retornará nada, caso o subscribe no evento tenha sido realizada com sucesso. Em caso de erro, um exceção será retornada.

---
##### Método para inscrever-se no evento ChildUpdateEvent.
```TypeScript
subUpdateChild(callback: (message: any) => void): Promise<void>
```
Exemplo de utilização:

```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subUpdateChild(subCallback)
```

> Mensagem recebida
```
{
  event_name: string,
  timestamp: string,
  child: {
    "id": "5a62be07de34500146d9c544",
    "username": "BR9999",
    "gender": "male",
    "age": 11,
    "institution_id": "5a62be07de34500146d9c624"
  }
}
```
---
##### Método para inscrever-se no evento FamilyUpdateEvent.
```TypeScript
subUpdateFamily(callback: (message: any) => void): Promise<void>
```
Exemplo de utilização:

```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subUpdateFamily(subCallback)
```
---
##### Método para inscrever-se no evento EducatorUpdateEvent.
```TypeScript
subUpdateEducator(callback: (message: any) => void): Promise<void>
```
Exemplo de utilização:

```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subUpdateEducator(subCallback)
```
---
##### Método para inscrever-se no evento HealthProfessionalUpdateEvent.
```TypeScript
subUpdateHealthProfessional(callback: (message: any) => void): Promise<void>
```
Exemplo de utilização:

```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subUpdateHealthProfessional(subCallback)
```
---
##### Método para inscrever-se no evento ApplicationUpdateEvent.
```TypeScript
subUpdateApplication(callback: (message: any) => void): Promise<void>
```
Exemplo de utilização:

```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subUpdateApplication(subCallback)
```
---
##### Método para inscrever-se no evento UserDeleteEvent.
```TypeScript
subDeleteUser(callback: (message: any) => void): Promise<void>
```
Exemplo de utilização:

```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subDeleteUser(subCallback)

```
---
##### Método para inscrever-se no evento InstitutionDeleteEvent.
```TypeScript
subDeleteInstitution(callback: (message: string) => void): Promise<void>
```
Exemplo de utilização:

```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subDeleteInstitution(subCallback)
```