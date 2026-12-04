# Project Specifications: Cost Radar

[Français](SPECIFICATIONS_COUT_RADAR.md)

> Planning document for future development. The current version is a visual prototype; the features and choices below are proposed, not implemented.

## 1. Objective

Create an industrial decision-support tool to compare intervention scenarios using direct costs, operating impacts, lead times and contractual commitments. Each result must be explainable, traceable and validated by the user.

Workflow: context and data → direct costs → options → operations and contract → comparison → validation and export.

## 2. Planned functionality

- Create a case: site, equipment, description, dates, currency and responsible person.
- Define a baseline and several comparable scenarios, such as immediate, delayed or alternative intervention.
- Enter resources, costs, durations, downtime, losses and contract parameters.
- Calculate each item and total; show differences from the baseline, assumptions and warnings.
- Edit, recalculate, save and reopen scenarios and versions.
- Export a summary with data, formulae and provenance; the final decision belongs to the user.

## 3. Proposed technical components

- **Python domain engine:** independent of the interface, reproducible calculations and explainable detail.
- **Validation:** Pydantic models; decimal.Decimal for money with explicit rounding.
- **Storage:** SQLite for an initial local version; PostgreSQL and SQLAlchemy if shared use is needed. Plan migrations and backups.
- **Interface:** a Python desktop application is envisaged, with framework selection to be confirmed. A React/FastAPI web interface remains an option for evaluation.
- **Documents:** PyMuPDF for PDFs; PaddleOCR or another OCR engine for scans if required. AI-assisted extraction is optional, subject to human review and an explicit choice between local and external processing.
- **Exports:** PDF and spreadsheet; JSON for structured exchange. Libraries to be selected.
- **Tests:** pytest for calculation, comparison and edge cases.
- **Future optimization:** OR-Tools if finding a solution under constraints warrants it; unnecessary for comparing a few manually entered scenarios.

## 4. Proposed data model

### Case
Identifier, title, description, site or asset, owner, currency, time horizon, dates, status and documents. Currency and comparison period are explicit.

### Scenario
Identifier, case, name, description, status, baseline flag, dates and expected duration, assumptions, costs and impacts. Preserve a snapshot of inputs and rule version.

### Cost item
Category (labour, materials, travel, subcontracting, operations, penalty or other), description, quantity, unit, unit price, currency, period, source, justification and validation status. Missing data remain unknown and are not automatically treated as zero.

### Operating impact
Duration, unit, rate, scope, assumptions and source. Define calendars and overlaps where needed.

### Contract clause
Document and page, excerpt, type, condition, parameters, period, possible cap and validation. Ambiguous clauses require confirmation.

### Result and traceability
Detailed items, total, differences from baseline, warnings, date, engine version, inputs and manual corrections. Distinguish entered, imported, estimated and AI-proposed data.

## 5. Calculation rules

1. Check currency, period and units; reject implicit conversion. Preserve the rate, source and date of any conversion.
2. Calculate each direct cost from quantities and applicable prices, recording its source.
3. Calculate operating impacts from defined durations and rates. Avoid counting the same loss twice.
4. Apply a penalty only when its condition, method and possible cap are provided and validated. Assume no generic contract rule.
5. Total = direct costs + operating impacts + applicable penalties + other explicitly included items. Show categories and exclusions.
6. Difference = scenario total − baseline total; a negative difference means a lower cost in this model. Display lead times and other criteria separately and do not automatically convert them into money.
7. Define when and how to round; handle zero, unknown, limits and permitted negative values; preserve precision during calculation.
8. Flag sensitive assumptions and allow users to change them to observe the effect.

### Illustrative example

Scenario A: CHF 10,000 direct costs + 4 hours of downtime × CHF 2,000/hour + CHF 0 validated penalty = CHF 18,000. Scenario B: CHF 6,000 + 8 hours × CHF 2,000/hour + CHF 3,000 validated penalty = CHF 25,000. Difference B − A: CHF 7,000. These figures are neither actual rates nor a contractual rule.

## 6. Documents and AI assistance

Imported quotes, contracts or reports may suggest amounts, dates and clauses with their source and, where possible, page. AI may help classify or summarize; a person verifies and accepts every item before calculation. Show uncertain or missing fields and never invent values. Decide whether external processing is authorized before sending documents to a third party.

## 7. Intended interface

- **Context:** case, period, currency, scope and documents.
- **Direct costs:** items, quantities, rates, sources and comments.
- **Options:** create, duplicate and edit scenarios and baseline.
- **Operations and contract:** downtime, losses, verified clauses and assumptions.
- **Comparison:** table and charts by category, differences, lead times, uncertainty and access to calculation detail.
- **Validation and export:** human review, saved snapshot and summary.

## 8. Quality and confidentiality

Provide input checks, change history, versions, backup and restore. Agree access rights and deployment with the company. Test imports, errors and edge cases. Encryption and integration options must be specified and verified during development.

## 9. Proposed stages

1. Validate needs, cost categories, contract rules and examples with a domain user.
2. Build the data model and Python engine, testing manually calculated examples.
3. Add entry, comparison, traceability and local storage.
4. Add export and document management; verify rendering and reproducibility.
5. Experiment with OCR/AI under human review, then consider integrations and optimization according to actual needs.

## 10. Decisions to confirm before coding

Currencies, units, horizon, cost categories, formulae and rounding; baseline definition; downtime and penalty rules; import/export formats; local or shared use; confidentiality; desktop or web interface; acceptance criteria and domain test cases.
