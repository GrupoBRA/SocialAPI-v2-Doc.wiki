# Obtendo os integrantes

> GET

### Endpoint: /v1/pessoa-fisica/familia/{pf_id}/

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "data_hora_cache": "2017-10-13 16:57:23",
         "filhos": [
            {
               "pf_id": "{pf_id}",
               "pf_cpf":null,
               "pf_nome":"Nome do filho",     
               "pf_nascimento":"1983-05-18",
               "timestamp":1504285146,
               "files":{
                  "foto":{
                     "public":[
                        {

                        }
                     ],
                     "private":[
                        {

                        }
                     ]
                  }    
               }               
            }
         ],
         "pais": [
            {
            
            }
         ],
         "conjuge": [
            {
          
            }
         ],        
         "companheiro": [
            {
        
            }
         ],          
         "pais": [
            {
          
            }
         ],         
         "netos": [
            {

            }
         ],     
         "irmaos": [
            {

            }
         ],              
      }
   }
}
```

# Vinculando um integrante

> POST

### Endpoint: /v1/pessoa-fisica/familia/inserir/

```Javascript
{
  "pf_id": "{pf_id}",
  "parent_id":"{pf_id}",
  "classificacao": "",
  "sexo": "M",
  "nascimento": "2012-09-10",
  "device": {
    "id": "7df0723b4c86ab59711ea26c66642c47",
    "log": {
      "lat": -7.9839111,
      "lon": -34.8387671
    }
  }
}
```

Retorno:

> Status code: 201

```Javascript
{
   "success":true,
   "data":{
      "SocialAPI":{
         "pf_id":"aabbccdd",
         "timestamp":123456
      }
   }
}
```

# Hashes de meta dados

- ytdld6 -> Filhos
- f4p7xc -> Enteados
- w8tnca -> Cônjuge
- tnarzl -> Companheiro(a)
- orad47 -> Pais
- all2rq -> Netos
- bqcsnt -> Irmãos