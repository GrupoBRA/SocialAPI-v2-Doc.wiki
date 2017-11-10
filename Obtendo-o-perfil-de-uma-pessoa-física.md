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
         "timestamp":1504285146
      }
   }
}
```

# Obtendo o perfil sem registrar no "my-cache-results"

### GET: /v1/pessoa-fisica/profile-user/{pf_id}/

Retorno conforme [este endpoint](https://github.com/BRAConsultoria/SocialAPI-v2-Doc/wiki/Obtendo-o-perfil-de-uma-pessoa-f%C3%ADsica#endpoint-v1pessoa-fisicaperfilpf_id).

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