*Parâmetro:*

- `<resourceName>: any` - Messagem que será encaminhada atráves do barramento;

*Retorno:*

- `Promise<void>` - A Promise não retornará nada, caso o subscribe no evento tenha sido realizada com sucesso. Em caso de erro, um exceção será retornada.

---

##### Método para publicar dos dados atualizados de uma criança.

```TypeScript
    pubUpdateChild(child: any): Promise<void>
```
Exemplo de utilização:

```TypeScript
   const message = {
    "id": "5a62be07de34500146d9c544",
    "username": "BR9999",
    "gender": "male",
    "age": 11,
    "institution": {
      "id": "5a62be07de34500146d9c624",
      "type": "Institute of Scientific Research",
      "name": "NUTES/UEPB",
      "address": "Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600",
      "latitude": -7.2100766,
      "longitude": -35.9175756
    }
   }

   pubUpdateChild(child: message): Promise<void>
```

---

##### Método para publicar os dados atualizados de uma família.

```TypeScript
    pubUpdateFamily(family: any): Promise<void>
```
Exemplo de utilização:

```TypeScript
   const message = {
    "id": "5a62be07de34500146d9c544",
    "username": "family01",
    "children": [
      {
        "id": "5a62be07de34500146d9c544",
        "username": "BR9999",
        "gender": "male",
        "age": 11,
        "institution": {
          "id": "5a62be07de34500146d9c624",
          "type": "Institute of Scientific Research",
          "name": "NUTES/UEPB",
          "address": "Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600",
          "latitude": -7.2100766,
          "longitude": -35.9175756
        }
      }
    ],
    "institution": {
      "id": "5a62be07de34500146d9c624",
      "type": "Institute of Scientific Research",
      "name": "NUTES/UEPB",
      "address": "Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600",
      "latitude": -7.2100766,
      "longitude": -35.9175756
    }
  }

   pubUpdateFamily(family: message): Promise<void>
```

---

##### Método para publicar os dados atulizados de um educador específico.

```TypeScript
    pubUpdateEducator(educator: any): Promise<void>
```
##### Exemplo de utilização:

```TypeScript
const message = {
    "id": "5a62be07de34500146d9c544",
    "username": "educator01",
    "children_groups": [
      {
        "id": "5a62be07de34500146d9c544",
        "name": "Group One",
        "children": [
          {
            "id": "5a62be07de34500146d9c544",
            "username": "BR9999",
            "gender": "male",
            "age": 11,
            "institution": {
              "id": "5a62be07de34500146d9c624",
              "type": "Institute of Scientific Research",
              "name": "NUTES/UEPB",
              "address": "Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600",
              "latitude": -7.2100766,
              "longitude": -35.9175756
            }
          }
        ],
        "school_class": "4th Grade"
      }
    ],
    "institution": {
      "id": "5a62be07de34500146d9c624",
      "type": "Institute of Scientific Research",
      "name": "NUTES/UEPB",
      "address": "Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600",
      "latitude": -7.2100766,
      "longitude": -35.9175756
    }
  }

   pubUpdateEducator(educator: message): Promise<void>
```
---

##### Método para publicar a atualização dos dados de um específico profissional de saúde

```TypeScript
    pubUpdateHealthProfessional(healthprofessional: any): Promise<void>
```
Exemplo de utilização

```TypeScript
const message = {
    "id": "5a62be07de34500146d9c544",
    "username": "healthprofessional01",
    "children_groups": [
      {
        "id": "5a62be07de34500146d9c544",
        "name": "Group One",
        "children": [
          {
            "id": "5a62be07de34500146d9c544",
            "username": "BR9999",
            "gender": "male",
            "age": 11,
            "institution": {
              "id": "5a62be07de34500146d9c624",
              "type": "Institute of Scientific Research",
              "name": "NUTES/UEPB",
              "address": "Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600",
              "latitude": -7.2100766,
              "longitude": -35.9175756
            }
          }
        ],
        "school_class": "4th Grade"
      }
    ],
    "institution": {
      "id": "5a62be07de34500146d9c624",
      "type": "Institute of Scientific Research",
      "name": "NUTES/UEPB",
      "address": "Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600",
      "latitude": -7.2100766,
      "longitude": -35.9175756
    }
  }

   pubUpdateHealthProfessional(healthprofessional: message): Promise<void>
```

---

##### Método para publicar a atualização dos dados

```TypeScript
    pubUpdateApplication(application: any): Promise<void>
```
Exemplo de utilização:

```TypeScript
const message = {
    "id": "5a62be07de34500146d9c544",
    "username": "APPBR01",
    "application_name": "Raspberry Pi 3 Model B+",
    "institution": {
      "id": "5a62be07de34500146d9c624",
      "type": "Institute of Scientific Research",
      "name": "NUTES/UEPB",
      "address": "Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600",
      "latitude": -7.2100766,
      "longitude": -35.9175756
    }
  }

   pubUpdateApplication(application: message): Promise<void>
```

---

##### Método

```TypeScript
    pubDeleteUser(user: any): Promise<void>
```
Exemplo de utilização:

```TypeScript
const message = {
    "id": "5a62be07de34500146d9c624",
    "type": "Institute of Scientific Research",
    "name": "NUTES/UEPB",
    "address": "Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600",
    "latitude": -7.2100766,
    "longitude": -35.9175756
  }

   pubDeleteUser(user: message): Promise<void>
```

---

##### Método

```TypeScript
    pubDeleteInstitution(institution: any): Promise<void>
```
Exemplo de utilização:

```TypeScript
const message = {
    "id": "5a62be07de34500146d9c624",
    "type": "Institute of Scientific Research",
    "name": "NUTES/UEPB",
    "address": "Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600",
    "latitude": -7.2100766,
    "longitude": -35.9175756
  }

   pubDeleteInstitution(institution: message): Promise<void>
```