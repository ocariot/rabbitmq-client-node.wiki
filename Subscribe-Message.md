De forma análoga a seção do Publish Message, nesta seção será demonstrado como inscrever-se nos eventos de mensagens publicados no barramento. Como visto anteriormente, para o projeto do OCARIoT foram definidos alguns métodos, desta vez, métodos para inscrição de eventos referêntes aos dois microserviços específicos. Atualmente os dois microserviços suportados pela biblioteca são o de Atividade e Conta. Além destes métodos foi criado um método geral, tornando possível a inscrição em outros eventos de mensagens que poderão ser monitorados no barramento por microserviços futuros. A seguir são demonstrados as três categorias de increver-se no barramento:

1. [Subscribe Account Message](https://github.com/ocariot/rabbitmq-client-node/wiki/Subscribe-Account-Message)

2. [Subscribe Activity Message](https://github.com/ocariot/rabbitmq-client-node/wiki/Subscribe-Activity-Message)

3. [Subscribe General Message](https://github.com/ocariot/rabbitmq-client-node/wiki/Subscribe-General-Message)