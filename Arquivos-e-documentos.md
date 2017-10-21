# Antes de prosseguir, saiba:

### Os endpoints abaixo utilizam uma mesclagem experimental do melhor dos padrões de API [REST](https://pt.wikipedia.org/wiki/REST) e [GraphQL](http://graphql.org/learn/).

***

# Obtendo as imagens pelo tipo de documento

### Endpoint: /v1/pessoa-fisica/document/{pf_id}/type/{param}/

A variável {param} aceita as possibilidades abaixo, além de aceitar receber mais de um tipo, sendo separados os valores por vírgula:

- all -> Retorna todos as imagens vinculadas à pessoa, independente dos tipos de documentos;
- s4ljz9 -> Nome Civil;
- cnbbg1 -> Nome Social;
- me1zbp -> CPF;
- kilwf3 -> Comprovante do Estado Civil;
- cjiy3i -> Comprovante de Escolaridade;
- ...

Exemplos:

- **Retornando todas as imagens vinculadas à pessoa:**
  - /v1/pessoa-fisica/document/{pf_id}/type/all/

- **Retornando imagens do tipo CPF:**
  - /v1/pessoa-fisica/document/{pf_id}/type/me1zbp/

- **Retornando imagens do tipo Comprovante de Estado Civil e Comprovante de Escolaridade:**
  - /v1/pessoa-fisica/document/{pf_id}/type/kilwf3,cjiy3i/

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "cnbbg1":[
            {
               "file_id":"{id}",
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "nome":"Nome do autor",
                  "timestamp":123123
               }
            }
         ],
         "j8rzfu":[
            {
               "file_id":"{id}",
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

# Obtendo tipos de documento vinculados à uma imagem

> GET

### Endpoint: /v1/pessoa-fisica/document/{pf_id}/id/{file_id}/

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "cnbbg1":[
            {
               "file_id":"{id}",
               "author":{
                  "oid":"{oid}",
                  "uupfid":"{uupfid}",
                  "nome":"Nome do autor",
                  "timestamp":123123
               }
            }
         ],
         "j8rzfu":[
            {
               "file_id":"{id}",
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

# Vinculando ou desvinculando uma imagem a um (ou mais) tipo(s) de documento(s)

> PUT

### Endpoint: /v1/pessoa-fisica/document/change/

Payload:

```Javascript
{
   "pf_id":"{pf_id}",
   "file_id":"{file_id}",
   "add":[
      "cnbbg1",
      "j8rzfu"
   ],
   "remove":[
      "me1zbp"
   ],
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