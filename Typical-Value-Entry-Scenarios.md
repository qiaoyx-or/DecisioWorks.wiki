**English** | [简体中文](Typical-Value-Entry-Scenarios-zh-CN)

> Applies to DecisioWorks v1.4.0

# Typical Value Entry Scenarios: Start from the Existing Foundation

A production-decision initiative can begin with the clearest current problem. The first cycle should produce reviewable deliverables and support a concrete choice: improve data, validate a model, enhance an existing system, adjust operating rules, or defer expansion.

## Six common entry scenarios

| Current condition | First cycle | Value created | Next decision |
|---|---|---|---|
| Data is fragmented and relationships are unclear | Organize business objects, field mappings, units, and relationships | A production-decision data asset and a visible gap list | Whether the data can enter modeling |
| Basic data exists, but the implementation path and ROI are unclear | Select a bounded scenario, freeze a baseline, solve, adjust, and rerun | Investment evidence, problem boundaries, and run results | Expand, adjust, or stop |
| ERP, MES, or WMS exists, while planning still depends on manual work | Map current data to planning, scheduling, or material-readiness objects | A visible gap between transaction systems and decision capability | Enhance the current system or add a capability layer |
| APS is deployed, but planners frequently correct its output | Inspect data, objectives, rules, constraints, and feedback | The location and impact of manual corrections | Repair the chain, narrow the scope, or rebuild a local capability |
| A consulting or software partner has customer scenarios but lacks reusable decision capabilities | Use a redacted sample for capability integration and joint validation | Operational evidence and a reusable template | Build a joint solution or industry template |
| A usable model must keep adapting to change | Retain versions, configurations, deviations, and reviews | Templates, governed rules, and feedback mechanisms | Expand scenarios and establish ongoing operation |

## Scenario A: Creating a data asset already delivers value

This scenario fits manufacturers whose data exists across business systems, spreadsheets, and personal knowledge. The first cycle establishes stable business objects, relationships, units, and quality states, together with mappings, samples, validation reports, and ownership.

The deliverables show what current data can express, which relationships remain open, which assumptions require business confirmation, and what can be reused by later systems and models. See [Production-Decision Data Assets](Production-Decision-Data-Assets) for the detailed path.

## Scenario B: Basic data exists, but implementation and ROI remain unclear

This scenario fits manufacturers with orders, routes, resources, and calendars but no clear starting point for APS, scheduling optimization, or a broader production-decision initiative.

Select one line, bottleneck, order family, or planning period. Retain the current plan and manual corrections as the baseline. Then complete mapping, constraint confirmation, objective configuration, baseline solving, and an adjusted rerun.

ROI assessment should use an agreed scope and evaluation period and retain at least:

- current manual effort, waiting, rework, and planning-adjustment cost;
- baseline delivery, load, inventory, changeover, or stability measures;
- data preparation, licensing, integration, training, and maintenance effort;
- affected business objects, operating risk, and user acceptance;
- reusable data, configuration, and process deliverables available for expansion.

The first cycle turns “is this worth building?” into a decision with data, scope, and ownership. A generic benefit percentage cannot replace the manufacturer's own baseline and review.

## Scenario C: ERP, MES, or WMS exists, while production decisions remain weak

Transaction and execution systems retain business facts. Production decisions must organize those facts into demand, capacity, routes, materials, time, objectives, and rules. A first cycle can begin with source-field mapping and validate one planning, scheduling, or material-readiness scenario.

The evidence shows whether the main gap lies in semantics, relationships, rule expression, solving capability, or result adoption, providing a clear interface and responsibility model for enhancing the current systems.

## Scenario D: APS is live, but output repeatedly returns to manual correction

Manual corrections leave useful evidence: orders that are repeatedly moved, resources that stay overloaded, material conditions missing from plans, objectives that conflict with shop-floor trade-offs, and adjustments that never return to the next cycle.

DecisioWorks can reconstruct input, rules, execution, and evidence for a bounded problem and compare the system output, manual adjustment, and resulting constraint state. The goal is to locate the broken link and decide whether to repair data, adjust objectives, add rules, change release logic, or narrow model responsibility.

## Scenario E: Partners need to turn a proposal into operational evidence

Consultancies, ERP/MES vendors, system integrators, and industry-software partners often already hold customer relationships, domain understanding, and delivery capability. Standard interfaces, capability orchestration, model adapters, and analysis can turn recommendations or product concepts into runnable samples, comparative results, and industry templates.

The first joint validation should identify the partner-system entry point, redacted sample, invoked capability, result definition, and delivery responsibility. Validated mappings, configurations, and flows can then be reused under the parties' agreed terms.

## Scenario F: Existing capability must keep adapting

Order mix, routes, equipment state, material supply, and management objectives continue to change. Stable use requires retained data versions, objective configurations, site rules, runtime state, human decisions, and result feedback so each change reaches the responsible layer.

Validated knowledge can accumulate as data templates, rule configurations, orchestration recipes, model adapters, and review records. The system can then adapt on top of its existing foundation instead of restarting with every change.

## Choosing the first step

Prefer a scenario with a clear business question, available data, an accountable owner, object-level measures, and an agreed evaluation period. A well-bounded first cycle makes data value, capability gaps, and the next investment easier to judge.

Continue with [Production-Decision Data Assets](Production-Decision-Data-Assets), [Value Validation and Adoption Framework](Value-Validation-and-Adoption-Framework), and [Partner Onboarding and Integration](Partner-Onboarding-and-Integration).
