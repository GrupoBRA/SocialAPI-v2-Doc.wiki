
# Obtendo a Carteira do Conselho de Classe

### GET: /v1/pessoa-fisica/cart-class/{pf_id}/

```Javascript
{
  "success": true,
  "data": {
    "SocialAPI": {
      "pf_cart_class_id": "{id}",
      "pf_cart_class_tipo": "CRM",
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

# HASHES

## conselho
- CFA -> Conselho Federal de Administra\u00e7\u00e3o
- CRA -> Conselho Regional de Administra\u00e7\u00e3o
- OAB -> Ordem dos Advogados do Brasil Nacional
- OAB -> Ordem dos Advogados do Brasil Seccional
- CAU -> Conselho de Arquitetura e Urbanismo do Brasil
- CFESS -> Conselho Federal de Servi\u00e7o Social
- CRESS -> Conselho Regional de Servi\u00e7o Social
- CFB -> Conselho Federal de Biblioteconomia
- CRB -> Conselho Regional de Biblioteconomia
- CFBIO -> Conselho Federal de Biologia
- CRBIO -> Conselho Regional de Biologia
- CFBM -> Conselho Federal de Biomedicina
- CRBM -> Conselho Regional de Biomedicina
- CFC -> Conselho Federal de Contabilidade
- CRC -> Conselho Regional de Contabilidade
- COFECI -> Conselho Federal de Corretores de Im\u00f3veis
- CRECI -> Conselho Regional de Corretores de Im\u00f3veis
- COFECON -> Conselho Federal de Economia
- CORECON -> Conselho Regional de Economia
- CONFEF -> Conselho Federal de Educa\u00e7\u00e3o F\u00edsica
- CREF -> Conselho Regional de Educa\u00e7\u00e3o F\u00edsica
- COFEN -> Conselho Federal de Enfermagem
- COREN -> Conselho Regional de Enfermagem
- CONFEA -> Conselho Federal de Engenharia e Agronomia
- CREA -> Conselho Regional de Engenharia e Agronomia
- CONFE -> Conselho Federal de Estat\u00edstica
- CONRE -> Conselho Regional de Estat\u00edstica
- CFF -> Conselho Federal de Farm\u00e1cia
- CRF -> Conselho Regional de Farm\u00e1cia
- COFFITO -> Conselho Federal de Fisioterapia e Terapia Ocupacional
- CREFITO -> Conselho Regional de Fisioterapia e Terapia Ocupacional
- CFFa -> Conselho Federal de Fonoaudiologia
- CREFONO -> Conselho Regional de Fonoaudiologia
- CFM -> Conselho Federal de Medicina
- CRM -> Conselho Regional de Medicina
- CFMV -> Conselho Federal de Medicina Veterin\u00e1ria
- CRMV -> Conselho Regional de Medicina Veterin\u00e1ria
- COFEM -> Conselho Federal de Museologia
- COREM -> Conselho Regional de Museologia
- OMB -> Ordem dos M\u00fasicos do Brasil
- CFN -> Conselho Federal de Nutri\u00e7\u00e3o
- CRN -> Conselho Regional de Nutri\u00e7\u00e3o
- CFO -> Conselho Federal de Odontologia
- CRO -> Conselho Regional de Odontologia
- CFP -> Conselho Federal de Psicologia do Brasil
- CRP -> Conselho Regional de Psicologia do Brasil
- CFQ -> Conselho Federal de Qu\u00edmica
- CRQ -> Conselho Regional de Qu\u00edmica
- CONFERP -> Conselho Federal de Rela\u00e7\u00f5es-p\u00fablicas
- CONFERE -> Conselho Federal dos Representantes Comerciais
- CORE -> Conselho Regional dos Representantes Comerciais
- CONTER -> Conselho Nacional de T\u00e9cnicos em Radiologia
- CRTR -> Conselho Regional de T\u00e9cnicos em Radiologia
- CFT -> Conselho Federal dos T\u00e9cnicos Industriais
- CRT -> Conselho Regional dos T\u00e9cnicos Industriais
