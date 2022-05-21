### GET /v1/person/messages/

1. Verificar na collection [Messages](https://github.com/GrupoBRA/SocialAPI-v2-Doc/wiki/Message) todos os documentos vinculados ao usuário na sua entidade selecionada, conforme os dados do token.

   _Caso nenhum documento seja localizado, retornar status-code 404;_

2. Listar os dados conforme o exemplo abaixo.

Header:

> Authorization: Bearer {JWT} //token de usuário externo

Resposta
```JSON
{
  "success": true,
  "data": {
    "SocialAPI": [
      {
        "message_id": "{snowflake-id}",
        "pf_id": "5405255321377019675",
        "oid": "{snowflake-id}",
        "oeid": "{snowflake-id}",
        "title": "Boas vindas!",
        "body": "Olá, seja bem-vindo ao App OnyxERP® ;)",
        "read": false,
        "uupfid": "{snowflake-id}",
        "data_hora": "YYYY-MM-DD HH:mm:ss"
      }
    ]
  }
}
```
> 200 | 404

