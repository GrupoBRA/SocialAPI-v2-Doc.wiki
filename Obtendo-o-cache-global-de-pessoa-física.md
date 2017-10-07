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
            "pf_cpf":"00202880184",
            "pf_nome":"Vinícius Alpha Pozzebon Jr",
            "pf_nascimento":"1983-05-18",
            "timestamp":1504285146,
            "files":{
               "file_url":"url-image.jpg"
            }
         }
      ]
   }
}
```

***

Issue de referência: https://github.com/BRAConsultoria/SocialAPI-v2/issues/5