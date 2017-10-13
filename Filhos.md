# Obtendo filhos da pessoa física

> GET

### Endpoint: /v1/pessoa-fisica/dependentes/filhos/{pf_id}/

Retorno conforme [este endpoint](https://github.com/BRAConsultoria/SocialAPI-v2-Doc/wiki/Obtendo-o-perfil-de-uma-pessoa-f%C3%ADsica).

# Inserindo um filho

> POST

### Endpoint: /v1/pessoa-fisica/dependentes/filhos/inserir/

```Javascript
{
  "parent_id":"{id}",
  "nome": "Vinicius Pozzebon",
  "cpf": "00202880184",
  "sexo": "M",
  "nascimento": "1983-05-18",
  "device": {
    "id": "7df0723b4c86ab59711ea26c66642c47",
    "log": {
      "lat": -7.9839111,
      "lon": -34.8387671
    }
  }
}
```