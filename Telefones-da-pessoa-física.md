# Obtendo os telefones de uma pessoa física

### Endpoint: /v1/pessoa-fisica/telefones/{pf_id}/

> GET

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "revisions":[
            {
               "pf_tel_id":"{id}",
               "tel_id":"{id}",
               "tel_tipo":"F|M",
               "tel_ddi":55,
               "tel_ddd":81,
               "tel_prefixo":"99777",
               "tel_sufixo":"6667",
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "nome":"Nome do autor",
                  "timestamp":123123
               },
               "revisions":[
                  {
                     "pf_tel_id":"{id}",
                     "tel_id":"{id}",
                     "tel_tipo":"F|M",
                     "tel_ddi":55,
                     "tel_ddd":81,
                     "tel_prefixo":"99777",
                     "tel_sufixo":"6669",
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
               "pf_tel_id":"{id}",
               "tel_id":"{id}",
               "tel_tipo":"F|M",
               "tel_ddi":55,
               "tel_ddd":81,
               "tel_prefixo":"3011",
               "tel_sufixo":"0702",
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "nome":"Nome do autor",
                  "timestamp":123123
               },
               "revisions":[
                  {
                     "pf_tel_id":"{id}",
                     "tel_id":"{id}",
                     "tel_tipo":"F|M",
                     "tel_ddi":55,
                     "tel_ddd":81,
                     "tel_prefixo":"3011",
                     "tel_sufixo":"0701",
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
         "others":{
            "pf_tel_id":"{id}",
            "tel_id":"{id}",
            "tel_tipo":"F|M",
            "tel_ddi":55,
            "tel_ddd":81,
            "tel_prefixo":"99777",
            "tel_sufixo":"6667",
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