> Método: GET

### Endpoint: /v1/pessoa-fisica/perfil/{pf_id}/

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "pf_id":"abcd123",
         "pf_cpf":"00202880184",
         "pf_nome":"Vinícius Alpha Pozzebon Jr",
         "pf_nome_social":"Vinícius Alpha Pozzebon Jr",
         "pf_nascimento":"1983-05-18",
         "pf_obito":null,
         "pf_sexo":"hash",
         "pf_est_civil":"hash",
         "pf_escol":"hash",
         "timestamp":1504285146,
         "files":{
            "wa9tia":{
               "public":[
                  {
                     "id":"{pf_foto_id}",
                     "pf_foto_id":"{pf_foto_id}",
                     "foto_url":"url-foto.jpg",
                     "width":675,
                     "height":325,
                     "coordinate_x":90,
                     "coordinate_y":120,
                     "rotate":90.00,
                     "author":{
                        "oid":"{oid}",
                        "uupfid":"{uupfid}",
                        "nome":"Vinicius Pozzebon",
                        "timestamp":"{data_hora}"
                     }
                  }
               ],
               "private":[
                  {
                     "id":"{pf_foto_id}",
                     "pf_foto_id":"{pf_foto_id}",
                     "foto_url":"url-foto.jpg",
                     "width":675,
                     "height":325,
                     "coordinate_x":90,
                     "coordinate_y":120,
                     "rotate":90.00,
                     "author":{
                        "oid":"{oid}",
                        "uupfid":"{uupfid}",
                        "nome":"Vinicius Pozzebon",
                        "timestamp":123123123
                     }
                  }
               ]
            },
            "cnbbg1":[
               {

               }
            ],
            "j8rzfu":[
               {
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
            ],
            "b1f25k":[
               {

               }
            ],
            "kilwf3":[
               {

               }
            ],
            "cjiy3i":[
               {

               }
            ]
         }
      }
   }
}
```

_As hashes da posição "files" estão disponíveis [nesta página](https://github.com/BRAConsultoria/SocialAPI-v2-Doc/wiki/Classifica%C3%A7%C3%A3o-de-documentos-digitalizados#defini%C3%A7%C3%A3o-das-hashes-via-metaapi)._

# Hashes

### Sexo

* Opções da select -> eynm8d
* Masculino -> m6rj36
* Feminino -> f6rj36
* Outro -> ud5xhh

### Escolaridade

* Opções da select -> h8z10p
* Analfabeto -> wgp8jw
* Ensino primário -> kqark5

### Estado civil

* Opções da select -> k10lj5
* Solteiro -> sy77y6
* Casado -> t5f9wm

***

Issue de referência: https://github.com/BRAConsultoria/SocialAPI-v2/issues/3