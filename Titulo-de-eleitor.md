# Obtendo o título de eleitor de uma pessoa

### GET: /v1/pessoa-fisica/titulo-eleitor/{pf_id}/

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "revisions":[
            {
               "pf_tit_ele_id":"{id}",
               "pf_tit_ele":"123123XX",
               "pf_tit_ele_sec":"A32",
               "pf_tit_ele_zon":"B24",
               "pf_tit_ele_emissao":"2001-01-01",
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

# Inserindo um título de eleitor

### POST: /v1/pessoa-fisica/titulo-eleitor/

Payload:

```Javascript
{
   "pf_id":"{pf_id}",
   "pf_tit_ele":"123123XX",
   "pf_tit_ele_sec":"AA21",
   "pf_tit_ele_zon":"BB34",
   "pf_tit_ele_emissao":"2001-01-01",
   "cidade_id":"1",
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

# Alterando um título de eleitor

### PUT: /v1/pessoa-fisica/titulo-eleitor/{pf_id}/{pf_tit_ele_id}/

Payload:

```Javascript
{
   "pf_id":"{pf_id}",
   "pf_tit_ele":"123123XX",
   "pf_tit_ele_sec":"AA21",
   "pf_tit_ele_zon":"BB34",
   "pf_tit_ele_emissao":"2001-01-01",
   "cidade_id":"1",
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
