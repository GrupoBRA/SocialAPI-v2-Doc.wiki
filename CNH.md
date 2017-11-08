# Obtendo a CNH de uma pessoa

### GET: /v1/pessoa-fisica/cnh/

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "revisions":[
            {
               "pf_cnh_id":"{id}",
               "pf_cnh":"123123XX",
               "pf_cnh_validade":"2001-01-01",
               "pf_cnh_prim_hab":"2001-01-01",
               "pf_cnh_cat":"hash",
               "pf_cnh_obs":"text",
               "pf_cnh_emissao":"2001-01-01",
               "cidade_id":"1",
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "nome":"Nome do autor",
                  "timestamp":123123
               }
            }
         ],
         "others":[
            
         ]
      }
   }
}
```