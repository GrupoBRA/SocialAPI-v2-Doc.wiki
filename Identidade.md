# Obtendo a identidade de uma pessoa

### Endpoint: /v1/pessoa-fisica/identidade/{pf_id}/

> GET

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "revisions":[
            {
               "pf_rg_id":"{id}",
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
            },
            {
               "pf_rg_id":"{id}",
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
         "files":[
            {
               "pf_rg_file_id":"{id}",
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
         ],
         "others":{
            "pf_rg_id":"{id}",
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
      }
   }
}
```

# Inserindo uma identidade

### Endpoint: /v1/pessoa-fisica/identidade/

> POST

Payload:

```Javascript
{
   "pf_id":"{pf_id}",
   "pf_rg":"123123XX",
   "pf_rg_emissao":"2001-01-01",
   "pf_rg_uf":"MT",
   "pf_rg_ent_classe_meta":"{hash}",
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

# Alterando uma identidade

### Endpoint: /v1/pessoa-fisica/identidade/{pf_id}/{pf_rg_id}/

> PUT

Payload:

```Javascript
{
   "pf_rg":"123123XX",
   "pf_rg_emissao":"2001-01-01",
   "pf_rg_uf":"MT",
   "pf_rg_ent_classe_meta":"{hash}",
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

# Vinculando uma imagem a uma identidade

### Endpoint: /v1/pessoa-fisica/identidade/doc/

> POST

Payload:

```Javascript
{
   "pf_rg_id":"{pf_rg_id}",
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
         "pf_rg_file_id":"{id}",
         "pf_id":"{id}",
         "file_id":"{id}"
      }
   }
}
```

# Removendo a imagem de uma identidade

### Endpoint: /v1/pessoa-fisica/identidade/doc/{pf_id}/{pf_rg_file_id}/

> DELETE

Payload:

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