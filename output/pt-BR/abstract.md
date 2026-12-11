# Abstract - Guia de Implementação do Resultado de Exame Laboratorial (REL) da RNDS v1.0.0

## Abstract

### Introduction

The Implementation Guide for the Laboratory Test Result (REL) of the [National Health Data Network (RNDS)](https://www.gov.br/saude/pt-br/composicao/seidigi/rnds) provides guidance for the standardized exchange of laboratory test results in Brazil. It is intended for health authorities at the state, municipal, and Federal District levels, clinical laboratories, healthcare organizations, software developers, and system integrators. This guide defines the information structures and technical specifications for representing and submitting REL documents using the [HL7 FHIR R4 standard](https://hl7.org/fhir/R4/). 

### Contextualization

The RNDS is Brazil's national interoperability platform for the Unified Health System (SUS) data ecosystem. It enables the secure and standardized exchange of health information across healthcare services, supporting continuity of care, health surveillance, and healthcare management while observing requirements for data security, privacy, and integrity. Within this context, the REL enables laboratory results to be shared with individuals and the healthcare professionals involved in their care.

The REL information model identifies the patient, the laboratory responsible for the results, and the condition under investigation. It describes the laboratory tests performed, biological specimens, collection dates, analytical methods, qualitative or quantitative results, interpretations, reference ranges, and result timestamps. The model supports the investigation of conditions such as COVID-19, mpox, and specified arboviral diseases, according to the terminology and requirements defined in this guide.

The computational model represents laboratory result documents as FHIR Bundles containing profiled Composition, Condition, Observation, and Specimen resources. Terminology bindings define the permitted codes for test identification, specimens, suspected diagnoses, pathogens, and result reporting, including LOINC and codes from Brazil's Laboratory Environment Management System (GAL), as specified for each element. The guide provides the corresponding profiles, terminology artifacts, and examples to support implementation and validation, together with guidance on credentialing and integration with RNDS services.

By standardizing the representation and exchange of laboratory results, the REL supports consistent interpretation across health information systems and access to information needed for clinical decision-making. It also contributes to continuity of care, public health surveillance, and the planning and evaluation of healthcare activities in Brazil.

