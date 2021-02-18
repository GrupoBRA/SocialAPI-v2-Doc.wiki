# Relatório Dinâmico

## Fields para o relatório dinamico
categoria, matricula, data_admissao, matricula_pensionista, lotacao, cargo, cargo_data_ingresso, tipo_beneficio, paridade, data_concessao, portaria, data_publicacao_portaria, tipo_portaria, condicao_atual, data_condicao_atual, ipref_saude, rpps_antigo, numero_previdenciario, sequencial, tipo_vinculo, tipo_plano, poder, tipo_administracao, exposto_agente_nocivo, data_exposto_agente_nocivo, efetivo_magisterio, professor_superior, data_inicio_abono, motivo_desligamento, data_desligamento, instituidor, nome, cpf, nome_social, nascimento, idade, data_obito, sexo, estado_civil, data_casamento_uniao, pne, tipo_pne, pne_grau, pne_data, naturalidade, nacionalidade, etnia, escolaridade, nome_pai, nome_mae, telefone_fixo, telefone_celular, telefone_classificacao, telefone_obs, email, email_tipo, endereco_rua, endereco_numero, endereco_complemento, endereco_cep, endereco_bairro, endereco_cidade, endereco_uf, endereco_classificao, endereco_obs, rg_numero, rg_emissao, rg_emissor, rg_uf, titulo_numero, titulo_secao, titulo_zona, titulo_emissao, titulo_localidade, cnh_numero, cnh_validade, cnh_primeira_hab, cnh_categoria, cnh_obs, cnh_emissao, cnh_localidade, ppn_numero, ppn_emissao, reservista, reservista_emissao, curso_nome, curso_tipo, curso_situacao, curso_conclusao, certidao_tipo, certidao_numero, certidao_livro, certidao_pagina, carteira_nome, carteira_numero, carteira_emissao, carteira_validade, ctps, ctps_contratos, ctc, ctc_contratos, observacao_1, observacao_2, dependentes, tutela

## Filters para o relatorio dinamico
 - Lista (As opções dos [campos que são Lista](https://github.com/GrupoBRA/SocialAPI-v2-Doc/wiki/Relatorio-fields-e-filtros/_edit#op%C3%A7%C3%B5es-do-tipo-lista-para-filtro-no-relat%C3%B3rio-din%C3%A2mico))
   - categoria, lotacao, cargo, tipo_beneficio, tipo_portaria, condicao_atual, tipo_vinculo, tipo_plano, poder, tipo_administracao, motivo_desligamento, sexo, estado_civil, tipo_pne, pne_grau, naturalidade, nacionalidade, etnia, escolaridade, telefone_classificacao, email_tipo, endereco_uf, endereco_classificacao, rg_emissor, rg_uf, cnh_categoria, cnh_localidade, titulo_localidade, curso_tipo, curso_situacao, certidao_tipo, carteira_nome, ctps_uf, ctc_contratos_iniciativa, ctc_contratos_regime
 - Data exata ou intervalo
   - data_admissao, cargo_data_ingresso, data_concessao, data_publicacao_portaria, data_condicao_atual, data_exposto_agente_nocivo, data_inicio_abono, data_desligamento, data_nascimento, data_obito, data_casamento_uniao, pne_data, rg_emissao, titulo_emissao, cnh_validade, cnh_primeira_hab, cnh_emissao, ppn_emissao, reservista_emissao, carteira_emissao, carteira_validade, ctps_data_emissao, ctps_contrato_data_inicio, ctps_contrato_data_fim, ctc_data_emissao, ctc_contrato_inicio, ctc_contrato_fim, data_inicio_dependencia, data_fim_dependencia
 - Texto exato ou similar
   - matricula, matricula_pensionista, portaria, rpps_antigo, sequencial, nome, cpf, nome_social, nome_pai, nome_mae, telefone_fixo, telefone_celular, telefone_obs, email, endereco_rua, endereco_numero, endereco_complemento, endereco_cep, endereco_bairro, endereco_cidade, endereco_obs, rg_numero, titulo_numero, titulo_secao, titulo_zona, cnh_numero, cnh_obs, ppn_numero, reservista, curso_nome, certidao_numero, certidao_livro, certidao_pagina, carteira_numero, ctps_numero, ctps_serie, ctps_contrato_cnpj, ctc_numero, ctc, ctc_emitente, ctc_cnpj, ctc_contrato_cnpj, ctc_contrato_cargo, ctc_contrato_empregador, observacao_1, observao_2, dependente_observacao
 - Numero exato, maior ou menor
   - numero_previdenciario, idade, curso_conclusao, ctps_total_dias, ctc_dias_rpps, ctc_dias_rgps, ctc_dias_publicos, ctc_dias_privados, ctc_contrato_dias_liquidos, ctc_contrato_dias_descontar, idade_dependente
 - Boolean
   - paridade, ipref_saude, exposto_agente_nocivo, efetivo_magisterio, professor_superior, instituidor, pne, ctc_contrato_sem_contribuicao, ctc_contrato_cargo_especial, dependente_irrf, dependente_previdenciario

### Exemplo de filtro
```Javascript 
{
    "filters": [
        {
            "categoria": {"value": [1, 2, 3], "type": "lista"}  // lista - multiplas opçôes
        },
        {
            "data_admissao": {"value": {"inicio": "2020-01-01", "fim": "2020-01-01"}, "type": "data_exata"}  // data exata
        },
        {
            "cargo_data_ingresso": {"value": {"inicio": "2020-01-01", "fim": "2021-01-01"}, "type": "data_intervalo"}  // data intervalo
        },
        {
            "matricula": {"value": "12356", "type": "texto_exato"}  // texto exato
        },
        {
            "nome": {"value": "andre", "type": "texto_similar"}  // texto similar
        },
        {
            "idade": {"value": 21, "type": "numero_exato"}  // numero exato
        },
        {
            "ctps_total_dias": {"value": 100, "type": "numero_maior"}  // numero maior
        },
        {
            "curso_conclusao": {"value": 2022, "type": "numero_menor"}  // numero menor
        },
        {
            "paridade": {"value": true, "type": "boolean"}  // boolean
        }
    ]
}
```

## Opções do tipo lista para filtro no relatório dinâmico
Com esse tipo de filtro é possivel escolher mais de uma opção

#### Categoria
 - 1 -> Efetivo
 - 2 -> Inativo
 - 3 -> Instituidor
 - 4 -> Desligado
 - 5 -> Estável
 - 6 -> Cargo em Comissão
 - 7 -> Contrato Temporário
 - 8 -> Auxílio-Doença
 - 9 -> Auxílio-Reclusão
 - 10 -> Auxílio-Maternidade
 - 11 -> Eletivo
 - 33 -> Pensionista

#### lotacao
 Deve ser informado os ids das lotações

#### cargo
 Deve ser informado os ids dos cargos

#### tipo_beneficio
 - compulsoria
 - invalidez
 - invalidez70
 - idade
 - idade_tempo
 - art2
 - art3
 - art6
 - pensao
 - auxilio_maternidade
 - auxilio_doenca
 - auxilio_reclusao

#### tipo_portaria
 - ingresso
 - concessao

#### condicao_atual
 - F -> Falecido
 - S -> Suspenso
 - E -> Exonerado
 - D -> Desligado
 - P -> PDF

#### tipo_vinculo
 - C -> Civil
 - M -> Militar

#### tipo_plano
 - C -> Capitalizado
 - F -> Financeiro
 - T -> Tesouro

#### poder
 - E -> Executivo
 - L -> Legislativo
 - J -> Judiciario
 - MP -> Ministerio Publico
 - TC -> Tribunal de contas

#### tipo_administracao
 - D -> Direta
 - I -> Indireta
 - DP -> Defensoria Publica

#### motivo_desligamento
 - F -> Falecimento
 - P -> Processo
 - S -> Solicitação do servidor
 - E -> Extinção de pensão

#### sexo
 - M -> masculino
 - F -> feminino
 - O -> Outro

#### estado_civil
 - sy77y6 -> Solteiro
 - t5f9wm -> Casado
 - o0mmah -> Separado
 - z46swh -> Divorciado
 - krcd3f -> União estável
 - apxjjr -> Viúvo
 - jc7cpy -> Outro

#### tipo_pne
 - j3viga -> Física
 - kyzcq0 -> Auditiva
 - cziqcb -> Visual
 - oyultc -> Intelectual
 - k48ibz -> Múltipla
 - i9s723 -> Reabilitado
 - zjlz1t -> Outra

#### pne_grau
 - PCD_LEVE -> leve
 - PCD_MODERADA -> moderada
 - PCD_GRAVE -> grave

#### naturalidade
 Deve ser informado os ids das cidades a serem pesquisadas

#### nacionalidade
 Deve ser informado os ids dos paises a serem pesquisados

#### etnia
 - pomf97 -> Branca
 - hjgun2 -> Preta
 - wfp3ug -> Parda
 - qvo1qv -> Amarela
 - uzviwp -> Indígena
 - zhpq9e -> Outra

#### escolaridade
 - wgp8jw -> Analfabeto
 - kqark5 -> Alfabetizado sem cursos regulares
 - n2nskn -> Fundamental incompleto
 - rigpry -> Fundamental completo
 - sv5r91 -> Médio incompleto
 - 1ewexp -> Médio completo
 - nmslv6 -> Superior incompleto
 - c8mosq -> Superior completo
 - mecjri -> Pós-graduação
 - nhgm9q -> Especialização
 - qaiha8 -> Mestrado
 - t0bnoy -> Doutorado
 - nlari2 -> Outro

#### telefone_classificacao
 - R -> Residencial
 - C -> Celular
 - CO -> Comercial
 - RC -> Recado
 - RA -> Ramal

#### email_tipo
 - P -> Particular
 - I -> Institucional

#### endereco_uf
 Deve ser informado uma ou mais das 27 siglas dos estados

#### endereco_cidade
 Pode ser informado os nomes das cidades pesquisando na ufcidade-api

#### endereco_classificacao
 - R -> Residencial
 - C -> Comercial
 - CR -> Correspondência
 - RC -> Recado
 - T -> Temporário

#### rg_emissor
 - SSP -> Secretaria de Segurança Pública
 - SDS -> Secretaria de Desenvolvimento Social
 - CRA -> Conselho Regional de Administração
 - CRAS -> Conselho Regional de Assistência Social
 - CRB -> Conselho Regional de Biblioteconomia
 - CRC -> Conselho Regional de Contabilidade
 - CRECI -> Conselho Regional de Corretores de Imóveis
 - CORECON -> Conselho Regional de Economia
 - COREN -> Conselho Regional de Enfermagem
 - CREA -> Conselho Regional de Engenharia, Arquitetura e Agronomia
 - CONRE -> Conselho Regional de Estatística
 - CRF -> Conselho Regional de Farmácia
 - CREFITO -> Conselho Regional de Fisioterapia e Terapia Ocupacional
 - CRM -> Conselho Regional de Medicina
 - CRMV -> Conselho Regional de Medicina Veterinária
 - CRN -> Conselho Regional de Nutrição
 - CRO -> Conselho Regional de Odontologia
 - CONRERP -> Conselho Regional de Profissionais de Relações Públicas
 - CRP -> Conselho Regional de Psicologia
 - CRQ -> Conselho Regional de Química
 - CORE -> Conselho Regional de Representantes Comerciais
 - CRBIO -> Conselho Regional de Biologia
 - CRFA -> Conselho Regional de Fonoaudiologia
 - CORESS -> Conselho Regional de Serviço Social
 - CRTR -> Conselho Regional de Técnicos em Radiologia
 - IBA -> Instituto Brasileiro de Atuários
 - OAB -> Ordem dos Advogados do Brasil
 - OMBCRE -> Ordem dos Músicos do Brasil
 - MINAERO -> Ministério da Aeronáutica
 - MINEXE -> Ministério do Exército
 - MINMAR -> Ministério da Marinha
 - POLFED -> Polícia Federal
 - POLMIL -> Polícia Militar
 - DPMAF -> Delegacia de Polícia Marítima, Aérea e de Fronteira
 - DETRAN -> Departamento de Transito
 - CBM -> Corpo de Bombeiros

#### rg_uf
 Deve ser informado uma ou mais das 27 siglas dos estados

#### cnh_categoria
 - cnh_a -> A
 - cnh_b -> B
 - cnh_ab -> AB
 - cnh_c -> C
 - cnh_d -> D
 - cnh_e -> E

#### cnh_localidade
 Deve ser informado os ids das cidades a serem pesquisadas

#### curso_tipo
 - Graduação -> G
 - Pós-Graduação/Especialização -> PG
 - Mestrado -> M
 - Doutorado -> D
 - Pós-Doutorado -> PD

#### curso_situacao
 - C -> Concluído 
 - CS -> Cursando
 - A -> Abandonado

#### certidao_tipo
 - N -> Nascimento
 - C -> Casamento

#### carteira_nome
 - CFA -> Conselho Federal de Administra\u00e7\u00e3o
 - CRA -> Conselho Regional de Administra\u00e7\u00e3o
 - OAB -> Ordem dos Advogados do Brasil Nacional
 - OAB -> Ordem dos Advogados do Brasil Seccional
 - CAU -> Conselho de Arquitetura e Urbanismo do Brasil
 - CFESS -> Conselho Federal de Servi\u00e7o Social
 - CRESS -> Conselho Regional de Servi\u00e7o Social
 - CFB -> Conselho Federal de Biblioteconomia
 - CRB -> Conselho Regional de Biblioteconomia
 - CFBIO -> Conselho Federal de Biologia
 - CRBIO -> Conselho Regional de Biologia
 - CFBM -> Conselho Federal de Biomedicina
 - CRBM -> Conselho Regional de Biomedicina
 - CFC -> Conselho Federal de Contabilidade
 - CRC -> Conselho Regional de Contabilidade
 - COFECI -> Conselho Federal de Corretores de Im\u00f3veis
 - CRECI -> Conselho Regional de Corretores de Im\u00f3veis
 - COFECON -> Conselho Federal de Economia
 - CORECON -> Conselho Regional de Economia
 - CONFEF -> Conselho Federal de Educa\u00e7\u00e3o F\u00edsica
 - CREF -> Conselho Regional de Educa\u00e7\u00e3o F\u00edsica
 - COFEN -> Conselho Federal de Enfermagem
 - COREN -> Conselho Regional de Enfermagem
 - CONFEA -> Conselho Federal de Engenharia e Agronomia
 - CREA -> Conselho Regional de Engenharia e Agronomia
 - CONFE -> Conselho Federal de Estat\u00edstica
 - CONRE -> Conselho Regional de Estat\u00edstica
 - CFF -> Conselho Federal de Farm\u00e1cia
 - CRF -> Conselho Regional de Farm\u00e1cia
 - COFFITO -> Conselho Federal de Fisioterapia e Terapia Ocupacional
 - CREFITO -> Conselho Regional de Fisioterapia e Terapia Ocupacional
 - CFFa -> Conselho Federal de Fonoaudiologia
 - CREFONO -> Conselho Regional de Fonoaudiologia
 - CFM -> Conselho Federal de Medicina
 - CRM -> Conselho Regional de Medicina
 - CFMV -> Conselho Federal de Medicina Veterin\u00e1ria
 - CRMV -> Conselho Regional de Medicina Veterin\u00e1ria
 - COFEM -> Conselho Federal de Museologia
 - COREM -> Conselho Regional de Museologia
 - OMB -> Ordem dos M\u00fasicos do Brasil
 - CFN -> Conselho Federal de Nutri\u00e7\u00e3o
 - CRN -> Conselho Regional de Nutri\u00e7\u00e3o
 - CFO -> Conselho Federal de Odontologia
 - CRO -> Conselho Regional de Odontologia
 - CFP -> Conselho Federal de Psicologia do Brasil
 - CRP -> Conselho Regional de Psicologia do Brasil
 - CFQ -> Conselho Federal de Qu\u00edmica
 - CRQ -> Conselho Regional de Qu\u00edmica
 - CONFERP -> Conselho Federal de Rela\u00e7\u00f5es-p\u00fablicas
 - CONFERE -> Conselho Federal dos Representantes Comerciais
 - CORE -> Conselho Regional dos Representantes Comerciais
 - CONTER -> Conselho Nacional de T\u00e9cnicos em Radiologia
 - CRTR -> Conselho Regional de T\u00e9cnicos em Radiologia
 - CFT -> Conselho Federal dos T\u00e9cnicos Industriais
 - CRT -> Conselho Regional dos T\u00e9cnicos Industriais

#### ctps_uf
 Deve ser informado uma ou mais das 27 siglas dos estados

#### ctc_contratos_iniciativa
 - P -> publica
 - V -> privada

#### ctc_contratos_nulo_motivo
 - F -> Faltas
 - L -> Licenças
 - LS -> Licença sem vencimentos
 - S -> Suspensões
 - D -> Disponibilidade
 - O -> Outros

#### ctc_contratos_regime
 - RPPS
 - RGPS