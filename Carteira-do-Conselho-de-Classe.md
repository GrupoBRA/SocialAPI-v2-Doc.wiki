
# Obtendo a Carteira do Conselho de Classe

### GET: /v1/pessoa-fisica/cart-class/{pf_id}/

```Javascript
{
  "success": true,
  "data": {
    "SocialAPI": {
      "pf_cart_class_id": "{id}",
      "pf_cart_class_tipo": "CRM",
      "pf_cert": "123123XX",
      "pf_cart_class": "",
      "pf_cart_class_emissao": "2020-01-01",
      "pf_cart_class_validade": "2025-01-01",
      "author": {
        "oid": "{oid}",
        "uupfid": "{uupfid}",
        "nome": "Nome do autor",
        "data_hora": "%Y-%m-%d %H:%M:%S"
      }
    }
  }
}
```

# Inserindo a carteira do conselho de classe

### POST: /v1/pessoa-fisica/cart-class/

Payload:

```Javascript
{
   "pf_id": "",
   "pf_cart_class_tipo": "CRM",
   "pf_cart": "123123XX",
   "pf_cart_class": "",
   "pf_cart_class_emissao": "2020-01-01",
   "pf_cart_class_validade": "2025-01-01",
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

> Status code: 201

# Alterando a Carteira do Conselho de Classe

### PUT: /v1/pessoa-fisica/cart-class/{pf_id}/

Payload:

```Javascript
{
   "pf_cart_class_id": "{id}",
   "pf_cart_class_tipo": "CRM",
   "pf_cert": "123123XX",
   "pf_cart_class": "",
   "pf_cart_class_emissao": "2020-01-01",
   "pf_cart_class_validade": "2025-01-01",
   "device": {
      "id":"7df0723b4c86ab59711ea26c66642c47",
      "log": {
         "lat":"-7.9839111",
         "lon":"-34.8387671"
      }
   }
}
```

Retorno:

> Status code: 200

# Removendo a carteira do Conselho de Classe

### DEL: /v1/pessoa-fisica/cart-class/{pf_id}/

Payload:
(empty)

Retorno:
> Status code: 200