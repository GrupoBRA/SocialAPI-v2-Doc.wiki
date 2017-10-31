# Obtendo a classificação de um documento

### Endpoint: /v1/pessoa-fisica/docs/{pf_id}/{file_id}/

> GET

Retorno:

> Status code: 200|404

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "cnbbg1":{
            "doc_label":"cnbbg1",
            "id":"{id}",
            "pf_nome_social_file_id":"{id}",
            "file_url":"url-image.jpg",
            "width":675,
            "height":325,
            "coordinate_x":90,
            "coordinate_y":120,
            "rotate":90.00,
            "author":{
               "oid":"{oid}",
               "uupfid":"{uupfid}",
               "nome":"Nome do autor",
               "timestamp":123123
            }
         },
         "j8rzfu":{
            "doc_label":"j8rzfu",
            "id":"{id}",
            "pf_nasc_file_id":"{id}",
            "file_url":"url-image.jpg",
            "width":675,
            "height":325,
            "coordinate_x":90,
            "coordinate_y":120,
            "rotate":90.00,
            "author":{
               "oid":"{oid}",
               "uupfid":"{uupfid}",
               "nome":"Nome do autor",
               "timestamp":123123
            }
         }         
      }
   }
}
```

# Definição das hashes via MetaAPI

- doc_class -> [s4ljz9,cnbbg1,me1zbp,kilwf3,cjiy3i,j8rzfu,b1f25k,wa9tia,dhar00,ydog05,uw7l3t,rfgp1s,eoaedt]
- s4ljz9 -> Nome Civil -> [pf_nome_file]
- cnbbg1 -> Nome Social -> [pf_nome_social_file]
- me1zbp -> CPF -> [pf_cpf_file]
- kilwf3 -> Comprovante do Estado Civil -> [pf_est_civil_file]
- cjiy3i -> Comprovante de Escolaridade -> [pf_escol_file]
- j8rzfu -> Certidão de Nascimento -> [pf_nasc_file]
- b1f25k -> Certidão de Óbito -> [pf_obito_file]
- wa9tia -> Foto do Perfil -> [pf_foto]
- dhar00 -> Identidade -> [pf_rg_file]
- ydog05 -> Carteira de Trabalho -> [pf_ctps_file]
- uw7l3t -> Contrato de Trabalho -> [pf_ctps_contr_file]
- rfgp1s -> Comprovante de Residência -> [end_file]
- eoaedt -> Certidão de Tempo de Contribuição -> [pf_ctc_file]
- mw7ejh -> Prova de Vida
- hg7h0v -> PIS/PASEP/NIT
- yfq7bg -> Declaração de União Estável
- b2j5qi -> Título de Eleitor
- eiq3g9 -> Registro Nacional de Estrangeiro
- zmspog -> Carteira Nacional de Habilitação
- sdh4ld -> Registro em Conselho de Classe
- tdlt8z -> Certificado de Reservista
- kneeio -> Termo de Guarda
- d1pnsj -> Termo de Curatela
- btvl1j -> Laudo Médico
- un8jiv -> Comprovante de Dependência Econômica
- wxgu4d -> Outros