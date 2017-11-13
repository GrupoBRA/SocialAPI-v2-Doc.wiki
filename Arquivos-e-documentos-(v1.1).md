# Obtendo imagens pelo tipo de documento

### GET: /v1.1/pessoa-fisica/document/{pf_id}/{param}/

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "cnbbg1":[
            {
               "file_id":"{id}",
               "file_url":"",
               "public":true,
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "timestamp":123123
               }
            }
         ],
         "j8rzfu":[
            {
               "file_id":"{id}",
               "file_url":"",
               "public":false,
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "timestamp":123123
               }
            }
         ]
      }
   }
}
```

# Alterando a privacidade de uma imagem

### PATCH: /v1.1/pessoa-fisica/document/privacy/{pf_id}/{file_id}/

Payload:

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

> 200