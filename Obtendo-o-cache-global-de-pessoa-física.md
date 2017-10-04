### Endpoint: /v1/pessoa-fisica/search/cache-results/

O endpoint "cache-results" retorna os últimos cadastros pesquisados considerando a chave **{oid}** do usuário em sessão. 

> Método: GET

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":[
         {
            "pf_id":"abcd123",
            "cpf":"00202880184",
            "nome":"Vinícius Alpha Pozzebon Jr",
            "nome_social":"Vinícius Alpha Pozzebon Jr",
            "nascimento":"1983-05-18",
            "obito":null,
            "sexo":"M",
            "est_civil_meta":"hash",
            "escol_meta":"hash",
            "foto":"https://s3-sa-east-1.amazonaws.com/alpha-onxerp/086bb1deb0e53a65.jpg",
            "timestamp":1504285146
         }
      ]
   }
}
```

***

Issue de referência: https://github.com/BRAConsultoria/SocialAPI-v2/issues/5