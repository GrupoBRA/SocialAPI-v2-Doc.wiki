# Obtendo filhos da pessoa física

> GET

### Endpoint: /v1/pessoa-fisica/dependentes/filhos/{pf_id}/

Retorno conforme [este endpoint](https://github.com/BRAConsultoria/SocialAPI-v2-Doc/wiki/Obtendo-o-perfil-de-uma-pessoa-f%C3%ADsica).

# Inserindo um filho

> POST

### Endpoint: /v1/pessoa-fisica/dependentes/filhos/inserir/

```Javascript
{
  "parent_id":"{pf_id_atual}",
  "nome": "João Pedro Pozzebon",
  "sexo": "M",
  "nascimento": "2012-09-10",
  "device": {
    "id": "7df0723b4c86ab59711ea26c66642c47",
    "log": {
      "lat": -7.9839111,
      "lon": -34.8387671
    }
  }
}
```

Retorno:

> Status code: 201

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "pf_id":"aabbccdd",
         "timestamp":123456
      }
   }
}
```