Para realizar a troca de mensagens, a biblioteca utiliza exchange de tipo direct, que por sua vez utiliza chaves de roteamento,
onde a mensagem é roteada para as filas cuja chave de ligação corresponde exatamente à chave de roteamento da mensagem. Para mais detalhes desses conceitos consulte [aqui >>](https://www.cloudamqp.com/blog/2015-09-03-part4-rabbitmq-for-beginners-exchanges-routing-keys-bindings.html#direct-exchange). Mas você não precisa se preocupar em enteder todos os conceitos, pois para publicação no barramento de mensagens vocẽ não precisa se preocupar com criação/gerenciamento de conexão, canal ou exchange, a biblioteca irá fazer toda a parte pesada para você. Além do mais, existem funções específicas que definem cada evento suportado pela plataforma OCARIoT. Atualmente estão definidos eventos dos microserviçoes **Account**, **IoT Tracking** e do **Data Sync Agent**. Além das funções específicas, existe a função genérica chamada de `pub()` que possibilita a publicação de eventos genéricos, isso é útil para publicação de eventos que não foram registrados ainda na biblioteca, entretanto, no cenário ideal o seu uso deve ser evitado, pois possibilita publicação de eventos que não estão seguindo o padrão pré-definido. 

Todo evento publicado através das funções registradas possuem a mensagem no seguinte padrão:
```js
{
   "event_name": string,
   "timestamp": string,
   "{RESOURCE}": object
}
```
- **event_name**: Nome do evento em camel case no formato `{RESOURCE}{ACTION}Event`. 
    - **{RESOURCE}** - Nome do recurso. Por exemplo, `User`
    - **{ACTION}** - Ação que o evento representa. Por exemplo, `Delete`
    **Exemplo:** `UserDeleteEvent`
    
- **timestamp**: Data e hora do momento em que o evento foi publicado no formato UTC de acordo com a ISO 8601. Por exemplo, `2019-07-16T11:42:09.424Z`
- **{RESOURCE}**: Nome do recurso em caixa baixa que representa o evento. Por exemplo, `user`. O seu valor deverá ser o objeto com os dados do recurso.

Sendo assim, quando o microserviço **Account** publicar o evento `UserDeleteEvent`, a mensagem publicada terá o seguinte formato:
```js
{
  "event_name": "UserDeleteEvent",
  "timestamp": "2019-07-16T11:42:09.424Z",
  "user": {
    "id": "5da66923945259b3235a8c98",
    "type": "child",
    "username": "BR0001"
  }
}
```

A própria biblioteca se encarrega de montar a mensagem no formato estabelecido, bastando você passar como parâmetro o recurso que representa o evento. Para os casos em que é utilizado a função genérica, você deve montar a mensagem no formato ilustrado acima para que seja mantido o padrão nas trocas de mensagens. 


### Lista de eventos resgistrados por microserviço
Cada microserviço da plataforma OCARIoT, é responsável por publicar os eventos pertinentes aos recursos do seu próprio domínio.

- [Account](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-Account)
    1. `pubSaveChild(child: any): Promise<void>`
    2. `pubUpdateChild(child: any): Promise<void>`
    3. `pubUpdateFamily(family: any): Promise<void>`
    4. `pubUpdateEducator(educator: any): Promise<void>`
    5. `pubUpdateHealthProfessional(healthprofessional: any): Promise<void>`
    6. `pubUpdateApplication(application: any): Promise<void>`
    7. `pubDeleteInstitution(institution: any): Promise<void>` 
    8. `pubDeleteUser(user: any): Promise<void>`

- [IoT Tracking](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-IoT-Tracking)
    1. `pubSavePhysicalActivity(activity: any): Promise<void>`
    2. `pubUpdatePhysicalActivity(activity: any): Promise<void>`
    3. `pubDeletePhysicalActivity(activity: any): Promise<void>`
    4. `pubSaveSleep(sleep: any): Promise<void>`
    5. `pubUpdateSleep(sleep: any): Promise<void>`
    6. `pubDeleteSleep(sleep: any): Promise<void>`
    7. `pubSaveWeight(weight: any): Promise<void>`
    8. `pubDeleteWeight(weight: any): Promise<void>`
    9. `pubSaveEnvironment(environment: any): Promise<void>`
    10. `pubDeleteEnvironment(environment: any): Promise<void>`
    11. `pubSaveLog(log: any): Promise<void>`
- [Data Sync Agent](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-DS-Agent)
    1. `pubSyncPhysicalActivity(activity: any): Promise<void>`
    2. `pubSyncSleep(sleep: any): Promise<void>`
    3. `pubSyncWeight(weight: any): Promise<void>`
    4. `pubSyncLog(log: any): Promise<void>`
    5. `pubFitbitLastSync(fitbit: any): Promise<void>`
    6. `pubFitbitAuthError(fitbit: any): Promise<void>`
    
- [General Event](https://github.com/ocariot/rabbitmq-client-node/wiki/Publish-General-Event)
    1. `pub(routingKey: string, message: any): Promise<void>`