### Table of Contents

- Event subscribe

  - [SaveFoodEvent](#method-to-subscribe-in-savefoodevent) 
  - [UpdateFoodEvent](#method-to-subscribe-in-updatefoodevent) 

*Parameter:*

- *callback: (message: any) => void* - Function that will be executed when a message is directed by the exchange to the current subscribe;
- The structure of the message that will be returned in the callback is as follows:

```
{
   event_name: string,
   timestamp: string,
   <resourceName>: object
}
```

*Return:*

- *Promise<void>* -  Promise will not return anything if the subscription to the event was successful. In case of an error, an exception will be returned.

##### Method to subscribe in SaveFoodEvent.

```TypeScript
subSaveFood(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("food.app")

function subCallback(message){
    console.log(message)
}

ocariot.subSaveFood(subCallback)
```

> Message received

```
{
    event_name: 'SaveFoodEvent',
    timestamp: '2020-05-05T11:51:10.134Z',
    food: {
        id: '5a62be07de34500146d9c544',
        date: '2020-04-27T16:51:15.564Z',
        child_id: '5da66923945259b3235a8c98',
        breakfast_habit: 'string',
        fresh_fruit: 'string',
        vegetables: 'string',
        sugary_sodas: 'string',
        industrial_pastry: 'string',
        industrial_juice: 'string',
        fast_food: 'string',
        sweets: 'string',
        fried_snacks: 'string',
        caloricDessert: 'string',
        dairy_products: 'string',
        fish: 'string',
        legume: 'string',
        nuts: 'string',
        variety_fruit: 'string',
        variety_vegetables: 'string',
        number_meals: 'string',
        water_consumption: 'string',
        family_cooking: 'string',
        family_purchasing: 'string',
        meals_screentime: 'string',
        screentime_mean: 'string',
        sports_parents: 'string',
        percentage: 'string',
        state: 'string'
    }
}
```

---

##### Method to subscribe in UpdateFoodEvent.

```TypeScript
subUpdateFood(callback: (message: any) => void): Promise<void>
```

Example of use:

```TypeScript
import { IOcariotRabbitMQClient, OcariotRabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: IOcariotRabbitMQClient = new OcariotRabbitMQClient("food.app")

function subCallback(message){
    console.log(message)
}

ocariot.subUpdateFood(subCallback)
```

> Message received

```
{
    event_name: 'UpdateFoodEvent',
    timestamp: '2020-05-05T11:56:17.431Z',
    food: {
        id: '5a62be07de34500146d9c544',
        date: '2020-04-27T16:51:15.564Z',
        child_id: '5da66923945259b3235a8c98',
        breakfast_habit: 'string',
        fresh_fruit: 'string',
        vegetables: 'string',
        sugary_sodas: 'string',
        industrial_pastry: 'string',
        industrial_juice: 'string',
        fast_food: 'string',
        sweets: 'string',
        fried_snacks: 'string',
        caloricDessert: 'string',
        dairy_products: 'string',
        fish: 'string',
        legume: 'string',
        nuts: 'string',
        variety_fruit: 'string',
        variety_vegetables: 'string',
        number_meals: 'string',
        water_consumption: 'string',
        family_cooking: 'string',
        family_purchasing: 'string',
        meals_screentime: 'string',
        screentime_mean: 'string',
        sports_parents: 'string',
        percentage: 'string',
        state: 'string'
    }
}
```