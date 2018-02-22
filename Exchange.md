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
    "foto_url"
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
