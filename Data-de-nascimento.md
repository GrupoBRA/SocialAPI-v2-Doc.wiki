# Obtendo a data de nascimento

### Endpoint: /v1/pessoa-fisica/nascimento/{pf_id}/

> GET

Retorno: 

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "revisions":[
            {
               "pf_nascimento":"1999-12-31",
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "nome":"Nome do autor",
                  "timestamp":123123
               }
            },
            {
               "pf_nascimento":"1999-12-31",
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "nome":"Nome do autor",
                  "timestamp":123123
               }
            }
         ],
         "files":[
            {
               "pf_nasc_file_id":"{id}",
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
         ]
      },
      "others":{
         "pf_nascimento":"1999-12-31",
         "author":{
            "oid":"{oid}",
            "uupfid":"{uupfid}",
            "nome":"Nome do autor",
            "timestamp":123123
         }
      }
   }
}
```

# Alterando a data de nascimento

### Endpoint: /v1/pessoa-fisica/nascimento/{pf_id}/

> PUT

Payload:

```Javascript
{
   "pf_nascimento":"1999-12-31",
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

# Vinculando uma imagem a uma data de nascimento

### Endpoint: /v1/pessoa-fisica/nascimento/doc/

> POST

Payload:

```Javascript
{
   "pf_id":"{pf_id}",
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
         "pf_nasc_file_id":"{id}",
         "pf_id":"{id}",
         "file_id":"{id}"
      }
   }
}
```

# Removendo uma imagem vinculada

### Endpoint: /v1/pessoa-fisica/nascimento/doc/{pf_id}/{pf_nasc_file_id}/

> DELETE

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