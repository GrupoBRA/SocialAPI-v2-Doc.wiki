**Modelo de funcionamento**

Estes endpoints consideram que [você já fez o upload](https://github.com/BRAConsultoria/StorageAPI-Doc/wiki/Manipulando-documentos#upload-com-promise) da imagem para StorageAPI e recebeu a chave pública {file_id} que identifica o arquivo de imagem enviado. 

Com a chave pública em mãos, prossiga com as requisições abaixo.

***

# Inserindo uma foto

### Endpoint: /v1/pessoa-fisica/foto/inserir/

> Método: POST

Payload:

```Javascript
{
   "pf_id":"{pf_id}",
   "file_id":"{file_id}"
}
```
# Removendo uma foto

### Endpoint: /v1/pessoa-fisica/foto/{pf_id}/

> Método: DELETE

Payload:

```Javascript
{
   "file_id":"{file_id}"
}
```