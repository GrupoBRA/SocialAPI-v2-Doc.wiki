### Endpoint: /v1/pessoa-fisica/inserir/

Payload:

> Método: POST

```Javascript
{
  "nome": "Vinicius Pozzebon",
  "cpf": "00202880184",
  "sexo": "M",
  "nascimento": "1983-05-18",
  "device": {
    "id": "7df0723b4c86ab59711ea26c66642c47",
    "log": {
      "lat": -7.9839111,
      "lon": -34.8387671,
      "ip": "127.0.0.0"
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