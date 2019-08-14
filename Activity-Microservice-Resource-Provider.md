### Table of Contents
- [Fornecimento do recurso PhysicalActivities](#método-para-prover-o-recurso-PhysicalActivities)
- [Fornecimento do recurso PhysicalActivitiesLogs](#método-para-prover-o-recurso-PhysicalActivitiesLogs)
- [Fornecimento do recurso Sleep](#método-para-prover-o-recurso-Sleep)
- [Fornecimento do recurso Weights](#método-para-prover-o-recurso-Weights)
- [Fornecimento do recurso BodyFats](#método-para-prover-o-recurso-BodyFats)
- [Fornecimento do recurso Enviroments](#método-para-prover-o-recurso-Enviroments)

*Parâmetros:*

 - `listener` - Parâmetro referente a implementação do recurso fornecido por algum dos métodos listados a seguir;
 - `query: string` - O parâmetro query é uma string e deve seguir à nomenclatura de query strings da API REST. https://github.com/nutes-uepb/query-strings-parser/wiki/3.4-Filtering. Com isso, é possível realizar filtragens por recursos fornecidos por uma determinada função;
 - `resource: string` - Parâmetro utilizado ao prover o recurso [PhysicalActivitiesLogs](#método-para-prover-o-recurso-PhysicalActivitiesLogs), nome do recurso que se deseja recuperar os logs emitidos;
 - `date_start: string` - Parâmetro utilizado ao prover o recurso [PhysicalActivitiesLogs](#método-para-prover-o-recurso-PhysicalActivitiesLogs), data inicial que deseja-se recuperar os logs emitidos;
 - `date_end: string` - Parâmetro utilizado ao prover o recurso [PhysicalActivitiesLogs](#método-para-prover-o-recurso-PhysicalActivitiesLogs), data final que deseja-se recuperar os logs emitidos;

 *Retorno:*
- `void` - As funções executadas não terão retorno. Possíveis erros de conexão com o barramento deverão ser tratados.

 ##### Método para prover o recurso PhysicalActivities.
```TypeScript
providePhysicalActivities(listener: (query: string) => any): void
```
Exemplo de utilização:

```TypeScript
// ... outras importações
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

ocariot.providePhysicalActivities((query) => {
    return repository.find(query)
})
```
---
##### Método para prover o recurso PhysicalActivitiesLogs.
```TypeScript
providePhysicalActivitiesLogs(listener: (resource: string, date_start: string, date_end: string) => any): void
```
Exemplo de utilização:

```TypeScript
```
---
##### Método para prover o recurso Sleep.
```TypeScript
provideSleep(listener: (query: string) => any): void
```
Exemplo de utilização:

```TypeScript
// ... outras importações
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

ocariot.provideSleep((query) => {
    return repository.find(query)
})
```
---
##### Método para prover o recurso Weight.
```TypeScript
provideWeight(listener: (query: string) => any): void
```
Exemplo de utilização:

```TypeScript
// ... outras importações
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

ocariot.provideWeight((query) => {
    return repository.find(query)
})
```
---
##### Método para prover o recurso BodyFats.
```TypeScript
provideBodyFats(listener: (query: string) => any): void
```
Exemplo de utilização:

```TypeScript
// ... outras importações
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

ocariot.provideBodyFats((query) => {
    return repository.find(query)
})
```
---
##### Método para prover o recurso Enviroments.
```TypeScript
provideEnviroments(listener: (query: string) => any): void
```
Exemplo de utilização:

```TypeScript
// ... outras importações
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

ocariot.provideEnviroments((query) => {
    return repository.find(query)
})
```
