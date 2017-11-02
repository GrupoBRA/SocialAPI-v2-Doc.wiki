# Obtendo um endereço

### Endpoint: /v1/endereco/{end_id}/

> GET

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "current":[
            {
               "end_id":"{id}",
               "cidade_cod":999,
               "bairro_cod":99,
               "end_cep":"78455000",
               "end_tipo_lograd":"AVENIDA",
               "end_lograd":"Sobe e Desce",
               "end_num":"379S",
               "end_compl":"Onde ninguém me conhece",
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "nome":"Nome do autor",
                  "timestamp":123123
               }
            }
         ],
         "revisions":[

         ],
         "others":[

         ]
      }
   }
}
```

# Inserindo um endereço

### Endpoint: /v1/endereco/

> POST

Payload:

```Javascript
{
   "cidade_cod":999,
   "bairro_cod":99,
   "end_cep":"78455000",
   "end_tipo_lograd":"AVENIDA",
   "end_lograd":"Sobe e Desce",
   "end_num":"379S",
   "end_compl":"Onde ninguém me conhece",
   "device":{
      "id":"7df0723b4c86ab59711ea26c66642c47",
      "log":{
         "lat":"-7.9839111",
         "lon":"-34.8387671"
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
         "end_id": "{end_id}"
      }
   }
}
```

# Removendo um endereço

### Endpoint: /v1/endereco/{end_id}/

> DELETE

Payload:

```Javascript
{
   "device":{
      "id":"7df0723b4c86ab59711ea26c66642c47",
      "log":{
         "lat":"-7.9839111",
         "lon":"-34.8387671"
      }
   }
}
```

Retorno:

> Status code: 204