# Obtendo a escolaridade

### Endpoint: /v1/pessoa-fisica/escolaridade/{pf_id}/

> GET

Retorno: 

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "revisions":[
            {
               "pf_escol":"abcdef",
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "nome":"Nome do autor",
                  "timestamp":123123
               }
            },
            {
               "pf_escol":"abcdef",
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
               "pf_escol_file_id":"{id}",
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
         "pf_escol":"abcdef",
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

# Alterando a escolaridade

### Endpoint: /v1/pessoa-fisica/escolaridade/{pf_id}/

> PUT

Payload:

```Javascript
{
   "pf_escol":"abcdef",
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

# Hashes

* Hash principal -> h8z10p
* Analfabeto -> wgp8jw
* Alfabetizado sem cursos regulares -> kqark5 
* Fundamental incompleto -> n2nskn
* Fundamental completo -> rigpry
* Médio incompleto -> sv5r91
* Médio completo -> 1ewexp
* Superior incompleto -> nmslv6
* Superior completo -> c8mosq
* Pós-graduação -> mecjri
* Especialização -> nhgm9q
* Mestrado -> qaiha8
* Doutorado -> t0bnoy
* Não informado -> nlari2