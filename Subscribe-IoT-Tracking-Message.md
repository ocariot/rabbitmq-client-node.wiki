### Table of Contents
- [Inscrição no evento PhysicalActivitySaveEvent](#método-para-inscrever-se-no-evento-physicalactivitysaveevent) 
- [Inscrição no evento PhysicalActivityUpdateEvent](#método-para-inscrever-se-no-evento-PhysicalActivityUpdateEvent) 
- [Inscrição no evento PhysicalActivityDeleteEvent](#método-para-inscrever-se-no-evento-PhysicalActivityDeleteEvent) 
- [Inscrição no evento SleepSaveEvent](#método-para-inscrever-se-no-evento-SleepSaveEvent) 
- [Inscrição no evento SleepUpdateEvent](#método-para-inscrever-se-no-evento-SleepUpdateEvent) 
- [Inscrição no evento SleepDeleteEvent](#método-para-inscrever-se-no-evento-SleepDeleteEvent) 
- [Inscrição no evento WeightSaveEvent](#método-para-inscrever-se-no-evento-WeightSaveEvent) 
- [Inscrição no evento WeightDeleteEvent](#método-para-inscrever-se-no-evento-WeightDeleteEvent) 
- [Inscrição no evento BodyFatSaveEvent](#método-para-inscrever-se-no-evento-BodyFatSaveEvent) 
- [Inscrição no evento BodyFatDeleteEvent](#método-para-inscrever-se-no-evento-BodyFatDeleteEvent)
- [Inscrição no evento EnvironmentSaveEvent](#método-para-inscrever-se-no-evento-EnvironmentSaveEvent) 
- [Inscrição no evento EnvironmentDeleteEvent](#método-para-inscrever-se-no-evento-EnvironmentDeleteEvent)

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

- *Promise<void>* -  A Promise não retornará nada, caso o subscribe no evento tenha sido realizada com sucesso. Em caso de erro, um exceção será retornada.

##### Método para inscrever-se no evento PhysicalActivitySaveEvent.
```TypeScript
subSavePhysicalActivity(callback: (message: any) => void): Promise<void>
```
Exemplo de utilização:

```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subSavePhysicalActivity(subCallback)

```
---
##### Método para inscrever-se no evento PhysicalActivityUpdateEvent.
```TypeScript
subUpdatePhysicalActivity(callback: (message: any) => void): Promise<void>
```
Exemplo de utilização:

```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subUpdatePhysicalActivity(subCallback)
```
---
##### Método para inscrever-se no evento PhysicalActivityDeleteEvent.
```TypeScript
subDeletePhysicalActivity(callback: (message: any) => void): Promise<void>
```
Exemplo de utilização:

```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subDeletePhysicalActivity(subCallback)
```
---
##### Método para inscrever-se no evento SleepSaveEvent.
```TypeScript
subSaveSleep(callback: (message: any) => void): Promise<void>
```
Exemplo de utilização:

```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subSaveSleep(subCallback)
```
---
##### Método para inscrever-se no evento SleepUpdateEvent.
```TypeScript
subUpdateSleep(callback: (message: any) => void): Promise<void>
```
Exemplo de utilização:

```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subUpdateSleep(subCallback)
```
---
##### Método para inscrever-se no evento SleepDeleteEvent.
```TypeScript
subDeleteSleep(callback: (message: any) => void): Promise<void>
```
Exemplo de utilização:

```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subDeleteSleep(subCallback)
```
---  
##### Método para inscrever-se no evento WeightSaveEvent.
```TypeScript
subSaveWeight(callback: (message: any) => void): Promise<void>
```
Exemplo de utilização:

```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subSaveWeight(subCallback)
```
---
##### Método para inscrever-se no evento WeightDeleteEvent.
```TypeScript
subDeleteWeight(callback: (message: any) => void): Promise<void>
```
Exemplo de utilização:

```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subDeleteWeight(subCallback)
```
---
##### Método para inscrever-se no evento BodyFatSaveEvent.
```TypeScript
subSaveBodyFat(callback: (message: any) => void): Promise<void>
```
Exemplo de utilização:

```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subSaveBodyFat(subCallback)
```
---
##### Método para inscrever-se no evento BodyFatDeleteEvent.
```TypeScript
subDeleteBodyFat(callback: (message: any) => void): Promise<void>
```
Exemplo de utilização:

```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subDeleteBodyFat(subCallback)
```
---
##### Método para inscrever-se no evento EnvironmentSaveEvent.
```TypeScript
subSaveEnvironment(callback: (message: any) => void): Promise<void>
```
Exemplo de utilização:

```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subSaveEnvironment(subCallback)
```
---
##### Método para inscrever-se no evento EnvironmentDeleteEvent.
```TypeScript
subDeleteEnvironment(callback: (message: any) => void): Promise<void>
```
Exemplo de utilização:

```TypeScript
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("Account")

function subCallback(message){
    console.log(message)
}

ocariot.subDeleteEnvironment(subCallback)
```

