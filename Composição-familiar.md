# Obtendo os integrantes

> GET

### Endpoint: /v1/pessoa-fisica/familia/{pf_id}/

Retorno conforme [este endpoint](https://github.com/BRAConsultoria/SocialAPI-v2-Doc/wiki/Obtendo-o-perfil-de-uma-pessoa-f%C3%ADsica).

# Vinculando um integrante

> POST

### Endpoint: /v1/pessoa-fisica/familia/inserir/

```Javascript
{
  "pf_id": "{pf_id}",
  "parent_id":"{pf_id}",
  "classificacao": "",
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

# Hashes de meta dados

- ytdld6 -> Filhos
- f4p7xc -> Enteados
- w8tnca -> Cônjuge
- tnarzl -> Companheiro(a)
- orad47 -> Pais
- all2rq -> Netos
- bqcsnt -> Irmãos