# Obtendo o PIS/PASEP/NIT

### GET: /v1/pessoa-fisica/ppn/{pf_id}/

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "revisions":[
            {
               "pf_ppn_id":"{id}",
               "pf_ppn":"123123XX",
               "pf_ppn_emissao":"2001-01-01",
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "nome":"Nome do autor",
                  "timestamp":123123
               }
            },
            {
               "pf_ppn_id":"{id}",
               "pf_ppn":"123123XX",
               "pf_ppn_emissao":"2001-01-01",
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
               "pf_ppn_id":"{id}",
               "pf_ppn":"123123XX",
               "pf_ppn_emissao":"2001-01-01",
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
}
```

# Inserindo o PIS/PASEP/NIT

### POST: /v1/pessoa-fisica/ppn/

Payload:

```Javascript
{
   "pf_id":"{pf_id}",
   "pf_ppn":"123123XX",
   "pf_ppn_emissao":"2001-01-01",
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

# Alterando o PIS/PASEP/NIT

### PUT: /v1/pessoa-fisica/ppn/{pf_id}/{pf_ppn_id}/

Payload:

```Javascript
{
   "pf_id":"{pf_id}",
   "pf_ppn":"123123XX",
   "pf_ppn_emissao":"2001-01-01",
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