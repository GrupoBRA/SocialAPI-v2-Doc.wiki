# Obtendo o registro da consulta na RFB

### GET: /v1/pessoa-fisica/rfb/{pf_id}/

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "cpf":"00202880184",
         "nome":"Vinícius Alpha Pozzebon",
         "data_nascimento":"1983-05-18",
         "data_inscricao":"2000-01-01",
         "ano_obito":"date",
         "msg_obito":"text",
         "cod_sit_cad":"varchar(3)",
         "situacao_rfb":"varchar(15)",
         "data_consulta_rfb":"date",
         "hora_consulta_rfb":"hh:mm:ss",
         "protocolo_rfb":"varchar(20)",
         "digito_verificador":"varchar(2)"
      }
   }
}
```