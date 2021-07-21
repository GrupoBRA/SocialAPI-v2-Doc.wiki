# Obtendo as redes sociais de uma pessoa física

### Endpoint: /v1/pessoa-fisica/redes-sociais/{pf_id}/

> GET

Retorno:

```Javascript
{
  "success": true,
  "data": {
    "SocialAPI": [
      {
        "rede_social_id": "{snowflake-id}",
        "rede_social_tipo": "{facebook|instagram|reddit|others}",
        "rede_social_endereco": "feliphebueno",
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

# Inserindo um endereço de Rede Social

### Endpoint: /v1/pessoa-fisica/rede-social/

> POST

Payload:

```Javascript
{
  "pf_id": "{id}",
  "rede_social_tipo": "twitter",
  "rede_social_endereco" :"feliphebueno"
}
```

Retorno:

Status codes:
> 201 | 404 | 405 | 409

# Removendo um endereço de Rede Social

### Endpoint: /v1/pessoa-fisica/rede-social/{pf_id}/{rede_social_id}/

> DELETE

Payload:

(Empty)

Retorno:

Status-codes: 
> 204 | 404 | 405

