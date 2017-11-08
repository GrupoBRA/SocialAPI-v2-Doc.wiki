# Obtendo a raça/cor

### Endpoint: /v1/pessoa-fisica/raca-cor/{pf_id}/

> GET

Retorno: 

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "revisions":[
            {
               "pf_racacor":"hash",
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "nome":"Nome do autor",
                  "timestamp":123123
               }
            },
            {
               "pf_racacor":"hash",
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
         "pf_racacor":"hash",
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

# Alterando a raça/cor

### Endpoint: /v1/pessoa-fisica/raca-cor/{pf_id}/

> PUT

Payload:

```Javascript
{
   "pf_racacor":"hash",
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

* Hash principal -> j8h75t
* Branca -> pomf97
* Preta -> hjgun2
* Parda -> wfp3ug
* Amarela -> qvo1qv
* Indígena -> uzviwp
* Não informado -> zhpq9e