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
         "nome_social":{
            "doc_label":"cnbbg1",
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
         }
      }
   }
}
```