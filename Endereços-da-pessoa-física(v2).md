# Inserindo um endereço

### Endpoint: /v1/endereco/

> POST

Payload:

```Javascript
{
   "end_cidade": "Olinda",
   "end_uf": "PE",
   "end_bairro": "JARDIM ATLÂNTICO",
   "end_cep": "53140140",
   "end_tipo_lograd":"RUA",
   "end_lograd": "JORNALISTA EDSON REGIS",
   "end_num": "1344",
   "end_compl": "PERTO DO MAR"
}
```

Retorno:

> Status code: 201

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "end_id": "{end_id}"
      }
   }
}
```

# Obtendo os endereços de uma pessoa física

### Endpoint: /v1/pessoa-fisica/enderecos/{pf_id}/

> GET

Retorno:

```Javascript
{
  "success": true,
  "data": {
    "SocialAPI": [
      {
        "end_id": "{id}",
        "end_cidade": "Olinda",
        "end_uf": "PE",
        "end_bairro": "JARDIM ATLÂNTICO",
        "end_cep": "53140140",
        "end_tipo_lograd": "RUA",
        "end_lograd": "JORNALISTA EDSON REGIS",
        "end_num": "1344",
        "end_compl": "PERTO DO MAR",
        "author": {
          "oid": "{oid}",
          "uupfid": "{uupfid}",
          "nome": "Nome do autor",
          "timestamp": 123123
        }
      }
    ]
  }
}
```

# Removendo um endereço

### Endpoint: /v1/pessoa-fisica/enderecos/{pf_id}/{end_id}/

> DELETE

Payload:
(empty)
Retorno:

> Status code: 204
