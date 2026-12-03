# JASPIS – concept

## Starting point

A university hospital creates millions of documents a year: invoices across 27 billing types, letters and reports. Each document type was a hand-built report layout with its own queries and formatting rules. When a fee schedule, a payer rule or a layout changed, every affected layout had to be edited by hand. That came to about 250 change requests a year for invoice forms alone, often with long waits for the vendor of the hospital information system (HIS).

## Core idea

> Describe a document once, as structured data, and let software generate its definition. When something changes, regenerate it instead of editing it.

JASPIS separates **what** a document contains from **how** it is rendered. The description holds the data source, parameters, fields, calculations, styles and layout bands. A library turns that description into a report definition for the open-source engine JasperReports. The engine then produces the final document in the required format.

## Principles

| Principle | What it means in JASPIS |
|---|---|
| **Single description** | Every document is described once, in a structured form. That description is the only place where changes are made. |
| **Generation over editing** | Report definitions are output, not source. Nobody edits them by hand. |
| **Factories per element type** | Each element type has a factory: parameters, fields, variables, styles, text fields, properties. The factory knows how to build that element correctly, so escaping, defaults and attributes are handled in one place. |
| **Standards and open formats** | XML for data and definitions, and an open-source report engine. Output goes to PDF, HTML, office formats, CSV or XML. |
| **Service, not desktop tool** | JASPIS runs as a backend service inside the HIS. It produces documents server-side, in real time, with direct access to the data. |
| **Data source independent** | Input can be an SQL statement or an input mask. The data are converted to XML before generation. |

## What changed

| Before | With JASPIS |
|---|---|
| one hand-built layout per document type | one description per document type, definition generated |
| a fee or rule change means editing many layouts | change the description and regenerate |
| waiting for the HIS vendor | the change is handled on site by the service |
| layout logic mixed with queries | data, calculations and layout kept separate |

## Measured effect

The [GMDS 2017 abstract](https://doi.org/10.3205/17gmds117) covers Q1/2017:

- **20 invoice forms**, outpatient and inpatient, built from **23 library modules**
- **1,742,715 invoices** created without errors
- **3,341 lines of code** generated generically
- **432 data sets** passed to the report engine
- **60 change requests** resolved automatically

## Beyond invoices

The same pattern fits any document that is built from data:

- clinical letters
- score reports, for example a questionnaire score calculated in the report
- forms for patients and payers

The next step asked where the *description* itself should live. SMA:T gave the answer: in a standards-based model (CDISC ODM), from which forms, calculations and data transfer are all generated.
