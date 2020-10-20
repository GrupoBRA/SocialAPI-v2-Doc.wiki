Tabela: pf_tutor

# Obtendo a tutela

### Endpoint: /v1/pessoa-fisica/tutor/{pf_id}/

> GET

Retorno: 

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "revisions":[
            {
               "pf_id_tutor": "{snowflake-id}",
               "uupfid":"{uupfid}",
               "data_hora": "YYYY-MM-DD HH:MM:SS"
               }
            }
         ]
      }
   }
}
```

# Alterando a tutela

### Endpoint: /v1/pessoa-fisica/tutor/{pf_id}/

> PUT

Payload:

```Javascript
{
   "pf_id_tutor": "{snowflake-id}"
}
```

Retorno:

> Status code: 200

# Removendo a tutela

### Endpoint: /v1/pessoa-fisica/tutor/{pf_id}/

> DELETE

Payload:
(empty)

Retorno:

> Status code: 204