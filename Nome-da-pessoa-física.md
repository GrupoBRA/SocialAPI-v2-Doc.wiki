# Obtendo o nome de uma pessoa

### Endpoint: /v1/pessoa-fisica/nome/{pf_id}/

> GET

Retorno: 

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "pf_nome":"Nome da pessoa",
         "author":{
            "oid":"{oid}",
            "uupfid":"{uupfid}",
            "nome":"Nome do autor",
            "timestamp":123123
         },
         "revisions":[
            {
               "pf_nome":"Nome da pessoa",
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
               "pf_nome_file_id":"{id}",
               "file_url":"url-image.jpg",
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
         "{oid1}":{
            "pf_nome":"Nome da pessoa",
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