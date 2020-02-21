# Removendo Documentos
Por este endpoint é possível remover RG, PIS/PASEP/NIT, CNH ou TITULO DE ELEITOR de uma pessoa

### Endpoint: /v1/pessoa-fisica/document/{document_nome}/{pf_id}/{document_id}

> DELETE

Retorno:

> Status code: 204

Opções para {documento_nome} são:
 - identidade
 - ppn
 - cnh
 - titulo-eleitor