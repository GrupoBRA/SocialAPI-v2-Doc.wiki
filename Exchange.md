# Obtendo dados sociais de uma massa de pessoas

> POST

### Endpoint: /v1/pessoa-fisica/exchange/
Input: 
```Javascript
{
  "pf_ids": [
    "id1",
    "id2"
  ],
  "options": [
    "nome",
    "cpf",
    "nome_social",
    "sexo",
    "nascimento",
    "obito",
    "estado_civil",
    "escolaridade",
    "bio",
    "telefones",
    "emails",
    "enderecos",
    "foto_url",
    "familia",
    "document_count",
    "document_data",
    {
      "document_info": [
        "all"
      ]
    },
    {
      "documentos": [
        "cpf",
        "rg",
        "cnh",
        "titulo_eleitor"
      ]
    }
  ]
}
```

Retorno: 

```Javascript
{
  "success": true,
  "data": {
    "SocialAPI": [
        {
          "nome": "Nome da pessoa",
          "cpf": "01234567890",
          "foto_url": "(url da foto)"
        },
        {
          "nome": "Nome da pessoa 2",
          "cpf": "01234567892",
          "foto_url": "(url da foto)"
        }
      ]
  }
}
```
