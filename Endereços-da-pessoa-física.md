# Obtendo os endereços de uma pessoa física

### Endpoint: /v1/pessoa-fisica/enderecos/{pf_id}/

> GET

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "revisions":[
            {
               "pf_end_id":"{id}",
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
               },
               "revisions":[
                  {
                     "pf_end_id":"{id}",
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
               ]
            },
            {
               "pf_end_id":"{id}",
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
               },
               "revisions":[
                  {
                     "pf_end_id":"{id}",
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
               ]
            }
         ],
         "files":[
            {
               "end_file_id":"{id}",
               "file_url":"url-image.jpg",
               "width":675,
               "height":325,
               "coordinate_x":90,
               "coordinate_y":120,
               "rotate":90.00,
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "nome":"Nome do autor",
                  "timestamp":123123
               }
            }
         ],
         "others":{
            "pf_end_id":"{id}",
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
      }
   }
}
```

# Forçando flush do cache

### Endpoint /v1/pessoa-fisica/enderecos/flush/{pf_id}/

> GET

Retorno conforme [este endpoint](https://github.com/BRAConsultoria/SocialAPI-v2-Doc/wiki/Endere%C3%A7os-da-pessoa-f%C3%ADsica#obtendo-os-endere%C3%A7os-de-uma-pessoa-f%C3%ADsica).

# Inserindo um endereço

### Endpoint: /v1/pessoa-fisica/enderecos/

> POST

Payload:

```Javascript
{
   "pf_id":"{pf_id}",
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
         "pf_end_id":"{id}"
      }
   }
}
```

# Alterando um endereço

### Endpoint: /v1/pessoa-fisica/enderecos/{pf_id}/{pf_end_id}/

> PUT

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

> Status code: 200

# Removendo um endereço

### Endpoint: /v1/pessoa-fisica/enderecos/{pf_id}/{pf_end_id}/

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

> Status code: 200

# Vinculando uma imagem a um endereço

### Endpoint: /v1/pessoa-fisica/enderecos/doc/

> POST

Payload:

```Javascript
{
   "end_id":"{end_id}",
   "file_id":"{file_id}",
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
         "end_file_id":"{id}",
         "pf_id":"{id}",
         "file_id":"{id}"
      }
   }
}
```

# Removendo a imagem de um endereço

### Endpoint: /v1/pessoa-fisica/enderecos/doc/{pf_id}/{end_file_id}/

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

> Status code: 200