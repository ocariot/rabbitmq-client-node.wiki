### Table of Contents

- Event publication

  - [SaveFoodEvent](#method-to-publish-the-savefoodevent-event-to-the-bus)
  - [UpdateFoodEvent](#method-to-publish-the-updatefoodevent-event-to-the-bus)

*Parameter:*

- `<resourceName>: any` - Message that will be forwarded through the bus;

*Return:*

- `Promise<void>` - Promise will not return anything if the event has been successfully published. In case of an error, an exception will be returned.

---

##### Method to publish the SaveFoodEvent event to the bus

```TypeScript
pubSaveFood(food: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('food.app')

const message = {
  'id': '5a62be07de34500146d9c544',
  'date': '2020-04-27T16:51:15.564Z',
  'child_id': '5da66923945259b3235a8c98',
  'breakfast_habit': 'string',
  'fresh_fruit': 'string',
  'vegetables': 'string',
  'sugary_sodas': 'string',
  'industrial_pastry': 'string',
  'industrial_juice': 'string',
  'fast_food': 'string',
  'sweets': 'string',
  'fried_snacks': 'string',
  'caloricDessert': 'string',
  'dairy_products': 'string',
  'fish': 'string',
  'legume': 'string',
  'nuts': 'string',
  'variety_fruit': 'string',
  'variety_vegetables': 'string',
  'number_meals': 'string',
  'water_consumption': 'string',
  'family_cooking': 'string',
  'family_purchasing': 'string',
  'meals_screentime': 'string',
  'screentime_mean': 'string',
  'sports_parents': 'string',
  'percentage': 'string',
  'state': 'string'
}

ocariot.pubSaveFood(message)
```

---

##### Method to publish the UpdateFoodEvent event to the bus

```TypeScript
pubUpdateFood(food: any): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from '@ocariot/rabbitmq-client-node'

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient('food.app')

const message = {
  'id': '5a62be07de34500146d9c544',
  'date': '2020-04-27T16:51:15.564Z',
  'child_id': '5da66923945259b3235a8c98',
  'breakfast_habit': 'string',
  'fresh_fruit': 'string',
  'vegetables': 'string',
  'sugary_sodas': 'string',
  'industrial_pastry': 'string',
  'industrial_juice': 'string',
  'fast_food': 'string',
  'sweets': 'string',
  'fried_snacks': 'string',
  'caloricDessert': 'string',
  'dairy_products': 'string',
  'fish': 'string',
  'legume': 'string',
  'nuts': 'string',
  'variety_fruit': 'string',
  'variety_vegetables': 'string',
  'number_meals': 'string',
  'water_consumption': 'string',
  'family_cooking': 'string',
  'family_purchasing': 'string',
  'meals_screentime': 'string',
  'screentime_mean': 'string',
  'sports_parents': 'string',
  'percentage': 'string',
  'state': 'string'
}

ocariot.pubUpdateFood(message)
```