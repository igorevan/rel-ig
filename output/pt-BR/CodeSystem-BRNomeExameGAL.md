# Exames do GAL - Guia de Implementação do Resultado de Exame Laboratorial (REL) da RNDS v1.0.0

## CodeSystem: Exames do GAL 

Este sistema de códigos é referenciado na definição dos seguintes conjuntos de valores:

* [Nome do Exame](ValueSet-BRNomeExame-2.0.md)

-------

 [Descrição do(s) quadro(s) acima](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "BRNomeExameGAL",
  "language" : "pt-BR",
  "url" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRNomeExameGAL",
  "version" : "1.0.0",
  "name" : "BRNomeExameGAL",
  "title" : "Exames do GAL",
  "status" : "active",
  "experimental" : false,
  "date" : "2020-05-05T11:53:58.0082379+00:00",
  "publisher" : "Ministério da Saúde do Brasil",
  "contact" : [{
    "name" : "Ministério da Saúde do Brasil",
    "telecom" : [{
      "system" : "url",
      "value" : "http://www.saude.gov.br"
    },
    {
      "system" : "email",
      "value" : "cgiis.datasus@saude.gov.br"
    }]
  }],
  "description" : "Classifica o exame laboratorial realizado em amostra biológica para diagnóstico laboratorial, de acordo com o Gerenciador de Ambiente Laboratorial (GAL).",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "BR"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "concept" : [{
    "code" : "coronavirusnCoV",
    "display" : "Novo coronavírus (2019-nCoV)"
  },
  {
    "code" : "COVID",
    "display" : "COVID-19, Biologia Molecular"
  },
  {
    "code" : "CVIDGG",
    "display" : "COVID-19, IgG"
  },
  {
    "code" : "CVIDGM",
    "display" : "COVID-19, IgM"
  },
  {
    "code" : "CHIKBM",
    "display" : "CHIKUNGUNYA, BIOLOGIA MOLECULAR"
  },
  {
    "code" : "CHIKG",
    "display" : "CHIKUNGUNYA, IGG"
  },
  {
    "code" : "CHIKM",
    "display" : "CHIKUNGUNYA, IGM"
  },
  {
    "code" : "CHIKTR",
    "display" : "CHIKUNGUNYA, TESTE RAPIDO IGM"
  },
  {
    "code" : "DENGG",
    "display" : "DENGUE IGG"
  },
  {
    "code" : "DENGM",
    "display" : "DENGUE IGM"
  },
  {
    "code" : "DENGMS",
    "display" : "DENGUE IGM SOROLOGIA"
  },
  {
    "code" : "DENGTR",
    "display" : "DENGUE TESTE RAPIDO"
  },
  {
    "code" : "DENAN",
    "display" : "DENGUE, DETECCAO DE ANTIGENO NS1"
  },
  {
    "code" : "FEAMB",
    "display" : "FEBRE AMARELA BIOLOGIA MOLECULAR"
  },
  {
    "code" : "FEAMM",
    "display" : "FEBRE AMARELA IGM"
  },
  {
    "code" : "FAEAPV",
    "display" : "FEBRE AMARELA, EVENTO ADVERSO POS VACINAL/EAPV"
  },
  {
    "code" : "FEAMG",
    "display" : "FEBRE AMARELA, IGG"
  },
  {
    "code" : "FAIMIG",
    "display" : "FEBRE AMARELA, TESTE RAPIDO IGM/IGG"
  },
  {
    "code" : "PEQARB",
    "display" : "PESQUISA DE ARBOVIRUS"
  },
  {
    "code" : "PEQZDC",
    "display" : "PESQUSA DE ARBOVIRUS (ZDC)"
  },
  {
    "code" : "ZIKABM",
    "display" : "ZIKA BIOLOGIA MOLECULAR"
  },
  {
    "code" : "ZIKAGG",
    "display" : "ZIKA IGG"
  },
  {
    "code" : "ZIKAGM",
    "display" : "ZIKA IGM"
  },
  {
    "code" : "ZIKATR",
    "display" : "ZIKA TESTE RAPIDO IGG E IGM"
  },
  {
    "code" : "FENLB",
    "display" : "Febre do Nilo Ocidental, Biologia Molecular"
  },
  {
    "code" : "FENLG",
    "display" : "Febre do Nilo Ocidental, IgG"
  },
  {
    "code" : "FENLM",
    "display" : "Febre do Nilo Ocidental, IgM"
  },
  {
    "code" : "MAYBIO",
    "display" : "Mayaro, Biologia Molecular"
  },
  {
    "code" : "MAYIGG",
    "display" : "Mayaro, IgG"
  },
  {
    "code" : "MAYIGM",
    "display" : "Mayaro, IgM"
  },
  {
    "code" : "OROBIO",
    "display" : "Oropouche, Biologia Molecular"
  },
  {
    "code" : "OROIGG",
    "display" : "Oropouche, IgG"
  },
  {
    "code" : "OROIGM",
    "display" : "Oropouche, IgM"
  },
  {
    "code" : "DENGB",
    "display" : "DENGUE, BIOLOGIA MOLECULAR"
  },
  {
    "code" : "INFSAZ",
    "display" : "Influenza"
  },
  {
    "code" : "RUBBM",
    "display" : "Rubéola, Biologia Molecular"
  },
  {
    "code" : "RUBG",
    "display" : "Rubéola, IgG"
  },
  {
    "code" : "RUBM",
    "display" : "Rubéola, IgM"
  },
  {
    "code" : "SARBM",
    "display" : "Sarampo, Biologia Molecular"
  },
  {
    "code" : "SARG",
    "display" : "Sarampo, IgG"
  },
  {
    "code" : "SARM",
    "display" : "Sarampo, IgM"
  },
  {
    "code" : "VARBIO",
    "display" : "Varicela, Biologia Molecular"
  },
  {
    "code" : "VARIG",
    "display" : "Varicela, IgG"
  },
  {
    "code" : "VARIM",
    "display" : "Varicela, IgM"
  },
  {
    "code" : "VARIOL",
    "display" : "Varíola"
  },
  {
    "code" : "VARZOS",
    "display" : "Varicela Zoster, Biologia Molecular"
  },
  {
    "code" : "VRSRT",
    "display" : "Vírus Respiratórios"
  },
  {
    "code" : "BORDT",
    "display" : "Bordetella"
  },
  {
    "code" : "BORID",
    "display" : "Bordetella, Identificação"
  },
  {
    "code" : "COQBM",
    "display" : "Coqueluche, Detecção de Bordetella pertussis"
  },
  {
    "code" : "COQCU",
    "display" : "Coqueluche, Detecção de Bordetella pertussis"
  },
  {
    "code" : "BORDTA",
    "display" : "Coqueluche, IgA"
  },
  {
    "code" : "BORDTG",
    "display" : "Coqueluche, IgG"
  },
  {
    "code" : "COQGRT",
    "display" : "Coqueluche, Pesquisa de Genes de Resistência"
  },
  {
    "code" : "COQSR",
    "display" : "Coqueluche, Sorologia"
  },
  {
    "code" : "DIFCU",
    "display" : "Difteria, Cultura"
  },
  {
    "code" : "DIFGEN",
    "display" : "Difteria, Pesquisa de genes"
  },
  {
    "code" : "COCUL",
    "display" : "Cólera"
  },
  {
    "code" : "COLBM",
    "display" : "Cólera, Biologia Molecular"
  },
  {
    "code" : "COTSA",
    "display" : "Cólera, Teste de Sensibilidade"
  },
  {
    "code" : "HEAAG",
    "display" : "Hepatite A, Anti HAV - IgG"
  },
  {
    "code" : "HEAAM",
    "display" : "Hepatite A, Anti HAV - IgM"
  },
  {
    "code" : "HEAAT",
    "display" : "Hepatite A, Anti HAV - Total"
  },
  {
    "code" : "HEAAB",
    "display" : "Hepatite A, Biologia Molecular"
  },
  {
    "code" : "GENHAV",
    "display" : "Hepatite A, genotipagem de HAV"
  },
  {
    "code" : "HEAQT",
    "display" : "Hepatite A, pesquisa quantitativa do RNA HAV"
  },
  {
    "code" : "HEBGG",
    "display" : "Hepatite B, Anti HBc - IgG"
  },
  {
    "code" : "HEBGM",
    "display" : "Hepatite B, Anti HBc - IgM"
  },
  {
    "code" : "HEBTO",
    "display" : "Hepatite B, Anti HBc Total"
  },
  {
    "code" : "HEBBE",
    "display" : "Hepatite B, Anti HBe"
  },
  {
    "code" : "HEBBS",
    "display" : "Hepatite B, Anti HBs"
  },
  {
    "code" : "HEGHBV",
    "display" : "Hepatite B, Genotipagem de HBV"
  },
  {
    "code" : "HEBEA",
    "display" : "Hepatite B, HBeAg"
  },
  {
    "code" : "HEBSA",
    "display" : "Hepatite B, HBsAg"
  },
  {
    "code" : "MRHBV",
    "display" : "Hepatite B, Mutação de Resistência às Drogas"
  },
  {
    "code" : "HEBQT",
    "display" : "Hepatite B, Pesquisa quantitativa do DNA HBV"
  },
  {
    "code" : "GENHCV",
    "display" : "Genotipagem do vírus da hepatite C (VHC)"
  },
  {
    "code" : "HECCV",
    "display" : "Hepatite C, Anti HCV"
  },
  {
    "code" : "HECAVI",
    "display" : "Hepatite C, Anti-HCV Avidez"
  },
  {
    "code" : "HECQT",
    "display" : "Hepatite C, Pesquisa quantitativa do RNA HCV"
  },
  {
    "code" : "HEDDG",
    "display" : "Hepatite D, Anti HDV -IgG"
  },
  {
    "code" : "HEDDM",
    "display" : "Hepatite D, Anti HDV -IgM"
  },
  {
    "code" : "HEDDT",
    "display" : "Hepatite D, Anti HDV Total"
  },
  {
    "code" : "HEDDB",
    "display" : "Hepatite D, Biologia Molecular"
  },
  {
    "code" : "HEDQT",
    "display" : "Hepatite D, pesquisa quantitativa do RNA HDV"
  },
  {
    "code" : "HEEGG",
    "display" : "Hepatite E, Anti HEV - IgG"
  },
  {
    "code" : "HEEGM",
    "display" : "Hepatite E, Anti HEV - IgM"
  },
  {
    "code" : "HEEHV",
    "display" : "Hepatite E, HEV"
  },
  {
    "code" : "HEEQT",
    "display" : "Hepatite E, pesquisa quantitativa do RNA HEV"
  },
  {
    "code" : "HIV",
    "display" : "HIV"
  },
  {
    "code" : "HIVSOR",
    "display" : "HIV - Sorologia"
  },
  {
    "code" : "HIVTRI",
    "display" : "HIV Teste Rápido 1"
  },
  {
    "code" : "HIVTII",
    "display" : "HIV Teste Rápido 2"
  }]
}

```
