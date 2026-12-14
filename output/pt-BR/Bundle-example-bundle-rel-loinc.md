# Bundle de exemplo do REL (LOINC) - Guia de Implementação do Resultado de Exame Laboratorial (REL) da RNDS v1.0.0

## Exemplo Bundle: Bundle de exemplo do REL (LOINC)



## Resource Content

```json
{
  "resourceType" : "Bundle",
  "id" : "example-bundle-rel-loinc",
  "meta" : {
    "lastUpdated" : "2021-09-15T11:57:05.995-02:00"
  },
  "identifier" : {
    "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/BRRNDS-1964",
    "value" : "12345678"
  },
  "type" : "document",
  "timestamp" : "2021-09-15T11:57:05.944-02:00",
  "entry" : [{
    "fullUrl" : "urn:uuid:fb180118-848b-4455-8cae-c533790294bc",
    "resource" : {
      "resourceType" : "Composition",
      "id" : "fb180118-848b-4455-8cae-c533790294bc",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRResultadoExameLaboratorial-3.2.1"]
      },
      "status" : "final",
      "type" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTipoDocumento",
          "code" : "REL"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "706004324048847"
        }
      },
      "date" : "2021-09-15T11:57:06-02:00",
      "author" : [{
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRPessoaJuridicaProfissionalLiberal-1.0",
          "value" : "00394544000185"
        }
      }],
      "title" : "Resultado de Exame Laboratorial",
      "section" : [{
        "entry" : [{
          "reference" : "urn:uuid:8ba97ce8-dc9b-4561-9d4b-5d7e1e7bc8fc"
        },
        {
          "reference" : "urn:uuid:a96a4193-c359-437e-a39f-3f9667990c92"
        }]
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:8ba97ce8-dc9b-4561-9d4b-5d7e1e7bc8fc",
    "resource" : {
      "resourceType" : "Condition",
      "id" : "8ba97ce8-dc9b-4561-9d4b-5d7e1e7bc8fc",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRCondicaoSaude"]
      },
      "verificationStatus" : {
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/condition-ver-status",
          "code" : "confirmed"
        }]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCID10",
          "code" : "A90"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "706004324048847"
        }
      },
      "stage" : [{
        "assessment" : [{
          "reference" : "urn:uuid:a96a4193-c359-437e-a39f-3f9667990c92"
        }]
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:a96a4193-c359-437e-a39f-3f9667990c92",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "a96a4193-c359-437e-a39f-3f9667990c92",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRDiagnosticoLaboratorioClinico-3.2.1"]
      },
      "extension" : [{
        "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRPatogeno",
        "valueCodeableConcept" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTerminologiaPatogeno",
            "code" : "09"
          }]
        }
      }],
      "status" : "final",
      "category" : [{
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRSubgrupoTabelaSUS",
          "code" : "0202"
        }]
      }],
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRNomeExameLOINC",
          "code" : "80619-0"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "706004324048847"
        }
      },
      "effectiveDateTime" : "2021-09-15T11:57:06-02:00",
      "issued" : "2021-09-15T12:57:06-02:00",
      "performer" : [{
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BREstabelecimentoSaude-1.0",
          "value" : "034544015"
        }
      },
      {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRPessoaJuridicaProfissionalLiberal-1.0",
          "value" : "00394544000185"
        }
      }],
      "valueCodeableConcept" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTipoResultadoDTNT",
          "code" : "1"
        }]
      },
      "method" : {
        "text" : "Diagnóstico através de um hemograma."
      },
      "specimen" : {
        "reference" : "urn:uuid:3b2d133f-6192-4f20-8a1c-8da16811c812"
      },
      "referenceRange" : [{
        "text" : "Escala de -1 para +1."
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:3b2d133f-6192-4f20-8a1c-8da16811c812",
    "resource" : {
      "resourceType" : "Specimen",
      "id" : "3b2d133f-6192-4f20-8a1c-8da16811c812",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRAmostraBiologica-1.0"]
      },
      "type" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTipoAmostraGAL",
          "code" : "RASPEL"
        }]
      }
    }
  }]
}

```
