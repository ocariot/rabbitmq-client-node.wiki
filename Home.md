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
### Connection

No construtor são passadas informações referentes a configuração da conexão com o barramento. Os parâmetro *conf: IConnectionConfigs* e *options: IOption* são opcional. Entretanto, ambas interfaces contém propriedades necessárias para o estabelecimento de conxões SSL/TLS. 

*Parâmetros:*

- *appName: string* - Nome do microserviço que irá se conectar com o barramento
- *conf?: IConnectionConfigs | string* - Parâmetro referẽnte a passagem das configuraçãoes da conexão. É possível realizar a passagem de tais informções atráves da interface IConnectionConfigs, ou atráves da passagem da URI, no seguinte formato: 
>*<protocol>://<user>:<password>@<ip>:<port>*
>
>Por exemplo:
>
>amqp://guest:guest@localhost:5672
- *options?: IConnectionOptions* - Opções associadas ao estabelecimento da conexão. As propriedades não informadas da interface assumiram os valores padrões;


```TypeScript
    OcariotPubSub (appName: string, conf?: IConnectionConfigs,
                   options?: IConnectionOptions)
```
#### IConnectionConfigs
Configuração para o estabelecimento da conexão com o barramento. As propriedades não informadas da interface assumiram os valores padrões.


*Propriedades:*

- *hostname: string* - IP do servidor, o qual será realizada a conexão TCP com o barramento. No caso conexão SS/TLS, assegure-se de está usando o DNS registrado no certificado, gerado a partir de uma autoridade de certificação; 
- *port: number* - Número da porta, a qual será realizada a conexão TCP com o barramento. As configurações padrões do protocolo utiliza a porta 2340 para conexões sem SSL/TLS e a porta 5671 para conexões com SSL/TLS;
- *username: string* - Nome do usuário já resgistrado no barramento; 
- *password: string* - Senha do respectivo usuário informado na propriedade anterior;

```TypeScript
    IConnectionConfigs {
        host?: string,
        port?: number,
        username?: string,
        password?: string,
    }
```

*Valores Padões:*

```TypeScript
    IConnectionParams = {
        protocol: 'amqp',
        hostname: '127.0.0.1',
        port: 5672,
        username: 'guest',
        password: 'guest',
    }
```
#### IConnectionOptions

Atráves desta interface são definidos configurações capazes de habilitar ou desabilitar conexões SSL/TLS. Além disto, é possível estabelecer a quantidade máxima de tentativas que serão realizadas para estabelecer a conexão com o barramento, bem como o intervalo entre cada uma das tentativas. Por fim, poderão ser definidas configurações referêntes ao tempo máximo que uma requisição aguardará a resposta do proverdor de algum recurso. E ainda, poderá ser habilitado ou desabilitado a configuração capaz de possibilitar o monitoramento das próprias publicações no barramento. 

*Parâmetro:*

- *retries: number* - Defini quantas vezses a biblioteca irá tentar conectar ou reconectar quando uma conexão ainda não estabelecida ou é perdida, respectivamente. Se 0, a tentativas de reconexão será infinita;
- *interval: number* - Defini o intervalo entre as tentativas de conexão em milisegundo;
- *sslOptions: ISSLOptions* - Interface responsável por definir as configurações para o establecimento de conexões SSL/TLS;
- *rcpTimeout: number* - Defini o tempo máximo que uma requisição aguardará por uma resposta;
- *receiveFromYourself: boolean* - Esta proriedade é utilizada para habilitar ou desabilitar o monitaramento de eventos publicados e inscritos através de uma mesma conexão no barramento. Quanto true, é possível receber mensagens, desde que se tenha realizado a inscrição no mesmo evento de publicação;

```TypeScript
    IConnectionOptions {
        retries?: number 
        interval?: number 
        sslOptions?: ISSLOptions
        rpcTimeout?: number
        receiveFromYourself?: boolean
    }
```
*Valores das Padrões das Propriedades:*

```TypeScript
    IConnectionOptions = {
        retries: 0,
        interval: 1000,
        sslOptions: undefined,
        rcpTimeout: 5000,
        receiveFromYourself: false
    }
```

#### ISSLOptions
>Comentar brevemente a interface e propriedades

*Propriedades:*

- *cert: Buffer* - Referente ao certificado cliente;
- *key: Buffer* - Referente a chave secreta do cliente;
- *passphrase: string* - Frase secreta de proteção a chave secreta do cliente;
- *ca: Buffer[ ]* - Array contendo todas os certificados gerados de entidades de cerficicações reconhecidas;

```TypeScript
    ISSLOptions {
        cert?: Buffer,
        key?: Buffer,
        passphrase?: string
        ca?: Buffer[]
    }
```

---

### Close

Este método é utilizado para fechar todas as conexões abertadas de uma única vez.

*Retorno:*
- *Promise\<void>* - A Promise não retornará nada, caso o subscribe no evento tenha sido realizada com sucesso. Em caso de erro, um exceção será retornada.


```TypeScript
    close(): Promise<void>
```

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