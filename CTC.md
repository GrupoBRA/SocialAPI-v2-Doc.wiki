# Obtendo as CTC's de uma pessoa
> GET
### Endpoint: /v1/pessoa-fisica/ctc/{pf_id}/

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "revisions":[
            {
               "pf_ctc_hist_id":"{id}",
               "pf_ctc_id":"{id}",
               "pf_ctc_num":"123123XX",
               "pf_ctc_emissor":"Ministério da Previdência Social",
               "pf_ctc_cnpj_emissor":"10582517000190",
               "pf_ctc_emissao":"2001-01-01",
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "nome":"Nome do autor",
                  "timestamp":123123
               },
               "revisions":[

               ]
            },
            {
               "pf_ctc_hist_id":"{id}",
               "pf_ctc_id":"{id}",
               "pf_ctc_num":"123123XX",
               "pf_ctc_emissor":"Ministério da Previdência Social",
               "pf_ctc_cnpj_emissor":"10582517000190",
               "pf_ctc_emissao":"2001-01-01",
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "nome":"Nome do autor",
                  "timestamp":123123
               },
               "revisions":[

               ]
            }
         ],
         "files":[
            {
               "pf_ctc_file_id":"{id}",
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
            "pf_ctc_id":"{id}",
            "pf_ctc_num":"123123XX",
            "pf_ctc_emissor":"Ministério da Previdência Social",
            "pf_ctc_cnpj_emissor":"10582517000190",
            "pf_ctc_emissao":"2001-01-01",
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

# Forçando o flush do cache
> GET
### Endpoint: /v1/pessoa-fisica/ctc/flush/{pf_id}/

Retorno conforme [o endpoint](https://github.com/BRAConsultoria/SocialAPI-v2-Doc/wiki/CTC#obtendo-as-ctcs-de-uma-pessoa).

# Inserindo uma CTC
> POST
### Endpoint: /v1/pessoa-fisica/ctc/

Payload:

```Javascript
{
   "pf_id":"{pf_id}",
   "pf_ctc_num":"123123XX",
   "pf_ctc_emissor":"Ministério da Previdência Social",
   "pf_ctc_cnpj_emissor":"10582517000190",
   "pf_ctc_emissao":"2001-01-01",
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

# Alterando uma CTC
> PUT
### Endpoint: /v1/pessoa-fisica/ctc/{pf_id}/{pf_ctc_hist_id}/

Payload:

```Javascript
{
   "pf_ctc_num":"123123XX",
   "pf_ctc_emissor":"Ministério da Previdência Social",
   "pf_ctc_cnpj_emissor":"10582517000190",
   "pf_ctc_emissao":"2001-01-01",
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

# Removendo uma CTC
> DELETE
### Endpoint: /v1/pessoa-fisica/ctc/{pf_id}/{pf_ctc_id}/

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

> Status code: 204

# Vinculando uma imagem a uma CTC
> POST
### Endpoint: /v1/pessoa-fisica/ctc/doc/

Payload:

```Javascript
{
   "pf_ctc_id":"{pf_ctc_id}",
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
         "pf_ctc_file_id":"{id}",
         "pf_id":"{id}",
         "file_id":"{id}"
      }
   }
}
```

# Removendo a imagem de uma CTC
> DELETE
### Endpoint: /v1/pessoa-fisica/ctc/doc/{pf_id}/{pf_ctc_file_id}/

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

> Status code: 204