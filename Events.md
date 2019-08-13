###  Events
```TypeScript
    #on('pub_connected', function() {...})
   
    #on('sub_connected', function() {...})
   
    #on('rpc_client_connected', function() {...})
   
    #on('rpc_server_connected', function() {...})
```
Estes eventos são emitidos quando ocorre o estabelecimento de uma conexão, tornando possível a utilização dos métodos referente ao publish/subscribe e provider/get no barramento do RabbitMQ. 
```TypeScript
    #on('pub_disconnected', function() {...})

    #on('sub_disconnected', function() {...})

    #on('rpc_client_disconnected', function() {...})

    #on('rpc_server_disconnected', function() {...})
```
Estes eventos são emitidos quando uma conexão é fechada corretamente, isto é, após o chamamento dos métodos dispose ou close.
```TypeScript
    #on('pub_lost_connection', function() {...})

    #on('sub_lost_connection', function() {...})

    #on('rpc_client_lost_connection', function() {...})

    #on('rpc_server_lost_connection', function() {...})
```
Este eventos são emitidos quando uma conexão é perdida, uma vez que a mesma tinha já estabelecido uma conexão anteriormente.

```TypeScript  
    #on('pub_trying_connection', function() {...})
   
    #on('sub_trying_connection', function() {...})
   
    #on('rpc_client_trying_connection', function() {...})
   
    #on('rpc_server_trying_connection', function() {...})
```
Estes eventos são emitidos durante as tentativas de se reconectar com uma conexão que foi perdida, ou durante o estabelecimento da conexão, a qual por exemplo, contém credenciais inválidas.

```TypeScript
    #on('pub_reconnected', function() {...})

    #on('sub_reconnected', function() {...})

    #on('rpc_client_reconnected', function() {...})

    #on('rpc_server_reconnected', function() {...})
```
Estes eventos serão emitidos quando uma conexão que foi anteriormente estabelecida, entretanto por algum motivo perdeu a conexão, conseguiu restabelecer a conexão.

```TypeScript
    #on('pub_connection_error', function(err) {...})

    #on('sub_connection_error', function(err) {...})

    #on('rpc_client_connection_error', function(err) {...})

    #on('rpc_server_connection_error', function(err) {...})
```
Estes eventos serão emitidos quando um erro for registrado durante a conexão. O callback destes eventos são acompanhados com o erro ocorrido em seu primeiro parâmetro.