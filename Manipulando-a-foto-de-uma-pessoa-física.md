# Obtendo fotos de uma pessoa

### Endpoint: /v1/pessoa-fisica/foto/{pf_id}/

> Método: GET

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "public":[
            {
               "pf_foto_id":"{pf_foto_id}",
               "foto_url":"url-foto.jpg",
               "width":675,
               "height":325,
               "coordinate_x":90,
               "coordinate_y":120,
               "rotate":90.00,
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "nome":"Vinicius Pozzebon",
                  "timestamp":"{data_hora}"
               }
            }
         ],
         "private":[
            {
               "pf_foto_id":"{pf_foto_id}",
               "foto_url":"url-foto.jpg",
               "width":675,
               "height":325,
               "coordinate_x":90,
               "coordinate_y":120,
               "rotate":90.00,
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "nome":"Vinicius Pozzebon",
                  "timestamp":123123123
               }
            }
         ]
      }
   }
}
```

# Modificando

**Modelo de funcionamento**

Estes endpoints consideram que [você já fez o upload](https://github.com/BRAConsultoria/StorageAPI-Doc/wiki/Manipulando-documentos#upload-com-promise) da imagem para StorageAPI e recebeu a chave pública {file_id} que identifica o arquivo de imagem enviado. 

Com a chave pública em mãos, prossiga com as requisições abaixo.

***

# Inserindo uma foto

### Endpoint: /v1/pessoa-fisica/foto/

> Método: POST

Payload:

```Javascript
{
   "pf_id":"{pf_id}",
   "file_id":"{file_id}",
   "privacy":"[public|private]",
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
         "pf_foto_id":"{id}",
         "pf_id":"{id}",
         "file_id":"{id}"
      }
   }
}
```

# Alterando uma foto

O atributo privacidade da foto do perfil de uma pessoa pode ser alterado através deste endpoint.

### Endpoint: /v1/pessoa-fisica/foto/{pf_id}/{pf_foto_id}/

> Método: PATCH

```Javascript
{
   "privacy":"[public|private]",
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

# Removendo uma foto

### Endpoint: /v1/pessoa-fisica/foto/{pf_id}/{pf_foto_id}/

> Método: DELETE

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