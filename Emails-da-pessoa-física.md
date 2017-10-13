Issue: https://github.com/BRAConsultoria/SocialAPI-v2/issues/43

# Obtendo os emails de uma pessoa física

### Endpoint: /v1/pessoa-fisica/emails/{pf_id}/

> GET

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "revisions":[
            {
               "pf_email_id":"{id}",
               "email_id":"{id}",
               "email":"a@b.com",
               "email_verif":1,
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "nome":"Nome do autor",
                  "timestamp":123123
               },
               "revisions":[
                  {
                     "pf_email_id":"{id}",
                     "email_id":"{id}",
                     "email":"a@b.com",
                     "email_verif":0,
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
               "pf_email_id":"{id}",
               "email_id":"{id}",
               "email":"b@ccc.net",
               "email_verif":1,
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "nome":"Nome do autor",
                  "timestamp":123123
               },
               "revisions":[
                  {
                     "pf_email_id":"{id}",
                     "email_id":"{id}",
                     "email":"a@terra.com",
                     "email_verif":1,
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
            "pf_email_id":"{id}",
            "email_id":"{id}",
            "email":"a@b.com",
            "email_verif":1,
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

# Forçando flush do cache

### Endpoint /v1/pessoa-fisica/emails/flush/{pf_id}/

> GET

Retorno conforme [este endpoint](https://github.com/BRAConsultoria/SocialAPI-v2-Doc/wiki/Emails-da-pessoa-f%C3%ADsica#obtendo-os-emails-de-uma-pessoa-f%C3%ADsica).

# Inserindo um email

### Endpoint: /v1/pessoa-fisica/emails/

> POST

Payload:

```Javascript
{
   "pf_id":"{id}",
   "email":"a@b.com",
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
         "pf_email_id":"{id}"
      }
   }
}
```

# Alterando um email

### Endpoint: /v1/pessoa-fisica/email/{pf_id}/{pf_email_id}/

> PUT

Payload:

```Javascript
{
   "email":"aaa@b.com",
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

# Removendo um email

### Endpoint: /v1/pessoa-fisica/emails/{pf_id}/{pf_email_id}/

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


***


# Requisitando disparo de código via email

### Endpoint: /v1/pessoa-fisica/emails/validate/{pf_id}/{pf_email_id}/

> GET

Retorno:

> Status code: 206 (Conteúdo parcial)

# Confirmando o código recebido via email

### Endpoint: /v1/pessoa-fisica/emails/validate/

> POST

Payload: 

```Javascript
{
   "pf_id": "{pf_id}",
   "pf_email_id": "{pf_email_id}",
   "validate-code": "abcd123"
}
```

Retorno:

> Status code: 202 (Aceito)