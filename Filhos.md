# Obtendo filhos da pessoa física

> GET

### Endpoint: /v1/pessoa-fisica/dependentes/filhos/{pf_id}/

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "data_hora_cache":"2017-10-13 11:32:43",
         "pf_id":"{id}",
         "pf_cpf":"99999999999",
         "pf_nome":"João Pedro Pozzebon",
         "pf_nome_social":null,
         "pf_nascimento":"2012-09-10",
         "pf_obito":null,
         "pf_sexo":"hash",
         "pf_est_civil":"hash",
         "pf_escol":"hash",
         "timestamp":1504285146,
         "files":{
            "foto":{
               "public":[
                  {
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
            "nome_social":[
               {

               }
            ],
            "nascimento":[
               {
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
            "obito":[
               {

               }
            ],
            "est_civil":[
               {

               }
            ],
            "escol":[
               {

               }
            ]
         }
      }
   }
}
```