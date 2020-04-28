### Table of Contents

- Event subscribe

  - [ChildSaveEvent](#method-to-subscribe-in-childsaveevent)
  - [ChildUpdateEvent](#method-to-subscribe-in-childupdateevent)
  - [FamilyUpdateEvent](#method-to-subscribe-in-familyupdateevent)
  - [EducatorUpdateEvent](#method-to-subscribe-in-educatorupdateevent)
  - [HealthProfessionalUpdateEvent](#method-to-subscribe-in-healthprofessionalupdateevent)
  - [ApplicationUpdateEvent](#method-to-subscribe-in-applicationupdateevent)
  - [UserDeleteEvent](#method-to-subscribe-in-userdeleteevent)
  - [InstitutionDeleteEvent](#method-to-subscribe-in-institutiondeleteevent)

*Parameter:*

- `callback: (message: any) => void` - Function that will be executed when a message is directed by the exchange to the current subscribe;
- The structure of the message that will be returned in the callback is as follows:

```
{
   event_name: string,
   timestamp: string,
   <resourceName>: object
}
```

*Return:*

- `Promise<void>` - Promise will not return anything if the subscription to the event was successful. In case of an error, an exception will be returned.

---

##### Method to subscribe in ChildSaveEvent.

```TypeScript
subSaveChild(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('account.app')

function subCallback(message){
    console.log(message)
}

ocariot.subSaveChild(subCallback)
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

##### Method to subscribe in ChildUpdateEvent.

```TypeScript
subUpdateChild(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('account.app')

function subCallback(message){
    console.log(message)
}

ocariot.subUpdateChild(subCallback)
```

> Message received

```
{
    event_name: 'ChildUpdateEvent',
    timestamp: '2020-04-28T10:56:50.736Z',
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

##### Method to subscribe in FamilyUpdateEvent

```TypeScript
subUpdateFamily(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('Account')

function subCallback(message){
    console.log(message)
}

ocariot.subUpdateFamily(subCallback)
```

> Message received

```
{
    event_name: 'FamilyUpdateEvent',
    timestamp: '2020-04-28T11:10:27.637Z',
    family: {
        id: '5ea80ee44f38b74a188289b3',
        username: 'FAMBR0001',
        institution_id: '5e99d29708cd525fb46d1ed7',
        children: [
            {
                id: '5e98658864ec4852bb25c0f6',
                username: 'BR0001',
                institution_id: '5e99d29708cd525fb46d1ed7',
                last_login: '2020-04-16T14:03:01.710Z',
                gender: 'male',
                age: '9.586111111',
                age_calc_date: '2019-12-10',
                fitbit_status: 'none'
            }
        ]
    }
}
```

---

##### Method to subscribe in EducatorUpdateEvent

```TypeScript
subUpdateEducator(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('account.app')

function subCallback(message){
    console.log(message)
}

ocariot.subUpdateEducator(subCallback)
```

> Message received

```
{
    event_name: 'EducatorUpdateEvent',
    timestamp: '2020-04-28T11:15:53.818Z',
    educator: {
        id: '5ea81030c565764d0a4861fb',
        username: 'EDUBR0001',
        institution_id: '5e99d29708cd525fb46d1ed7',
        children_groups: [
            {
                id: '5ea81050c565764d0a4861fc',
                name: 'Group One',
                children: [
                    {
                        id: '5e98658864ec4852bb25c0f6',
                        username: 'BR0001',
                        institution_id: '5e99d29708cd525fb46d1ed7',
                        last_login: '2020-04-16T14:03:01.710Z',
                        gender: 'male',
                        age: '9.586111111',
                        age_calc_date: '2019-12-10',
                        fitbit_status: 'none'
                    }
                ],
                school_class: '4th Grade'
            }
        ]
    }
}
```

---

##### Method to subscribe in HealthProfessionalUpdateEvent

```TypeScript
subUpdateHealthProfessional(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('account.app')

function subCallback(message){
    console.log(message)
}

ocariot.subUpdateHealthProfessional(subCallback)
```

> Message received

```
{
    event_name: 'HealthProfessionalUpdateEvent',
    timestamp: '2020-04-28T11:22:21.923Z',
    healthprofessional:: {
        id: '5ea81218c565764d0a4861fd',
        username: 'HPROFBR0001',
        institution_id: '5e99d29708cd525fb46d1ed7',
        children_groups: [
            {
                id: '5ea81050c565764d0a4861fc',
                name: 'Group One',
                children: [
                    {
                        id: '5e98658864ec4852bb25c0f6',
                        username: 'BR0001',
                        institution_id: '5e99d29708cd525fb46d1ed7',
                        last_login: '2020-04-16T14:03:01.710Z',
                        gender: 'male',
                        age: '9.586111111',
                        age_calc_date: '2019-12-10',
                        fitbit_status: 'none'
                    }
                ],
                school_class: '4th Grade'
            }
        ]
  }
}
```

---

##### Method to subscribe in ApplicationUpdateEvent

```TypeScript
subUpdateApplication(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('account.app')

function subCallback(message){
    console.log(message)
}

ocariot.subUpdateApplication(subCallback)
```

> Message received

```
{
    event_name: 'ApplicationUpdateEvent',
    timestamp: '2020-04-28T11:28:10.891Z',
    application: {
        id: '5ea8132fc565764d0a4861ff',
        username: 'APPBR0001',
        institution_id: '5e99d29708cd525fb46d1ed7',
        application_name: 'Raspberry Pi 3 Model B+'
    }
}
```

---

##### Method to subscribe in UserDeleteEvent

```TypeScript
subDeleteUser(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('account.app')

function subCallback(message){
    console.log(message)
}

ocariot.subDeleteUser(subCallback)
```

> Message received

```
{
    event_name: 'UserDeleteEvent',
    timestamp: '2020-04-28T11:32:20.418Z',
    user: {
        id: '5ea8078be629f33fb7a5e6f6',
        type: 'child',
        username: 'BR0001'
    }
}
```

---

##### Method to subscribe in InstitutionDeleteEvent

```TypeScript
subDeleteInstitution(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('account.app')

function subCallback(message){
    console.log(message)
}

ocariot.subDeleteInstitution(subCallback)
```

> Message received

```
{
    event_name: 'InstitutionDeleteEvent',
    timestamp: '2020-04-28T11:34:14.079Z',
    institution: {
        id: '5ea814a2c565764d0a486200'
    }
}
```