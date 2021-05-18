
# Obtendo uma Certidão de Casamento/Nascimento

### GET: /v1/pessoa-fisica/cert/{pf_id}/

```Javascript
{
  "success": true,
  "data": {
    "SocialAPI": {
      "pf_cert_id": "{id}",
      "pf_cert": "123123XX",
      "pf_cert_livro": "",
      "pf_cert_pagina": "",
      "pf_cert_termo": "",
      "pf_cert_tipo": "",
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

# Inserindo uma Certidão de Casamento/Nascimento

### POST: /v1/pessoa-fisica/cert/

Payload:

```Javascript
{
   "pf_id": "",
   "pf_cert": "123123XX",
   "pf_cert_livro": "",
   "pf_cert_pagina": "",
   "pf_cert_termo": "",
   "pf_cert_tipo": "", // N = Nascimento, C = Casamento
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

# Alterando uma Certidão de Casamento/Nascimento

### PUT: /v1/pessoa-fisica/cert/{pf_id}/

Payload:

```Javascript
{
   "pf_cert_id": "{id}",
   "pf_cert": "123123XX",
   "pf_cert_livro": "",
   "pf_cert_pagina": "",
   "pf_cert_termo": "",
   "pf_cert_tipo": "",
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

# Removendo uma Certidão de Casamento/Nascimento

### DEL: /v1/pessoa-fisica/cert/{pf_id}/

Payload:
(empty)

Retorno:
> Status code: 200