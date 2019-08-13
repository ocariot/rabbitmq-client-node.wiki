*Parâmetro:*

- *\<resourceName>: any* - Messagem que será encaminhada atráves do barramento;

*Retorno:*

- *Promise<void>* - A Promise não retornará nada, caso o subscribe no evento tenha sido realizada com sucesso. Em caso de erro, um exceção será retornada.

```TypeScript
    pubUpdateChild(child: any): Promise<void>

    pubUpdateFamily(family: any): Promise<void>

    pubUpdateEducator(educator: any): Promise<void>

    pubUpdateHealthProfessional(healthprofessional: any): Promise<void>

    pubUpdateApplication(application: any): Promise<void>

    pubDeleteUser(user: any): Promise<void>

    pubDeleteInstitution(institution: any): Promise<void>
```