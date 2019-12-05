> Método: GET

### Endpoint: /v1/pessoa-fisica/perfil/{pf_id}/

Retorno:

```Javascript
{
  "success": true,
  "data": {
    "SocialAPI": {
      "pf_id": "abcd123",
      "pf_cpf": "00202880184",
      "pf_nome": "Vinícius Alpha Pozzebon Jr",
      "pf_nome_social": "Vinícius Alpha Pozzebon Jr",
      "pf_nascimento": "1983-05-18",
      "pf_filiacao": [
        {
          "pf_filiacao_tipo": "M",
          "pf_filiacao_nome": "Nome da mãe da pessoa"
        },
        {
          "pf_filiacao_tipo": "P",
          "pf_filiacao_nome": "Nome do pai da pessoa"
        }
      ],
      "pf_obito": null,
      "pf_sexo": "hash",
      "pf_est_civil": "hash",
      "pf_escol": "hash",
      "pf_obs": "Observações pertinentes",
      "timestamp": 1504285146,
      "files": {
        "wa9tia": {
          "public": [],
          "private": [
            {
              "id": "4778185000669674218",
              "file_id": "30d550c359d79cb971e3b89ab522eb.png",
              "pf_foto_id": "4778185000669674218",
              "foto_url": "https://storage-alpha2.onyxerp.com.br/30d550c359d79cb971e3b89ab522eb.png",
              "width": null,
              "height": null,
              "coordinate_x": null,
              "coordinate_y": null,
              "rotate": null,
              "bounding_box": {
                "width": 0.308857798576355,
                "left": 0.41083917021751404,
                "height": 0.4076923131942749,
                "top": 0.2884615361690521
              },
              "author": {
                "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
                "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                "nome": "FELIPHE AUGUSTO BUENO",
                "foto_url": null,
                "timestamp": 1516306838
              }
            }
          ]
        }
      }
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