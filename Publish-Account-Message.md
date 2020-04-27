### Table of Contents

- Event publication

  - [ChildUpdateEvent](#método-para-publicar-o-evento-childupdateevent-no-barramento)
  - [FamilyUpdateEvent](#método-para-publicar-o-evento-familyupdateevent-no-barramento)
  - [EducatorUpdateEvent](#método-para-publicar-o-evento-educatorupdateevent-no-barramento)
  - [HealthProfessionalUpdateEvent](#método-para-publicar-o-evento-healthprofessionalupdateevent-no-barramento)
  - [ApplicationUpdateEvent](#método-para-publicar-o-evento-applicationupdateevent-no-barramento)
  - [UserDeleteEvent](#método-para-publicar-o-evento-userdeleteevent-no-barramento)
  - [InstitutionDeleteEvent](#método-para-publicar-o-evento-institutiondeleteevent-no-barramento)

*Parameter:*

- `<resourceName>: any` - Message that will be forwarded through the bus;

*Return:*

- `Promise<void>` - Promise will not return anything if the event has been successfully published. In case of an error, an exception will be returned.

---

##### Method to publish the ChildUpdateEvent event to the bus.

```TypeScript
pubUpdateChild(child: any): Promise<void>
```

Example of use:

```TypeScript
import { RabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: RabbitMQClient = new RabbitMQClient('Account')

const message = {
    'id': '5a62be07de34500146d9c544',
    'username': 'BR9999',
    'gender': 'male',
    'age': 11,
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
import { RabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: RabbitMQClient = new RabbitMQClient('Account')

const message = {
    'id': '5a62be07de34500146d9c544',
    'username': 'family01',
    'children': [
        {
            'id': '5a62be07de34500146d9c544',
            'username': 'BR9999',
            'institution_id': '5a62be07de34500146d9c624'
        }
    ],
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
import { RabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: RabbitMQClient = new RabbitMQClient('Account')

const message = {
    'id': '5a62be07de34500146d9c544',
    'username': 'educator01',
    'children_groups': [
        {
            'id': '5a62be07de34500146d9c544',
            'name': 'Group One',
            'children': [
                {
                    'id': '5a62be07de34500146d9c544',
                    'username': 'BR9999',
                    'gender': 'male',
                    'age': 11,
                    'institution': {
                        'id': '5a62be07de34500146d9c624',
                        'type': 'Institute of Scientific Research',
                        'name': 'NUTES/UEPB',
                        'address': 'Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600',
                        'latitude': -7.2100766,
                        'longitude': -35.9175756
                    }
                }
            ],
            'school_class': '4th Grade'
        }
    ],
    'institution': {
        'id': '5a62be07de34500146d9c624',
        'type': 'Institute of Scientific Research',
        'name': 'NUTES/UEPB',
        'address': 'Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600',
        'latitude': -7.2100766,
        'longitude': -35.9175756
    }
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
import { RabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: RabbitMQClient = new RabbitMQClient('Account')

const message = {
    "id": "5a62be07de34500146d9c544",
    "username": "healthprofessional01",
    "children_groups": [
        {
            "id": "5a62be07de34500146d9c544",
            "name": "Group One",
            "children": [
                {
                    "id": "5a62be07de34500146d9c544",
                    "username": "BR9999",
                    "gender": "male",
                    "age": 11,
                    "institution": {
                        "id": "5a62be07de34500146d9c624",
                        "type": "Institute of Scientific Research",
                        "name": "NUTES/UEPB",
                        "address": "Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600",
                        "latitude": -7.2100766,
                        "longitude": -35.9175756
                    }
                }
            ],
            "school_class": "4th Grade"
        }
    ],
    "institution": {
        "id": "5a62be07de34500146d9c624",
        "type": "Institute of Scientific Research",
        "name": "NUTES/UEPB",
        "address": "Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600",
        "latitude": -7.2100766,
        "longitude": -35.9175756
    }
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
import { RabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: RabbitMQClient = new RabbitMQClient('Account')

const message = {
    'id': '5a62be07de34500146d9c544',
    'username': 'APPBR01',
    'application_name': 'Raspberry Pi 3 Model B+',
    'institution': {
        'id': '5a62be07de34500146d9c624',
        'type': 'Institute of Scientific Research',
        'name': 'NUTES/UEPB',
        'address': 'Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600',
        'latitude': -7.2100766,
        'longitude': -35.9175756
    }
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
import { RabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: RabbitMQClient = new RabbitMQClient('Account')

const message = {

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
import { RabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: RabbitMQClient = new RabbitMQClient('Account')

const message = {
    "id": "5a62be07de34500146d9c624",
    "type": "Institute of Scientific Research",
    "name": "NUTES/UEPB",
    "address": "Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600",
    "latitude": -7.2100766,
    "longitude": -35.9175756
}

ocariot.pubDeleteInstitution(message)
```