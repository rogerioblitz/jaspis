# JASPIS

**Generic, standards-based generation of forms and documents as a service inside the hospital information system.**

[![GMDS 2017](https://img.shields.io/badge/GMDS%202017-doi%3A10.3205%2F17gmds117-1f6feb)](https://doi.org/10.3205/17gmds117)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24778479.svg)](https://doi.org/10.5281/zenodo.24778479)
![Introduced](https://img.shields.io/badge/introduced-2016-6e7781)
![Licence](https://img.shields.io/badge/docs-CC%20BY--NC--ND%204.0-6e7781)

JASPIS is a library and backend service that **generates report definitions for the open-source engine JasperReports from a structured description**. At University Hospital Münster it produced the invoice forms for all billing types in real time. When a change was needed, the forms were regenerated instead of being edited by hand.

This repository adds detail to the conference abstract: the concept, the architecture and what the system achieved. The original source code is not published.

---

## The problem

Varied infrastructures and standards make structured data exchange hard. Where the vendor of the hospital information system (HIS) is the only source of change, sites wait a long time and keep redundant copies of their data. The hospital's invoicing showed the cost:

- about **7.4 million invoices per year** across **27 billing types**
- about **250 change requests per year** for invoice forms, each one handled by hand

## What JASPIS did

- **A library of 23 modules.** Each module produces one element of a report definition: parameters, fields, variables, styles, text fields, bands, header and footer, version. A scheduler puts them together, and an export manager writes the result.
- **Description in, document out.** Input is an SQL statement or an input mask. JASPIS converts the data to XML, generates the report definition and exports the document **server-side, in real time**.
- **Runs as a backend service** inside the HIS, with direct access to the clinical and administrative data.
- **Change by regeneration.** A change request alters the description, and JASPIS regenerates every affected form. Nobody edits the forms by hand.

## Results (Q1/2017)

| Key figure | Value |
|---|---|
| Invoice forms built on JASPIS | **20** (outpatient and inpatient) |
| Invoices created | **1,742,715**, without errors |
| Code generated generically | **3,341** lines |
| Data sets passed to the report engine | **432** |
| Change requests resolved automatically | **60** |

JASPIS saved resources across several departments. More than 1.7 million correct invoices in a single quarter show that the concept was robust, and because the description is generic XML, the approach extends to other output formats.

## Architecture at a glance

```mermaid
flowchart LR
    IN["Input<br/>SQL statement · input mask"] --> XML["Data as XML"]
    XML --> SM
    subgraph J["JASPIS library (23 modules)"]
        SM["Scheduler"]
        SM --> FA["Factories<br/>parameter · field · variable<br/>style · text field · property"]
        FA --> EL["Elements<br/>bands · header · footer · version"]
        EL --> EX["Export manager"]
    end
    EX --> JR["Report definition<br/>(JRXML)"]
    JR --> ENG["JasperReports engine<br/>compile · fill · export"]
    ENG --> OUT["Document<br/>PDF · HTML · DOCX · XLSX · CSV · XML"]
```

The [concept](docs/concept.md) explains the ideas behind JASPIS, the [architecture](docs/architecture.md) describes the library, the generation pipeline and the data flow, and the [factsheet (PDF)](docs/factsheet.pdf) summarises the system on one page.

## Lineage

JASPIS is the second of three systems. Each one made the next step from hand-built to generated software.

| System | Introduced | Step |
|---|---|---|
| [CHRONOS](https://github.com/rogerioblitz/chronos) | 2013 | forms **assembled** from configurable modules<br>[GMDS 2017](https://doi.org/10.3205/17gmds110) |
| **JASPIS** | 2016 | documents **generated** from a description, served as a backend service<br>[GMDS 2017](https://doi.org/10.3205/17gmds117) |
| SMA:T | 2017 | forms, interfaces and data transfer **generated** from one CDISC ODM model<br>[Appl Clin Inform 2020](https://doi.org/10.1055/s-0040-1710023) · [JMIR Ment Health 2021](https://doi.org/10.2196/26681) |

JASPIS introduced the factory pattern and the idea of “change by regeneration”, which SMA:T then applied to the whole form and its data flow.

## Publication

> Blitz R, Dugas M. *Generische Erstellung von Formularen mit Jaspis.* 62. Jahrestagung der Deutschen Gesellschaft für Medizinische Informatik, Biometrie und Epidemiologie (GMDS), Oldenburg, 17.–21.09.2017. Düsseldorf: German Medical Science GMS Publishing House; 2017. DocAbstr. 286. [doi:10.3205/17gmds117](https://doi.org/10.3205/17gmds117)

This documentation is archived on Zenodo: [doi:10.5281/zenodo.24778479](https://doi.org/10.5281/zenodo.24778479) (all versions). GitHub's “Cite this repository” uses [CITATION.cff](CITATION.cff).

## Consulting

Dr. Rogério Blitz designed and built JASPIS, its predecessor CHRONOS and its successor SMA:T. He advises hospitals, research networks and software vendors on clinical documentation and data exchange.

| Area | Focus |
|---|---|
| Generated documents | forms, letters and invoices generated from a single description instead of hand-built layouts |
| Data exchange | standards-based export of clinical and administrative data out of hospital systems |
| Change management | making change requests cheap and reliable through regeneration |
| Standards | CDISC ODM and HL7 FHIR for interoperable capture, transfer and export of clinical data |

**Contact:** [rogerioblitz.com](https://rogerioblitz.com/#contact)

## Notes

- This repository documents JASPIS as published in 2017. It contains documentation only; the original implementation, configuration and data are not part of it.
- JASPIS ran inside the hospital information system ORBIS (at the time AGFA HealthCare, today Dedalus) and generated definitions for JasperReports. ORBIS, JasperReports and Jaspersoft are trademarks of their owners. JASPIS is independent work and is neither a product of these vendors nor endorsed by them.
- All figures come from the publication above.

## Licence

Text and diagrams © 2026 Dr. Rogério Blitz, licensed under [CC BY-NC-ND 4.0](LICENSE). You may share them unchanged, with attribution, for non-commercial use. For any other use, please ask.
