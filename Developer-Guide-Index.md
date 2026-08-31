**English** | [中文](Developer-Guide-Index-zh-CN)

> Applies to DecisioWorks v1.4.0

# Developer Guide Index

Recommended reading order:

1. [Architecture Overview](Architecture-Overview)
2. [Component Responsibilities](Component-Responsibilities)
3. [Standardized Data Interface](Standardized-Data-Interface)
4. [Standard Actions and Orchestration](Standard-Actions-and-Orchestration)
5. [Objectives and Rule Control](Objectives-and-Rule-Control)
6. [Controlled Solving and Engine Adapters](Controlled-Solving-and-Engine-Adapters)
7. [Results, Evidence, and Feedback](Results-Evidence-and-Feedback)
8. [ERP/MES Data Mapping Guide](ERP-MES-Data-Mapping-Guide)

Prefer capability registration, standard actions, and adapter interfaces when extending the project. New data objects require semantics and relationship validation. New runtime capabilities require states, errors, audits, and regression tests.

## Principles for extension

Before extending DecisioWorks, identify whether the change belongs to data, actions, objectives, rules, planning linkage, model adapters, or presentation, then work in the responsible module. New capabilities should define inputs and outputs, errors, audit evidence, a minimal example, and test boundaries together.

This approach lets partners implement their own mappings, business capabilities, orchestration recipes, and user experiences while continuing to reuse existing GOCK and DecisioCore capabilities.

Start with [Component Responsibilities](Component-Responsibilities), [Standard Actions and Orchestration](Standard-Actions-and-Orchestration), and [Controlled Solving and Engine Adapters](Controlled-Solving-and-Engine-Adapters).

## Reference pages

- [Data-object and field reference](Data-Object-and-Field-Reference)
- [Actions, recipes, and execution reference](Actions-Recipes-and-Execution-Reference)
- [Runtime status, errors, and limits reference](Runtime-Status-Errors-and-Limits-Reference)
