**English** | [简体中文](Glossary-zh-CN)

> Applies to DecisioWorks v1.4.0

# Glossary

| Term | Meaning |
|---|---|
| APS | Advanced Planning and Scheduling for production plans, resources, and operation sequences. |
| GOCK | The model and optimization layer that produces plans within explicit data, constraints, and objectives. |
| DecisioCore | The production-decision layer connecting data, objectives, rules, solving, analysis, and feedback. |
| DataSets | Industry scenarios and standardized data-interface instances. |
| Web Cockpit | The Web interface for inspecting data, configuration, execution, results, and evidence. |
| Recipe | A reusable orchestration configuration describing actions, parameters, dependencies, and execution order. |
| Standard Action | A basic execution unit with explicit input, output, state, error, and audit semantics. |
| Capability Registry | The mechanism used to discover, select, and invoke registered capabilities. |
| SolverReady | A state in which data, relationships, constraints, and required objectives satisfy solving-entry requirements. |
| Baseline Run | A complete run retained before adjustment for later comparison. |
| Rerun | A new run after changing a limited set of objectives, rules, or resource settings. |
| Structural Constraint | A constraint expressed by business facts such as routes, capacity, calendars, shifts, and BOM. |
| Objective Preference | A governed preference for delivery, load, inventory, waiting, changeovers, or another outcome. |
| Shop-floor Rule | An explicit control derived from operating experience, bottlenecks, priorities, or management agreement. |
| `objective_system` | The module governing objective items, direction, weight, scope, and audit information. |
| `marginal_control` | The module expressing shop-floor rules, bottlenecks, priorities, and experience-based controls. |
| `planning_system` | The module organizing plan deviations, signals, releases, and cross-cycle linkage. |
| PlanBias | A plan-deviation value representing demand, capacity, material, or execution impacts. |
| PlanSignal | A signal translating deviations into objective, rule, release, or scheduling candidates. |
| Release Package | A standard input containing confirmed tasks and conditions ready for downstream scheduling or execution. |
| Objective Material | A record of objective direction, unit, object granularity, and calculation semantics used for execution and audit. |
| Controlled Solving | Model execution within explicit data, constraints, objectives, rules, resource limits, and authorization scope. |
| Operation-level BOM | A material structure that binds demand to a specific operation and required time rather than only to total product quantity. |
| Material Readiness | Whether a task has the required materials at the specified operation and time position. |
| Computable Business Semantics | Data whose objects, relationships, units, and constraints can enter an executable decision chain. |
