# JASPIS – architecture

JASPIS consists of a library of 23 modules and a service that runs inside the hospital information system (HIS). It produces report definitions for JasperReports and hands them to the engine for compiling, filling and export.

## Data flow

```mermaid
flowchart LR
    MD["Master data change<br/>(fees · payers · clinics)"] -->|trigger| CS["Communication server"]
    CS --> F["Description file"]
    SQL["SQL statement"] --> J
    MASK["Input mask"] --> J
    F --> J["JASPIS service"]
    J --> JR["Report definition (JRXML)"]
    JR --> E["JasperReports engine"]
    E --> DOC["Invoice / document"]
    DOC --> HIS["Hospital information system<br/>(archive, print, dispatch)"]
```

1. A change in master data (for example a fee schedule, a payer rule or a clinic's details) triggers an update.
2. A communication server passes the new description to JASPIS as a file.
3. JASPIS regenerates the affected report definitions.
4. The JasperReports engine compiles each definition. At run time it fills it with data from SQL or an input mask and exports the document.

Before JASPIS, every change went through a manual loop: request → edit layout → test → find errors → fix → test again. The data flow above replaces that loop.

## Library

```mermaid
flowchart TB
    SM["Scheduler<br/>orchestrates one generation run"]
    subgraph FAC["Factories"]
        PF["Parameter factory"]
        FF["Field factory"]
        VF["Variable factory"]
        SF["Style factory"]
        TF["Text-field factory"]
        RF["Property factory"]
    end
    subgraph EL["Elements"]
        P["Parameter"]
        FD["Field"]
        V["Variable"]
        S["Style"]
        T["Text field"]
        R["Property"]
        B["Band"]
    end
    subgraph FR["Document frame"]
        H["XML header"]
        RH["Report header"]
        RF2["Report footer"]
        VER["Version"]
    end
    IO["File · Export manager · Import"]
    SM --> FAC
    PF --> P
    FF --> FD
    VF --> V
    SF --> S
    TF --> T
    RF --> R
    SM --> B
    SM --> FR
    SM --> IO
```

| Part | Responsibility |
|---|---|
| **Scheduler** | Runs one generation: calls each factory in order, collects each section of the definition (header, parameters, properties, styles, variables, text fields, bands, footer, version) and joins them. |
| **Factories** | Each one walks a list of entries of one element type and creates an element for each entry. When it has finished, it reports back through an event manager. |
| **Elements** | Each one renders a single report element with exactly the attributes the report format defines. For example, a text field has position, size, expression, print condition and evaluation time, and a band has type, height and split rule. |
| **Document frame** | XML prolog, the report root with page settings, closing tags and a version stamp. |
| **I/O** | Builds file names, writes the finished definition and imports existing descriptions. |

All elements share one life cycle: *initialize → build → content → update → callback*. All factories share another: *initialize → element → update → complete*. Because of this, a new element type only needs one new element and one new factory, and the scheduler picks it up.

## Report structure

A generated definition follows the standard JasperReports structure:

| Band | Printed |
|---|---|
| title | once, on the first page |
| page header | on every page |
| column header | above the detail rows on each page |
| detail | once per data record |
| column footer, page footer | at the bottom of each page |
| summary | once, at the end |

Content and display conditions are kept in *expressions*. Each expression is bound to a type that controls formatting.

## Example: score calculation

The same score can be computed in two ways:

| Variant | Data source | Where the calculation happens |
|---|---|---|
| External | Query returns item values as fields | sum variables per question and in total |
| Internal | Values passed as variables | the score expression adds up the items |

JASPIS was also compared with declaring the score in the form model, as a CDISC ODM method with a formal expression. Declaring the calculation once, in the model, rather than in every report became a principle of SMA:T.

## Design decisions in hindsight

| Decision | Benefit | Cost, and what came next |
|---|---|---|
| generate definitions as text | simple, fast, independent of engine version | needs careful escaping → generate from a typed model and validate the output |
| run inside the HIS | direct data access, no extra infrastructure | tied to one system → SMA:T exports through standard messages (HL7, ODM) |
| calculations in report expressions | flexible per document | the same rule repeated across reports → declare once in the model |
