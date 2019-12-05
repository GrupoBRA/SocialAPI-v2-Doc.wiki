### Endpoint: /v1/pessoa-fisica/perfil/{pf_id}/

> Método: PATCH

Payload:

```Javascript
{
   "nome":"Novo nome da pessoa",
   "nome_social":"Novo nome social",
   "nascimento":"2001-01-01",
   "filiacao": [
       {
         "pf_filiacao_tipo": "M",
         "pf_filiacao_nome": "Nome da mãe da pessoa"
       },
       {
         "pf_filiacao_tipo": "P",
         "pf_filiacao_nome": "Nome do pai da pessoa"
       }
   ],
   "obito":"2100-01-01",
   "sexo":"M",
   "escol":"hash",
   "est_civil":"hash",
   "pf_obs": "Observações pertinentes",
   "device":{
      "id":"7df0723b4c86ab59711ea26c66642c47",
      "log":{
         "lat":-7.9839111,
         "lon":-34.8387671
      }
   }
}
```

Retorno: 

> Status code: 200


***
Issue de referência: https://github.com/BRAConsultoria/SocialAPI-v2/issues/7