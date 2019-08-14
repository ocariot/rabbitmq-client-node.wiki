*Parâmetros:*
 - `name: string` - Nome do recurso **não mapeado** que o microserviço deseja prover;
 - `func: (...any) => any)` - Implementação do recurso que será fornecido pelo microserviço;
 
 *Retorno:*
- `void` - As funções executadas não terão retorno. Possíveis erros de conexão com o barramento deverão ser tratados;

##### Método para prover o recurso no barramento não mapeados.

```TypeScript
    provide(name: string, func: (...any) => any): void
```
Exemplo de utilização:
```TypeScript
```