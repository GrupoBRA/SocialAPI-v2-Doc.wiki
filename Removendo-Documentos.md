# Removendo Documentos
Por este endpoint é possível remover RG, PIS/PASEP/NIT, CNH ou TITULO DE ELEITOR de uma pessoa

### Endpoint: /v1/pessoa-fisica/documento/{documento_nome}/{documento_id}

> DELETE

Retorno:

> Status code: 204

Opções para {documento_nome} são:
 - identidade
 - ppn
 - cnh
 - titulo-eleitor