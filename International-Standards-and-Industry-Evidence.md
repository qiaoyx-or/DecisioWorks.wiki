**English** | [简体中文](International-Standards-and-Industry-Evidence-zh-CN)

> Applies to DecisioWorks v1.4.0

# International standards and industry-evidence mapping

This page relates DecisioWorks design choices to recurring manufacturing concerns. The references support design calibration and do not constitute a certification claim.

## Integration: from field exchange to explicit objects and responsibilities

ISA-95 organizes enterprise-to-control integration through activities, objects, attributes, and information exchanges, with the stated goal of reducing interface risk, cost, and errors. DecisioWorks does not replace ISA-95. Within production decision-making, it makes orders, products, routes, work centers, materials, time, and results computably related.

See [Standardized Data Interface](Standardized-Data-Interface), [Data-object and Field Reference](Data-Object-and-Field-Reference), and [ERP/MES Data Mapping](ERP-MES-Data-Mapping-Guide).

## Data and feedback: analysis must return to decisions

NIST smart-manufacturing research describes a feedback loop that models, senses, transmits, analyzes, communicates, and acts on data. It also identifies tool selection, input-data management, and system integration as barriers, especially for smaller manufacturers. DecisioWorks addresses this scope through standard actions, result analysis, and planning linkage.

## Trustworthy AI use: callable does not mean unaccountable

The NIST AI RMF identifies validity, reliability, safety, transparency, explainability, and accountability among trustworthiness characteristics. DecisioWorks can let an AI Agent inspect capabilities, assemble recipes, and assist analysis, while licenses, resource limits, execution records, and human confirmation remain controlled.

## Adoption: unified data and planning skills remain practical constraints

Deloitte's 2025 survey of 600 manufacturing executives reports that 54% use a unified data model and 46% face moderate-to-significant challenges filling planning and scheduling roles. These figures do not prove any product outcome; they show why data standards, planning capability, and adoption mechanisms remain important.

## Sources

- [ISA-95 Series of Standards](https://www.isa.org/standards-and-publications/isa-standards/isa-95-standard)
- [NIST: Data Analytics for Smart Manufacturing Systems](https://www.nist.gov/programs-projects/data-analytics-smart-manufacturing-systems)
- [NIST AI Risk Management Framework 1.0](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10)
- [Deloitte 2025 Smart Manufacturing and Operations Survey](https://www2.deloitte.com/us/en/insights/industry/manufacturing/2025-smart-manufacturing-survey.html)
