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
- s4ljz9 -> [pf_nome_file]
- cnbbg1 -> [pf_nome_social_file]
- me1zbp -> [pf_cpf_file]
- kilwf3 -> [pf_est_civil_file]
- cjiy3i -> [pf_escol_file]
- j8rzfu -> [pf_nasc_file]
- b1f25k -> [pf_obito_file]
- wa9tia -> [pf_foto]
- dhar00 -> [pf_rg_file]
- ydog05 -> [pf_ctps_file]
- uw7l3t -> [pf_ctps_contr_file]
- rfgp1s -> [end_file]
- eoaedt -> [pf_ctc_file]