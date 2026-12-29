# Awesome Health Data Interoperability



[![Awesome Lists](https://srv-cdn.himpfen.io/badges/awesome-lists/awesomelists-flat.svg)](https://github.com/brandonhimpfen/awesome-lists) [![Support Open Work](https://img.shields.io/badge/Support-Open%20Work-0A0A0A?style=flat&logo=github)](https://github.com/brandonhimpfen/support) [![GitHub Sponsor](https://srv-cdn.himpfen.io/badges/github/github-flat.svg)](https://github.com/sponsors/brandonhimpfen) [![Buy Me a Coffee](https://srv-cdn.himpfen.io/badges/buymeacoffee/buymeacoffee-flat.svg)](https://buymeacoffee.com/brandonhimpfen) [![Ko-Fi](https://srv-cdn.himpfen.io/badges/kofi/kofi-flat.svg)](https://ko-fi.com/brandonhimpfen) [![X](https://srv-cdn.himpfen.io/badges/twitter/twitter-flat.svg)](https://x.com/ListsAwesome) [![Facebook](https://srv-cdn.himpfen.io/badges/facebook-pages/facebook-pages-flat.svg)](https://www.facebook.com/awesomelists) [![PayPal](https://srv-cdn.himpfen.io/badges/paypal/paypal-flat.svg)](https://www.paypal.com/donate/?hosted_button_id=3LLKRXJU44EJJ)

> A curated list of resources for health data interoperability, HL7 FHIR frameworks, medical data models, clinical vocabulary standards, and health information exchange (HIE) tools.

Health data interoperability enables the seamless exchange, integration, and retrieval of electronic health information across disparate clinical software, hospital networks, and digital health applications. This list is intended for health informatics specialists, clinical software engineers, integration architects, and medical data scientists.

_Support ongoing maintenance and curation via [GitHub Sponsors](https://github.com/sponsors/brandonhimpfen)._

## Table of Contents

- [HL7 & FHIR Frameworks](#hl7-fhir-frameworks)
- [Clinical Terminology & Coding Standards](#clinical-terminology-coding-standards)
- [Open Medical Data Models](#open-medical-data-models)
- [Integration Engines & HIE Middleware](#integration-engines-hie-middleware)
  - [Message Routers & Parsers](#message-routers-parsers)
  - [Identity & Master Patient Index](#identity-master-patient-index)
- [Related Awesome Lists](#related-awesome-lists)
- [Contribute](#contribute)
- [License](#license)

## HL7 & FHIR Frameworks

Open-source servers, software development kits, and data validation suites implementing HL7 v2, v3, and Fast Healthcare Interoperability Resources (FHIR).

- [HAPI FHIR](https://github.com/hapifhir/hapi-fhir) — Complete open-source implementation of the HL7 FHIR specification in Java for client and server applications.
- [FHIR Server for Azure](https://github.com/microsoft/fhir-server) — Open-source enterprise implementation of the HL7 FHIR specification built for cloud data management.
- [Medplum](https://github.com/medplum/medplum) — Open-source developer platform for healthcare providing a FHIR-first headless backend and API architecture.
- [FHIR.js](https://github.com/FHIR/fhir.js) — JavaScript and TypeScript client library for interacting with HL7 FHIR RESTful web APIs.

## Clinical Terminology & Coding Standards

Tools, mappers, and databases for standardizing medical concepts using SNOMED CT, LOINC, RxNorm, and ICD-10/ICD-11.

- [UMLS Terminology Services (UTS) API](https://github.com/LHNCBC/umls-api) — Programmatic access scripts for querying the Unified Medical Language System metathesaurus and cross-mapping standards.
- [PyLOINC](https://github.com/loinc) — Python utilities for parsing, searching, and mapping Logical Observation Identifiers Names and Codes for lab results and clinical observations.
- [SNOMED-CT Database Tools](https://github.com/IOWORLDHEALTH/snomed-ct-database-loader) — Open scripts for importing and querying SNOMED CT international release files in relational databases.

## Open Medical Data Models

Unified schema definitions, observational data models, and analytical frameworks for research harmonization.

- [OMOP Common Data Model](https://github.com/OHDSI/CommonDataModel) — Standardized data schema developed by OHDSI to transform heterogeneous health data into a common format for observational research.
- [openEHR Reference Model](https://github.com/openEHR) — Open specifications and archetype models for building future-proof, vendor-neutral electronic health record platforms.
- [i2b2 Data Model](https://github.com/i2b2) — Informatics framework designed to manage and query clinical trial data and electronic medical records.

## Integration Engines & HIE Middleware

Middleware, message brokers, and patient matching engines for routing clinical messages and consolidating records.

### Message Routers & Parsers

- [NextGen Connect (formerly Mirth Connect)](https://github.com/nextgenhealthcare/connect) — Cross-platform healthcare integration engine supporting HL7 v2/v3, DICOM, EDI, and XML messaging.
- [HL7kit](https://github.com/hl7kit) — Lightweight parsing engine designed to convert legacy HL7 v2 messages into structured JSON or FHIR resources.

### Identity & Master Patient Index

- [OpenEMPI](https://github.com/openempi) — Open-source Enterprise Master Patient Index (EMPI) providing probabilistic matching algorithms for patient identity resolution.

## Related Awesome Lists

- [Awesome Health Informatics](https://github.com/brandonhimpfen/awesome-health-informatics) — Comprehensive collection of tools, libraries, and frameworks for medical informatics and clinical data.
- [Awesome Digital Health](https://github.com/brandonhimpfen/awesome-digital-health) — Open-source solutions, frameworks, and APIs for telemedicine and digital health applications.
- [Awesome Open Data](https://github.com/brandonhimpfen/awesome-open-data) — Public datasets, data repositories, and open scientific data infrastructure.
- [Awesome Bioinformatics](https://github.com/brandonhimpfen/awesome-bioinformatics) — Computational tools, algorithms, and libraries for processing genomic and biological data.

## Contribute

Contributions are welcome. Please ensure your submission fully follows the requirements outlined in [`CONTRIBUTING.md`](CONTRIBUTING.md), including formatting, scope alignment, and category placement.

Pull requests that do not adhere to the contribution guidelines may be closed.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
