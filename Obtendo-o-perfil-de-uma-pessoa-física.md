### Endpoint: /v1/pessoa-fisica/perfil/{pf_id}/

> Método: GET

Retorno:

> Status code: 200

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "pf_id":"abcd123",
         "pf_cpf":"00202880184",
         "pf_nome":"Vinícius Alpha Pozzebon Jr",
         "pf_nome_social":"Vinícius Alpha Pozzebon Jr",
         "pf_nascimento":"1983-05-18",
         "pf_obito":null,
         "pf_sexo":"M",
         "pf_est_civil_meta":"hash",
         "pf_escol_meta":"hash",
         "timestamp":1504285146,
         "files":{
            "foto":{
               "pf_foto_id":"{id}",
               "file_url":"url-image.jpg",
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "nome":"Nome do autor",
                  "timestamp":123123
               }
            },
            "nome_social":{

            },
            "nascimento":{
               "pf_nasc_file_id":"{id}",
               "file_url":"url-image.jpg",
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "nome":"Nome do autor",
                  "timestamp":123123
               }
            },
            "obito":{

            },
            "est_civil":{

            },
            "escol":{

            }
         }
      }
   }
}
```

***

Issue de referência: https://github.com/BRAConsultoria/SocialAPI-v2/issues/3