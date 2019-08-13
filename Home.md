# RabbitMQ Client Node
Library for publish and subscribe events on the OCARIoT platform message bus.

### Table of Contents
- [Message Bus Configuration](#message-bus-configuration)
- [Installation](#installation)
- [Synopsis](#synopsis)
- [Connection](#connection)
- [Close](#close)
- [Example Publish and Subscribe Message](#example-publish-and-subscribe-message)
- [Example Resource Provider and Request](#example-resource-provider-and-request)
- [Logs Emission Manager](#logs-emission-manager)
- [Events](#events)

### Message Bus Configuration

### Installation

    npm install ocariot-pubsubjs
---  
### Synopsis
Exemplo de aplicação utilizando a biblioteca:

Em geral o exemplo a seguir demonstra o estabelecimento de uma conexão, na qual deseja-se publicar e receber os próprios ventos emitidos através do barramento. Para realizar isto é necessário os seguintes passos: 

1. Realiza-se a importação da classe RabbitMQClient, necessária para instânciar o objeto que conterá todos os métodos para comunicação com o barramento;

2. Para realizar o auto-recebimento de mensagens publicas da mesma conexão que deseja-se inscrever é necessário a passagem da propriedade *receiveFromYourself* como *true*, referente a interface *IConnectionOptions*;

3. Instância-se o objeto RabbitMQClient passando o nome do microserviço, um objeto vazio (neste caso serão utilizados as configuração de conexão padrão) e as opções da conexão, respectivamente;

4. Através da instância do objeto RabbitMQClient e do chamamento do método *subSavePhysicalActivity(callback)* é realizado a inscrição no evento SavePhysicalActivity, no qual passa-se o callback que será acionado quando tal evento for publicado no barramento;

5. Por fim, é realizado a publicação do evento SavePhysicalActivity através do chamamento do método *pubSavePhysicalActivity(message)*, o qual terá como parâmetro a mesagem que será trafegada no barramento.

```TypeScript
import { RabbitMQClient, IConnectionOptions } from '../../index'

const options: IConnectionOptions = {
    receiveFromYourself: true
}

const ocariot: RabbitMQClient = new RabbitMQClient('Account', {}, options)

ocariot.subSavePhysicalActivity((message) => {
    console.log(message)
})

ocariot.pubSavePhysicalActivity({ activity: 'Saving Activity...' }).catch((err) => {
    console.log(err)
})

```
---
### Example Publish and Subscribe Message

> File pub.ts
```TypeScript
import { RabbitMQClient } from '../../index'

const ocariot: RabbitMQClient = new RabbitMQClient('Account')

ocariot.pubSavePhysicalActivity({ activity: 'Saving Activity...' }).catch((err) => {
    console.log(err)
})
```
> File sub.ts
```TypeScript
import { RabbitMQClient } from '../../index'

const ocariot: RabbitMQClient = new RabbitMQClient('Account')

ocariot.subSavePhysicalActivity((message) => {
    console.log(message)
})
```

### Example Resource Provider and Request

> File provider.ts
```TypeScript
import { IConnectionConfigs, RabbitMQClient } from '../../index'

const connParams: IConnectionConfigs = {
    host: 'localhost',
    port: 5672,
    username: 'guest',
    password: 'guest'
}

const ocariot: RabbitMQClient = new RabbitMQClient('activity.app', connParams)

ocariot.providePhysicalActivities((query: string) => {
    return query + ' PhysicalActivities Processado'
})

ocariot.provideSleep((query: string) => {
    return query + ' Sleep Processado'
})

```

> File requester.ts
```TypeScript
import { RabbitMQClient } from '../../index'

const ocariot: RabbitMQClient = new RabbitMQClient('Analytics', 'amqp://guest:guest@localhost:5672')

function receiveMessage(err, message: string): void {
    if (err) {
        console.log('Erro Callback: ', err)
        return
    }
    console.log('Resultado Callback: ', message)
}

ocariot.getPhysicalActivities('?end_at=2018-12-11&period=10d', receiveMessage)

ocariot.getSleep('?start_at=2017-12-24&period=1y', receiveMessage)

```
---

### Logs Emission

Este método é utilizado para visualizar logs emitido durante a utilização da biblioteca. Isto pode ser habilitado ou desabilitado através dos seguintes parâmetros:

*Parâmetro:*
- *level: string* - Este parâmetro deve ser defino com um dos três níveis de logs suportados pela biblioteca, os quais são:  **'warn'**, **'error'** or **'info'**.

```TypeScript
    logger(level: string): void
```