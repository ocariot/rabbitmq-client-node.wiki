### Connection

No construtor são passadas informações referentes a configuração da conexão com o barramento. Os parâmetro *conf: IConnectionConfigs* e *options: IOption* são opcional. Entretanto, ambas interfaces contém propriedades necessárias para o estabelecimento de conxões SSL/TLS. 

*Parâmetros:*

- *appName: string* - Nome do microserviço que irá se conectar com o barramento
- *conf?: IConnectionConfigs | string* - Parâmetro referẽnte a passagem das configuraçãoes da conexão. É possível realizar a passagem de tais informções atráves da interface IConnectionConfigs, ou atráves da passagem da URI, no seguinte formato: 
>*\<protocol>://\<user>:\<password>@\<ip>:\<port>*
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