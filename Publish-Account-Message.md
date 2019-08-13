*Parâmetro:*

- *\<resourceName>: any* - Messagem que será encaminhada atráves do barramento;

*Retorno:*

- *Promise<void>* - A Promise não retornará nada, caso o subscribe no evento tenha sido realizada com sucesso. Em caso de erro, um exceção será retornada.

```TypeScript
    pubUpdateChild(child: any): Promise<void>
```
##### Exemplo de utilização

```TypeScript
    pubUpdateFamily(family: any): Promise<void>
```
##### Exemplo de utilização

```TypeScript
    pubUpdateEducator(educator: any): Promise<void>
```
##### Exemplo de utilização

```TypeScript
    pubUpdateHealthProfessional(healthprofessional: any): Promise<void>
```
##### Exemplo de utilização
```TypeScript
    pubUpdateApplication(application: any): Promise<void>
```

```TypeScript
    pubDeleteUser(user: any): Promise<void>
```

```TypeScript
    pubDeleteInstitution(institution: any): Promise<void>
```