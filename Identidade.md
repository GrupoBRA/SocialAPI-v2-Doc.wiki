# Obtendo a identidade de uma pessoa

### Endpoint: /v1/pessoa-fisica/identidade/{pf_id}/

> Método: GET

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "pf_rg_id":"abcde123",
         "pf_rg_hist_id":"qwerty123",
         "pf_rg":"123123XX",
         "pf_rg_emissao":"2001-01-01",
         "pf_rg_uf":"MT",
         "pf_rg_ent_classe_meta":"{hash}",
         "author":{
            "oid":"{oid}",
            "uupfid":"{uupfid}",
            "nome":"Nome do autor",
            "timestamp":123123
         },
         "files":[
            {
               "pf_rg_file_id":"{id}",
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
      "revisions":[
         {
            "pf_rg_id":"abcde123",
            "pf_rg_hist_id":"qwerty122",
            "pf_rg":"123123XX",
            "pf_rg_emissao":"2001-01-01",
            "pf_rg_uf":"MT",
            "pf_rg_ent_classe_meta":"{hash}",
            "author":{
               "oid":"{oid}",
               "uupfid":"{uupfid}",
               "nome":"Nome do autor",
               "timestamp":123123
            }
         }
      ],
      "others":[
         {
            "pf_rg_id":"abcde123",
            "pf_rg_hist_id":"qwerty121",
            "pf_rg":"123123XX",
            "pf_rg_emissao":"2001-01-01",
            "pf_rg_uf":"MT",
            "pf_rg_ent_classe_meta":"{hash}",
            "author":{
               "oid":"{oid}",
               "uupfid":"{uupfid}",
               "nome":"Nome do autor",
               "timestamp":123123
            }
         }
      ]
   }
}
```