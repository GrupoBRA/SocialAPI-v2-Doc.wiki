# Obtendo dados sociais de uma massa de pessoas

> POST

### Endpoint: /v1/pessoa-fisica/exchange/
Input: 
```Javascript
{
  "pf_ids": [
    "id1",
    "id2"
  ],
  "options": [
    "nome",
    "cpf",
    "nome_social",
    "sexo",
    "nascimento",
    "filiacao",
    "obito",
    "estado_civil",
    "escolaridade",
    "bio",
    "telefones",
    "emails",
    "enderecos",
    "foto_url",
    "familia",
    "document_count",
    "document_data",
    {
      "document_info": [
        "all"
      ]
    },
    {
      "documentos": [
        "cpf",
        "rg",
        "cnh",
        "titulo_eleitor",
        "ppn",
        "ctc",
        "ctps"
      ]
    }
  ]
}
```

Retorno: 

```Javascript
{
    "success": true,
    "data": {
        "SocialAPI": [
            {
                "pf_id": "e95b6c032f7af21dc24d3e1f60a810",
                "nome": "Feliphe Augusto Bueno",
                "cpf": "02401627146",
                "foto_url": null,
                "nome_social": "Mago",
                "nascimento": "1991-02-05",
                "obito": "2142-12-01",
                "sexo": "m6rj36",
                "estado_civil": "krcd3f",
                "escolaridade": "t0bnoy",
                "filiacao": [
                  {
                    "pf_filiacao_tipo": "M",
                    "pf_filiacao_nome": "Nome da mãe da pessoa"
                  },
                  {
                    "pf_filiacao_tipo": "P",
                    "pf_filiacao_nome": "Nome do pai da pessoa"
                  }
                ],
                "bio": {
                    "pne": "i9s723",
                    "pne_data":"2020-01-01",
                    "pne_grau":"PCD_*",
                    "raca_cor": "uzviwp",
                    "nat": 4349,
                    "nac": 35
                },
                "familia": {
                    "ytdld6": [
                        {
                            "id": "9011cc3ecef4989e2f6391ad9dfb67",
                            "cpf": "06095497400",
                            "nome": "TULIO DE PADUA VIEIRA DA SILVA",
                            "nome_social": null,
                            "nascimento": "1987-01-01",
                            "obito": null,
                            "sexo": "m6rj36",
                            "est_civil": null,
                            "escol": "kqark5",
                            "bio": {
                                "pne": "i9s723",
                                "raca_cor": "uzviwp",
                                "nat": 4349,
                                "nac": 35
                            },
                            "files": {
                                "wa9tia": {
                                    "public": [],
                                    "private": []
                                }
                            }
                        },
                        {
                            "id": "5245b1bf29d999b62ec9f0361aa710",
                            "cpf": null,
                            "nome": "Feliphe \"Retaliador\" Bueno",
                            "nome_social": null,
                            "nascimento": "1991-02-05",
                            "obito": null,
                            "sexo": "M",
                            "est_civil": null,
                            "escol": null,
                            "files": {
                                "wa9tia": {
                                    "public": [],
                                    "private": []
                                }
                            }
                        },
                        {
                            "id": "cff72b27f923b9272cc38277ba744d",
                            "cpf": "68284298422",
                            "nome": "Túlio de Pádua",
                            "nome_social": "Túlio de Pádua 3",
                            "nascimento": "2099-01-01",
                            "obito": null,
                            "sexo": "m6rj36",
                            "est_civil": "krcd3f",
                            "escol": "kqark5",
                            "files": {
                                "wa9tia": {
                                    "public": [],
                                    "private": []
                                }
                            }
                        }
                    ],
                    "f4p7xc": [
                        {
                            "id": "2a259ec7c1ab8a7dea0efa82029e78",
                            "cpf": "03626226123",
                            "nome": "Ane Carolina Leite",
                            "nome_social": "Chicão",
                            "nascimento": "1992-02-04",
                            "obito": "1990-01-01",
                            "sexo": "f6rj36",
                            "est_civil": "krcd3f",
                            "escol": "c8mosq",
                            "files": {
                                "wa9tia": {
                                    "public": [],
                                    "private": []
                                }
                            }
                        }
                    ],
                    "w8tnca": [
                        {
                            "id": "b5874e54e81f338fc64c565f318a4c",
                            "cpf": null,
                            "nome": "TESTE 05555",
                            "nome_social": null,
                            "nascimento": "1111-11-11",
                            "obito": null,
                            "sexo": "m6rj36",
                            "est_civil": null,
                            "escol": null,
                            "files": {
                                "wa9tia": {
                                    "public": [],
                                    "private": []
                                }
                            }
                        }
                    ],
                    "tnarzl": [
                        {
                            "id": "dca6749ce3987d5df4fa9485ac462d",
                            "cpf": null,
                            "nome": "TESTE 0001",
                            "nome_social": null,
                            "nascimento": "1111-11-11",
                            "obito": null,
                            "sexo": "m6rj36",
                            "est_civil": null,
                            "escol": null,
                            "files": {
                                "wa9tia": {
                                    "public": [],
                                    "private": []
                                }
                            }
                        },
                        {
                            "id": "cff72b27f923b9272cc38277ba744d",
                            "cpf": "68284298422",
                            "nome": "Túlio de Pádua",
                            "nome_social": "Túlio de Pádua 3",
                            "nascimento": "2099-01-01",
                            "obito": null,
                            "sexo": "m6rj36",
                            "est_civil": "krcd3f",
                            "escol": "kqark5",
                            "files": {
                                "wa9tia": {
                                    "public": [],
                                    "private": []
                                }
                            }
                        }
                    ],
                    "orad47": [
                        {
                            "id": "c5d33e9010e8f94d2b5c44b88ebe9d",
                            "cpf": "02357593415",
                            "nome": "ADERITO HILTON DO NASCIMENTO",
                            "nome_social": null,
                            "nascimento": "1945-12-15",
                            "obito": null,
                            "sexo": "m6rj36",
                            "est_civil": null,
                            "escol": null,
                            "files": {
                                "wa9tia": {
                                    "public": [],
                                    "private": []
                                }
                            }
                        },
                        {
                            "id": "cff72b27f923b9272cc38277ba744d",
                            "cpf": "68284298422",
                            "nome": "Túlio de Pádua",
                            "nome_social": "Túlio de Pádua 3",
                            "nascimento": "2099-01-01",
                            "obito": null,
                            "sexo": "m6rj36",
                            "est_civil": "krcd3f",
                            "escol": "kqark5",
                            "files": {
                                "wa9tia": {
                                    "public": [],
                                    "private": []
                                }
                            }
                        }
                    ],
                    "all2rq": [
                        {
                            "id": "c1817ed4cf687140f10f49938227cd",
                            "cpf": "19834357915",
                            "nome": "Arnaldo João Pozzebon",
                            "nome_social": null,
                            "nascimento": "1992-02-04",
                            "obito": null,
                            "sexo": "M",
                            "est_civil": "t5f9wm",
                            "escol": "wgp8jw",
                            "files": {
                                "wa9tia": {
                                    "public": [],
                                    "private": []
                                }
                            }
                        }
                    ],
                    "bqcsnt": [
                        {
                            "id": "a0016814e06593a523b91a2f2cc704",
                            "cpf": null,
                            "nome": "Jim Carrey",
                            "nome_social": null,
                            "nascimento": "1991-02-05",
                            "obito": null,
                            "sexo": "m6rj36",
                            "est_civil": "z46swh",
                            "escol": "kqark5",
                            "files": {
                                "wa9tia": {
                                    "public": [],
                                    "private": []
                                }
                            }
                        }
                    ],
                    "yfu1yn": []
                },
                "document_count": 25,
                "telefones": [
                    {
                        "tipo": "F",
                        "dddi": 55,
                        "ddd": 32,
                        "prefixo": "2222",
                        "sufixo": "2222",
                        "verif_sms": 0,
                        "verif_manual": 0,
                        "tel_class": "C",
                        "tel_obs": "ligar pela manhã"
                    },
                    {
                        "tipo": "M",
                        "dddi": 55,
                        "ddd": 32,
                        "prefixo": "42342",
                        "sufixo": "3423",
                        "verif_sms": 0,
                        "verif_manual": 0
                    },
                    {
                        "tipo": "M",
                        "dddi": 55,
                        "ddd": 14,
                        "prefixo": "12421",
                        "sufixo": "4214",
                        "verif_sms": 0,
                        "verif_manual": 0
                    }
                ],
                "emails": [
                    {
                        "email": "erwerwe@SDFSD.SDF",
                        "verif": 0,
                        "email_class": "P"
                    },
                    {
                        "email": "fdfgdfgdf@sdsdf.ds",
                        "verif": 0,
                        "email_class": "P"
                    },
                    {
                        "email": "asdsa@asdsa.sad",
                        "verif": 0,
                        "email_class": "P"
                    }
                ],
                "enderecos": [
                    {
                        "cep": "78050198",
                        "tipo_logradouro": "RUA",
                        "logradouro": "1º de Maio",
                        "numero": "199",
                        "complemento": "CASA",
                        "bairro_cod": 6505,
                        "cidade_cod": 4347,
                        "end_class": "C",
                        "end_obs": "A casa de mãe"
                    },
                    {
                        "cep": "53040125",
                        "tipo_logradouro": "RUA",
                        "logradouro": "Governador Carlos de Lima Cavalcante",
                        "numero": "35",
                        "complemento": "Meu complemento",
                        "bairro_cod": 7239,
                        "cidade_cod": 5362
                    }
                ],
                "document_data": [
                    {
                        "file_id": "30d550c359d79cb971e3b89ab522eb.png",
                        "table_name": "pf_foto",
                        "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                        "data_hora": "2018-01-18 20:20:39"
                    },
                    {
                        "file_id": "5892f0fac6098ba56d00c6cacde602.png",
                        "table_name": "pf_nome_social_file",
                        "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                        "data_hora": "2018-01-18 20:46:44"
                    },
                    {
                        "file_id": "30d550c359d79cb971e3b89ab522eb.png",
                        "table_name": "pf_nome_social_file",
                        "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                        "data_hora": "2018-01-18 20:47:33"
                    },
                    {
                        "file_id": "5892f0fac6098ba56d00c6cacde602.png",
                        "table_name": "pf_ctc_file",
                        "uupfid": "aaabbbccc",
                        "data_hora": "2018-01-23 19:41:04"
                    },
                    {
                        "file_id": "5892f0fac6098ba56d00c6cacde602.png",
                        "table_name": "pf_end_file",
                        "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                        "data_hora": "2018-01-25 14:57:20"
                    },
                    {
                        "file_id": "5d27a9bdf7a821032c81328b468cb9.png",
                        "table_name": "pf_nome_file",
                        "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                        "data_hora": "2018-01-25 15:11:32"
                    },
                    {
                        "file_id": "2458665dd737b038d93c33f3dcc4c9.png",
                        "table_name": "pf_cpf_file",
                        "uupfid": "4781630390282420591",
                        "data_hora": "2018-01-25 18:35:36"
                    },
                    {
                        "file_id": "5675b1a23b26b114b008d23794ade4.jpg",
                        "table_name": "pf_nasc_file",
                        "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                        "data_hora": "2018-01-28 15:33:27"
                    },
                    {
                        "file_id": "c8e3474c303dd69b2ee9e51ef8e1a4.jpg",
                        "table_name": "pf_nasc_file",
                        "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                        "data_hora": "2018-01-28 15:33:28"
                    },
                    {
                        "file_id": "c4b3468c4bd54b53d8c55fd8485280.jpg",
                        "table_name": "pf_nome_file",
                        "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                        "data_hora": "2018-01-28 15:33:28"
                    },
                    {
                        "file_id": "b170f6f46654ceefbc7c7533fde95b.jpg",
                        "table_name": "pf_nome_file",
                        "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                        "data_hora": "2018-01-30 20:32:36"
                    },
                    {
                        "file_id": "5b89c1662a604b8bd9ba7193bf1dd4.jpg",
                        "table_name": "pf_nome_file",
                        "uupfid": "aaabbbccc",
                        "data_hora": "2018-01-31 14:37:12"
                    },
                    {
                        "file_id": "88f962a279ba0b5e83a00385a6405d.jpg",
                        "table_name": "pf_cpf_file",
                        "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                        "data_hora": "2018-01-31 19:06:52"
                    },
                    {
                        "file_id": "12de5842121712b34998679e04fcee.jpg",
                        "table_name": "pf_nome_file",
                        "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                        "data_hora": "2018-01-31 19:06:52"
                    },
                    {
                        "file_id": "712e3d07243678e08558c570fec115.jpg",
                        "table_name": "pf_escol_file",
                        "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                        "data_hora": "2018-01-31 19:06:53"
                    },
                    {
                        "file_id": "bcaf4083cfa770e34ea5274380a932.jpg",
                        "table_name": "pf_nome_file",
                        "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                        "data_hora": "2018-01-31 19:51:03"
                    },
                    {
                        "file_id": "bbe20d1f9b15e82a5cea517f2a799e.jpg",
                        "table_name": "pf_cpf_file",
                        "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                        "data_hora": "2018-01-31 19:51:03"
                    },
                    {
                        "file_id": "7cf9cbabfbb7ce4dcf8fe8c34eee80.jpg",
                        "table_name": "pf_escol_file",
                        "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                        "data_hora": "2018-01-31 19:51:04"
                    },
                    {
                        "file_id": "ccce5851398404f03d03065231926b.jpg",
                        "table_name": "pf_cnh_file",
                        "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                        "data_hora": "2018-02-06 15:15:02"
                    },
                    {
                        "file_id": "2ec941978cea6f14b99e02c7262219.jpg",
                        "table_name": "pf_nome_social_file",
                        "uupfid": "aaabbbccc",
                        "data_hora": "2018-02-06 19:05:04"
                    },
                    {
                        "file_id": "5675b1a23b26b114b008d23794ade4.jpg",
                        "table_name": "pf_nome_file",
                        "uupfid": "aaabbbccc",
                        "data_hora": "2018-02-06 20:38:42"
                    },
                    {
                        "file_id": "45e0b8950ec6ad830b45fb2c871e02.jpg",
                        "table_name": "pf_nome_file",
                        "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                        "data_hora": "2018-02-14 18:15:03"
                    },
                    {
                        "file_id": "0898e91b2c1f2764286e65ae2c3852.png",
                        "table_name": "pf_foto",
                        "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                        "data_hora": "2018-03-01 19:35:44"
                    },
                    {
                        "file_id": "7b266b10266953082f1e0c6ec5c88f.png",
                        "table_name": "pf_foto",
                        "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                        "data_hora": "2018-03-05 13:16:29"
                    },
                    {
                        "file_id": "85b29d85aab1c5ec1372ff09d16348.jpg",
                        "table_name": "pf_foto",
                        "uupfid": "aaabbbccc",
                        "data_hora": "2018-01-09 18:06:59"
                    }
                ],
                "document_info": {
                    "s4ljz9": [
                        {
                            "file_id": "45e0b8950ec6ad830b45fb2c871e02.jpg",
                            "file_url": "https://alt1-storage-alpha.onyxerp.com.br/45e0b8950ec6ad830b45fb2c871e02.jpg",
                            "author": {
                                "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
                                "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                                "timestamp": 1518632103
                            }
                        },
                        {
                            "file_id": "5675b1a23b26b114b008d23794ade4.jpg",
                            "file_url": "https://alt1-storage-alpha.onyxerp.com.br/5675b1a23b26b114b008d23794ade4.jpg",
                            "author": {
                                "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
                                "uupfid": "aaabbbccc",
                                "timestamp": 1517949522
                            }
                        },
                        {
                            "file_id": "bcaf4083cfa770e34ea5274380a932.jpg",
                            "file_url": null,
                            "author": {
                                "oid": "f2b2f5242e725fccb6d901815a5835",
                                "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                                "timestamp": 1517428263
                            }
                        },
                        {
                            "file_id": "12de5842121712b34998679e04fcee.jpg",
                            "file_url": null,
                            "author": {
                                "oid": "508b3867f91fa0e33cbb5892b6443c",
                                "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                                "timestamp": 1517425612
                            }
                        },
                        {
                            "file_id": "5b89c1662a604b8bd9ba7193bf1dd4.jpg",
                            "file_url": "https://alt1-storage-alpha.onyxerp.com.br/5b89c1662a604b8bd9ba7193bf1dd4.jpg",
                            "author": {
                                "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
                                "uupfid": "aaabbbccc",
                                "timestamp": 1517409432
                            }
                        },
                        {
                            "file_id": "b170f6f46654ceefbc7c7533fde95b.jpg",
                            "file_url": "https://alt1-storage-alpha.onyxerp.com.br/b170f6f46654ceefbc7c7533fde95b.jpg",
                            "author": {
                                "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
                                "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                                "timestamp": 1517344356
                            }
                        },
                        {
                            "file_id": "c4b3468c4bd54b53d8c55fd8485280.jpg",
                            "file_url": "https://alt1-storage-alpha.onyxerp.com.br/c4b3468c4bd54b53d8c55fd8485280.jpg",
                            "author": {
                                "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
                                "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                                "timestamp": 1517153608
                            }
                        },
                        {
                            "file_id": "5d27a9bdf7a821032c81328b468cb9.png",
                            "file_url": "https://alt1-storage-alpha.onyxerp.com.br/5d27a9bdf7a821032c81328b468cb9.png",
                            "author": {
                                "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
                                "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                                "timestamp": 1516893092
                            }
                        }
                    ],
                    "cnbbg1": [
                        {
                            "file_id": "2ec941978cea6f14b99e02c7262219.jpg",
                            "file_url": "https://alt1-storage-alpha.onyxerp.com.br/2ec941978cea6f14b99e02c7262219.jpg",
                            "author": {
                                "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
                                "uupfid": "aaabbbccc",
                                "timestamp": 1517943904
                            }
                        },
                        {
                            "file_id": "30d550c359d79cb971e3b89ab522eb.png",
                            "file_url": "https://alt1-storage-alpha.onyxerp.com.br/30d550c359d79cb971e3b89ab522eb.png",
                            "author": {
                                "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
                                "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                                "timestamp": 1516308453
                            }
                        },
                        {
                            "file_id": "5892f0fac6098ba56d00c6cacde602.png",
                            "file_url": "https://alt1-storage-alpha.onyxerp.com.br/5892f0fac6098ba56d00c6cacde602.png",
                            "author": {
                                "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
                                "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                                "timestamp": 1516308404
                            }
                        }
                    ],
                    "me1zbp": [
                        {
                            "file_id": "bbe20d1f9b15e82a5cea517f2a799e.jpg",
                            "file_url": null,
                            "author": {
                                "oid": "f2b2f5242e725fccb6d901815a5835",
                                "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                                "timestamp": 1517428263
                            }
                        },
                        {
                            "file_id": "88f962a279ba0b5e83a00385a6405d.jpg",
                            "file_url": null,
                            "author": {
                                "oid": "508b3867f91fa0e33cbb5892b6443c",
                                "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                                "timestamp": 1517425612
                            }
                        },
                        {
                            "file_id": "2458665dd737b038d93c33f3dcc4c9.png",
                            "file_url": null,
                            "author": {
                                "oid": "87415f0caed9bb257384840508fad6",
                                "uupfid": "4781630390282420591",
                                "timestamp": 1516905336
                            }
                        }
                    ],
                    "kilwf3": [],
                    "cjiy3i": [
                        {
                            "file_id": "7cf9cbabfbb7ce4dcf8fe8c34eee80.jpg",
                            "file_url": null,
                            "author": {
                                "oid": "f2b2f5242e725fccb6d901815a5835",
                                "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                                "timestamp": 1517428264
                            }
                        },
                        {
                            "file_id": "712e3d07243678e08558c570fec115.jpg",
                            "file_url": null,
                            "author": {
                                "oid": "508b3867f91fa0e33cbb5892b6443c",
                                "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                                "timestamp": 1517425613
                            }
                        }
                    ],
                    "j8rzfu": [
                        {
                            "file_id": "c8e3474c303dd69b2ee9e51ef8e1a4.jpg",
                            "file_url": "https://alt1-storage-alpha.onyxerp.com.br/c8e3474c303dd69b2ee9e51ef8e1a4.jpg",
                            "author": {
                                "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
                                "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                                "timestamp": 1517153608
                            }
                        },
                        {
                            "file_id": "5675b1a23b26b114b008d23794ade4.jpg",
                            "file_url": "https://alt1-storage-alpha.onyxerp.com.br/5675b1a23b26b114b008d23794ade4.jpg",
                            "author": {
                                "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
                                "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                                "timestamp": 1517153607
                            }
                        }
                    ],
                    "b1f25k": [],
                    "dhar00": [],
                    "ydog05": [],
                    "uw7l3t": [],
                    "rfgp1s": [
                        {
                            "file_id": "5892f0fac6098ba56d00c6cacde602.png",
                            "file_url": "https://alt1-storage-alpha.onyxerp.com.br/5892f0fac6098ba56d00c6cacde602.png",
                            "author": {
                                "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
                                "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                                "timestamp": 1516892240
                            }
                        }
                    ],
                    "eoaedt": [
                        {
                            "file_id": "5892f0fac6098ba56d00c6cacde602.png",
                            "file_url": "https://alt1-storage-alpha.onyxerp.com.br/5892f0fac6098ba56d00c6cacde602.png",
                            "author": {
                                "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
                                "uupfid": "aaabbbccc",
                                "timestamp": 1516736464
                            }
                        }
                    ],
                    "zmspog": [
                        {
                            "file_id": "ccce5851398404f03d03065231926b.jpg",
                            "file_url": null,
                            "author": {
                                "oid": "508b3867f91fa0e33cbb5892b6443c",
                                "uupfid": "e95b6c032f7af21dc24d3e1f60a810",
                                "timestamp": 1517930102
                            }
                        }
                    ],
                    "b2j5qi": [],
                    "hg7h0v": [],
                    "wa9tia": {
                        "public": [],
                        "private": []
                    }
                },
                "documentos": {
                    "cpf": {
                        "cpf": "02401627146",
                        "dv": "00",
                        "protocolo": "B078.7C64.B681.A909",
                        "data_consulta": "2018-03-02 15:14:45"
                    },
                    "rg": {
                        "identidade": "11111e",
                        "emissao": "1999-11-11 00:00:00",
                        "emissor": "SSP",
                        "uf": "AC"
                    },
                    "cnh": {
                        "cnh": "11111e",
                        "validade": "1111-11-11",
                        "primeira_habilitacao": "1333-11-11",
                        "categoria": "cnh_b",
                        "observacao": "",
                        "emissao": "1112-11-11",
                        "localidade": 5406
                    },
                    "tit_ele": {
                        "titulo_eleitor": "2412342123",
                        "secao": "057",
                        "zona": "21",
                        "emissao": "2008-05-02",
                        "localidade": 4347,
                    },
                    "ppn": {
                        "ppn": "090231232"
                         "emissao": "2005-03-05"
                    },
                    "ctc": [
                        {
                            "ctc_num": "3434",
                            "ctc_emissor": "INSS",
                            "ctc_cnpj_emissor": "20615612000104",
                            "ctc_emissao": "2001-01-01",
                            "periodos": [
                                {
                                    "ctc_contr_inicio": "2000-01-01",
                                    "ctc_contr_term": "2000-12-31",
                                    "ctc_contr_dias_desc": 0,
                                    "ctc_contr_dias_liq": 300,
                                    "ctc_contr_iniciativa": "V",
                                    "ctc_contr_cargo_esp": 0,
                                    "ctc_contr_cargo": "ASPIRA",
                                    "ctc_contr_regime": "RPPS",
                                    "ctc_contr_cnpj": "20615612000104"
                                }
                            ]
                        }
                    ],
                    "ctps": [
                        {
                            "ctps": "8391",
                            "ctps_serie": "362",
                            "ctps_emissao": "1973-06-14",
                            "ctps_uf": "PE",
                            "contratos": [
                                {
                                    "ctps_contr_inicio": "1980-01-14",
                                    "ctps_contr_term": "1980-06-04",
                                    "ctps_contr_cnpj": ""
                                },
                                {
                                    "ctps_contr_inicio": "1980-11-25",
                                    "ctps_contr_term": "1981-02-27",
                                    "ctps_contr_cnpj": ""
                                },
                                {
                                    "ctps_contr_inicio": "1981-06-08",
                                    "ctps_contr_term": "1981-06-23",
                                    "ctps_contr_cnpj": ""
                                },
                                {
                                    "ctps_contr_inicio": "1981-12-16",
                                    "ctps_contr_term": "1982-01-14",
                                    "ctps_contr_cnpj": ""
                                },
                                {
                                    "ctps_contr_inicio": "1983-05-02",
                                    "ctps_contr_term": "1983-11-18",
                                    "ctps_contr_cnpj": ""
                                },
                                {
                                    "ctps_contr_inicio": "1985-04-01",
                                    "ctps_contr_term": null,
                                    "ctps_contr_cnpj": "10408839000117"
                                }
                            ]
                        }
                    ]
                }
            }
        ]
    }
}
```
