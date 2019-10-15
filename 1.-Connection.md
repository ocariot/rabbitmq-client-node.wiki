
### Table of Contents
- [Connection Configuration](#Connection-Configuration)
  - [IConnectionConfig](#IConnectionConfig)
  - [IConnectionOption](#IConnectionOption)
  - [ISSLOptions](#ISSLOptions)
- [Events](#Events)
- [Close](#Close)

### Connection Configuration

Todo gerenciamento de conexão com o RabbitMQ é realizado de forma automática e silenciosa. Sendo assim, você não precisa se preocupar com ela, basta fornecer apenas as cofigurações necessárias no construtor da classe `OcariotRabbitMQClient`. O seu construtor possui três parâmetros: `appName`, `connParams` e `options`.


```typescript
    constructor(
        appName: string,
        connParams?: IConnectionConfig | string,
        connOptions?: IConnectionOption
    )
```

- `appName: string` - Nome do microserviço que irá se conectar com o barramento. Esse nome é utilizado pela biblioteca na criação dos recursos no RabbitMQ, como por exemplo, a fila usada para subscribe. Sendo assim, um nome sugestivo é extremamente recomendado, por exemplo, para o serviço de Account um bom nome seria `account.app`.
- `connParams?: IConnectionConfigs | string` - Parâmetro referente a passagem das configurações da conexão. É possível realizar a passagem de tais informações através da interface `IConnectionConfig`, ou através da string URI _(Recomendado, pois facilita a integração com o Docker)_. A string URI deve seguir o seguinte formato: 
  > `<protocol>://<user>:<password>@<ip>:<port>`. 
  
  Por exemplo: `"amqp://app.account:pass_account@localhost:5672"`
  Default value: `"amqp://guest:guest@127.0.0.1:5672"`

- `options?: IConnectionOption` - Opções associadas ao estabelecimento da conexão e opções gerais.


#### IConnectionConfig
Interface usada para definir as configurações de conexão. Ela substitui a string URI.

```typescript
interface IConnectionConfig {
    protocol?: string,
    hostname?: string,
    port?: number,
    username?: string,
    password?: string,
}
```
Os parâmetros opcionais não informadas assumem os valores padrões.

| Attribute| Description | Default 
| -------- | -------- | -------- |
| `protocol` | Utilizado para estabelecer o tipo de comunicação, podendo ser `amqp` ou `amqps`. Ao usar conexão SSL/TLS assegure-se que o protocolo seja `amqps`. | `amqp` |
| `hostname` | O host para o qual a conexão TCP subjacente é estabelecida, podendo ser endereço IP ou nome do host. No caso conexão SS/TLS, assegure-se de está usando o DNS registrado no certificado, gerado a partir de uma autoridade de certificação. | `127.0.0.1` |
| `port` | O número da porta na qual a conexão TCP subjacente é estabelecida. | `5672`
| `username` | Nome do usuário (App) para autenticação no RabbitMQ. Antes de usar a biblioteca assegure-se de que o usuário esteja criado. | `guest` |
| `password` | Senha do usuário (App) para autenticação no RabbitMQ. | `guest` |


#### IConnectionOption

Inteface usada para definir opções úteis para a conexão, como a quantidade máxima de tentativas que serão realizadas para estabelecer a conexão com o barramento, bem como o intervalo entre cada uma das tentativas. Além disso, é possível definir opções capazes de habilitar/desabilitar conexões SSL/TLS. E ainda, definir a configuração capaz de receber as próprias mensagens publicadas no barramento, isso útil para ambientes de testes. 

```typescript
interface IConnectionOption {
    retries?: number
    interval?: number
    rpcTimeout?: number
    receiveFromYourself?: boolean
    sslOptions?: ISSLOptions
}
```

| Attribute| Description | Default |
| -------- | -------- | -------- |
| `retries` | Defini quantas vezes a biblioteca irá tentar conectar/reconectar quando uma conexão não existir ou for perdida. Se o valor for `0`, o total de tentativas será infinito. | `0`  |
| `interval` | Defini o intervalo entre as tentativas de conexão/reconexão em milisegundos. | `1000` |
| `rcpTimeout` | Defini o tempo máximo que uma requisição por um recurso aguardará por uma resposta. | `5000` |
| `receiveFromYourself` | Utilizada para habilitar ou desabilitar o recebimento de eventos que você mesmo publica através de uma mesma conexão com o barramento. | `false` |
| `sslOptions` | Interface responsável por definir as configurações para o establecimento de conexões SSL/TLS. | `{}` |


#### ISSLOptions
Interface responsável por definir as configurações para o establecimento de conexão SSL/TLS.

```typescript
interface ISSLOptions {
    cert?: Buffer
    key?: Buffer
    passphrase?: string
    ca?: Buffer[]
}

```

| Attribute| Description | Default |
| -------- | -------- | -------- |
| `cert` | Referente ao certificado cliente. | `undefined` | 
| `key` | Referente a chave secreta do cliente. | `undefined` | 
| `passphrase` | Frase secreta de proteção a chave secreta do cliente. | `undefined` | 
| `ca` |Array contendo todas os certificados gerados de entidades de cerficicações reconhecidas. | `[]` | 

<br/>

**NOTE:**  Para uma melhor performace cada instância da biblioteca poderá ter de 1 a 4 conexões. Por isso, a importância de que você garanta que a instância seja única em todo ciclo de vida da sua aplicação. As conexões são dividades em:
- Uma conexão para publicação
- Uma conexão para inscrição em eventos
- Uma conexão para fornecimentos de recursos (RPC Server)
- Uma conexão para consulta por recursos (RPC Client)

O número de conexões ativas está relacionado ao uso, pois uma conexão será aberta apenas quando for necessário. Por exemplo, se você realizar várias publicações e inscrição em diversos eventos, duas conexões serão abertas, uma para as operações de publish e outra para as operações de subscribe. Sendo assim, o total de conexões estão relacionados ao uso e não a quantidade de operações realizadas.

----

###  Events
Se você deseja monitorar o status da conexão de cada operação *(publish, subscribe, resource provide and resource query)*, você pode se inscrever nos eventos disponíveis da seguinte maneira:

```typescript
ocariotRabbitMQ.on('sub_trying_connection', () => {
    console.log('sub_trying_connection')
})
```
Segue abaixo todos os eventos emitidos em cada situação.

- Eventos emitidos quando uma conexão é fechada/perdida:
  ```typescript
    #on('pub_disconnected', () => {...})

    #on('sub_disconnected', () => {...})

    #on('rpc_server_disconnected', () => {...})
    
    #on('rpc_client_disconnected', () => {...})
  ```
  
- Eventos emitidos quando uma conexão que foi anteriormente estabelecida, entretanto por algum motivo perdeu a conexão e conseguiu restabelecer a conexão.

  ```typescript
    #on('pub_reconnected', function() {...})

    #on('sub_reconnected', function() {...})

    #on('rpc_client_reconnected', function() {...})

    #on('rpc_server_reconnected', function() {...})
  ```
  
- Eventos emitidos durante as tentativas de se reconectar com uma conexão que foi perdida, ou durante o estabelecimento da conexão pela primeira vez.
  ```typescript
    #on('pub_trying_connection', () => {...})
   
    #on('sub_trying_connection', () => {...})
   
    #on('rpc_client_trying_connection', () => {...})
   
    #on('rpc_server_trying_connection', () => {...})
  ```
  **NOTA:** Só será disparado enquanto estiver dentro do total de tentativas de conexão/reconexão.

- Eventos emitidos quando um erro for registrado durante a conexão. O callback destes eventos são acompanhados com o objeto do tipo `Error`.

```typescript
    #on('pub_connection_error', (err: Error) => {...})

    #on('sub_connection_error', (err: Error) => {...})

    #on('rpc_client_connection_error', (err: Error) => {...})

    #on('rpc_server_connection_error', (err: Error) => {...})
```

---- 


### Close

Utilizado para fechar todas as conexões abertadas de uma única vez.

```typescript
    close(): Promise<void>
```

- Ao realizar a operação com sucesso, a Promise será resolvida sinalizando que a operação `close` foi realizada com sucesso. Em caso de erro, a promisse será rejeitada retornado os detalhes do erro.

