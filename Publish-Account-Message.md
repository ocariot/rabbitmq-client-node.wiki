### Table of Contents

- Event publication

  - [ChildSaveEvent](#method-to-publish-the-childsaveevent-event-to-the-bus)
  - [ChildUpdateEvent](#method-to-publish-the-childupdateevent-event-to-the-bus)
  - [FamilyUpdateEvent](#method-to-publish-the-familyupdateevent-event-to-the-bus)
  - [EducatorUpdateEvent](#method-to-publish-the-educatorupdateevent-event-to-the-bus)
  - [HealthProfessionalUpdateEvent](#method-to-publish-the-healthprofessionalupdateevent-event-to-the-bus)
  - [ApplicationUpdateEvent](#method-to-publish-the-applicationupdateevent-event-to-the-bus)
  - [UserDeleteEvent](#method-to-publish-the-userdeleteevent-event-to-the-bus)
  - [InstitutionDeleteEvent](#method-to-publish-the-institutiondeleteevent-event-to-the-bus)

*Parameter:*

- `<resourceName>: any` - Message that will be forwarded through the bus;

*Return:*

- `Promise<void>` - Promise will not return anything if the event has been successfully published. In case of an error, an exception will be returned.

---

##### Method to publish the ChildSaveEvent event to the bus.

```TypeScript
pubSaveChild(child: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('account.app')

const message = {
    'id': '5a62be07de34500146d9c544',
    'username': 'BR9999',
    'gender': 'male',
    'age': '9.586111111',
    'age_calc_date': '2020-05-10'
    'institution_id': '5a62be07de34500146d9c624'
}

ocariot.pubSaveChild(message)
```

---

##### Method to publish the ChildUpdateEvent event to the bus.

```TypeScript
pubUpdateChild(child: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('account.app')

const message = {
    'id': '5a62be07de34500146d9c544',
    'username': 'BR9999',
    'gender': 'male',
    'age': '9.586111111',
    'age_calc_date': '2020-05-10'
    'institution_id': '5a62be07de34500146d9c624'
}

ocariot.pubUpdateChild(message)
```

---

##### Method to publish the FamilyUpdateEvent event to the bus.

```TypeScript
pubUpdateFamily(family: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('account.app')

const message = {
    'id': '5a62be07de34500146d9c544',
    'username': 'family01',
    'children': ['4b71cd16cd34500146d9c635', '3ad0f7f05e9fa97f80cc2b0a'],
    'institution_id': '5a62be07de34500146d9c624'
}

ocariot.pubUpdateFamily(message)
```

---

##### Method to publish the EducatorUpdateEvent event to the bus.

```TypeScript
pubUpdateEducator(educator: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('account.app')

const message = {
    'id': '5a62be07de34500146d9c544',
    'username': 'educator01',
    'children_groups': ['3ad0f7f05e9fa97f80cc2b0a', '4b71cd16cd34500146d9c635'],
    'institution_id': '5a62be07de34500146d9c624',
    'last_login': '2018-11-19T14:40:00'
}

ocariot.pubUpdateEducator(message)
```
---

##### Method to publish the HealthProfessionalUpdateEvent event to the bus.

```TypeScript
pubUpdateHealthProfessional(healthprofessional: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('account.app')

const message = {
    'id': '5a62be07de34500146d9c544',
    'username': 'healthprofessional01',
    'children_groups': ['3ad0f7f05e9fa97f80cc2b0a', '4b71cd16cd34500146d9c635'],
    'institution_id': '5a62be07de34500146d9c624',
    'last_login': '2018-11-19T14:40:00'
}

ocariot.pubUpdateHealthProfessional(message)
```

---

##### Method to publish the ApplicationUpdateEvent event to the bus.

```TypeScript
pubUpdateApplication(application: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('account.app')

const message = {
    'id': '5a62be07de34500146d9c544',
    'username': 'APPBR01',
    'application_name': 'Raspberry Pi 3 Model B+',
    'institution_id': '5a62be07de34500146d9c624'
}

ocariot.pubUpdateApplication(message)
```
---

##### Method to publish the UserDeleteEvent event to the bus.

```TypeScript
pubDeleteUser(user: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('account.app')

const message = {
    'id': '5a62be07de34500146d9c544',
    'type': 'child',
    'username': 'BR001'
}

ocariot.pubDeleteUser(message)
```

---

##### Method to publish the InstitutionDeleteEvent event to the bus.

```TypeScript
pubDeleteInstitution(institution: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('account.app')

const message = {
    'id': '5a62be07de34500146d9c624'
}

ocariot.pubDeleteInstitution(message)
```