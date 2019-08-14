### Table of Contents
- [Fornecimento do recurso Children](#método-para-prover-o-recurso-children)
- [Fornecimento do recurso Families](#método-para-prover-o-recurso-Families)
- [Fornecimento do recurso FamilyChildren](#método-para-prover-o-recurso-FamilyChildren)
- [Fornecimento do recurso Educators](#método-para-prover-o-recurso-Educators)
- [Fornecimento do recurso EducatorChildrenGroups](#método-para-prover-o-recurso-EducatorChildrenGroups)
- [Fornecimento do recurso HealthProfessionals](#método-para-prover-o-recurso-HealthProfessionals)
- [Fornecimento do recurso HealthProfessionalChildrenGroups](#método-para-prover-o-recurso-HealthProfessionalChildrenGroups)
- [Fornecimento do recurso Applications](#método-para-prover-o-recurso-Applications)
- [Fornecimento do recurso Institutions](#método-para-prover-o-recurso-Institutions)

*Parâmetros:*

 - `listener` - Parâmetro referente a implementação do recurso fornecido por algum dos métodos listados a seguir;
 - `query: string` - O parâmetro query é uma string e deve seguir à nomenclatura de query strings da API REST. https://github.com/nutes-uepb/query-strings-parser/wiki/3.4-Filtering. Com isso, é possível realizar filtragens por recursos fornecidos por uma determinada função;
 - `familyId: number` - Parâmetro utilizado ao prover o recurso [FamilyChildren](#método-para-prover-o-recurso-FamilyChildren), retornando para requisição realizada uma família com o respectivo id;
 - `educatorId: number` - Parâmetro utilizado ao prover o recurso [EducatorChildrenGroups](#método-para-prover-o-recurso-EducatorChildrenGroups), retornando para requisição realizada um educador com o respectivo id;
 - `healthprofessionalId: number` - Parâmetro utilizado ao prover o recurso [HealthProfessionalChildrenGroups](#método-para-prover-o-recurso-HealthProfessionalChildrenGroups), retornando para requisição realizada um profissional de saúde com o respectivo id;
 
 *Retorno:*
 - `void` - As funções executadas não terão retorno. Possíveis erros de conexão com o barramento deverão ser tratados.

##### Método para prover o recurso Children.
```TypeScript
provideChildren(listener: (query: string) => any): void
```
Exemplo de utilização:

```TypeScript
// ... outras importações
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

ocariot.provideChildren((query) => {
    return repository.find(query)
})
```
---
##### Método para prover o recurso Families.
```TypeScript
provideFamilies(listener: (query: string) => any): void
```
Exemplo de utilização:

```TypeScript
// ... outras importações
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

ocariot.provideFamilies((query) => {
    return repository.find(query)
})
```
---
##### Método para prover o recurso FamilyChildren.
```TypeScript
provideFamilyChildren(listener: (familyId: string) => any): void
```
Exemplo de utilização:

```TypeScript
// ... outras importações
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

ocariot.provideFamilyChildren((familyId) => {
    return repository.find(familyId)
})
```
---
##### Método para prover o recurso Educators.
```TypeScript
provideEducators(listener: (query: string) => any): void
```
Exemplo de utilização:

```TypeScript
// ... outras importações
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

ocariot.provideEducators((query) => {
    return repository.find(query)
})
```
---
##### Método para prover o recurso EducatorChildrenGroups.
```TypeScript
provideEducatorChildrenGroups(listener: (educatorId: string) => any): void
```
Exemplo de utilização:

```TypeScript
// ... outras importações
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

ocariot.provideEducatorChildrenGroups((educatorId) => {
    return repository.find(educatorId)
})
```
---
##### Método para prover o recurso HealthProfessionals.
```TypeScript
provideHealthProfessionals(listener: (query: string) => any): void
```
Exemplo de utilização:

```TypeScript
// ... outras importações
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

ocariot.provideHealthProfessionals((query) => {
    return repository.find(query)
})
```
---
##### Método para prover o recurso HealthProfessionalChildrenGroups.
```TypeScript
provideHealthProfessionalChildrenGroups(listener: (healthprofessionalId: string) => any): void
```
Exemplo de utilização:

```TypeScript
// ... outras importações
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

ocariot.HealthProfessionalChildrenGroups((healthProfessionalId) => {
    return repository.find(healthProfessionalId)
})
```
---
##### Método para prover o recurso Applications.
```TypeScript
provideApplications(listener: (query: string) => any): void
```
Exemplo de utilização:

```TypeScript
// ... outras importações
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

ocariot.provideApplications((query) => {
    return repository.find(query)
})
```
---
##### Método para prover o recurso Institutions.
```TypeScript
provideInstitutions(listener: (query: string) => any): void
```
Exemplo de utilização:

```TypeScript
// ... outras importações
import { RabbitMQClient } from "@ocariot/rabbitmq-client-node"

const ocariot: RabbitMQClient = new RabbitMQClient("account.app")

ocariot.provideInstitutions((query) => {
    return repository.find(query)
})
```
