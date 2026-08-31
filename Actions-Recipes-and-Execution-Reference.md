**English** | [简体中文](Actions-Recipes-and-Execution-Reference-zh-CN)

> Applies to DecisioWorks v1.4.0

# Actions, recipes, and execution reference

A standard action states what to do, a capability handler implements it, and a recipe selects capabilities, parameters, and order for a scenario.

| Action | Key output | Status |
|---|---|---|
| `data_acquisition` | `business_data`, contract metadata | Implemented |
| `constraint_parsing` | Prepared engine and constraints | Implemented |
| `objective_construction` | Objective system and governed weights | Implemented |
| `solution_generation` | Planning result and candidates | Implemented |
| `solution_selection` | `best_solution` | Implemented |
| `solution_evaluation` | `production_analysis` | Implemented |
| `execution_dispatch` | Optional standalone artifact | Implemented; otherwise skipped |
| `impact_analysis` | Impact report, biases, and signals | Implemented |
| `local_adjustment` | Solver-independent local constraints | Implemented |
| `disturbance_detection` | Disturbance list | Planned |
| `collaborative_reconstruction` | Coordinated candidates | Planned |

Planned actions must not be presented as completed capabilities.

Recipe fields are `recipe_version`, `name`, `purpose`, `register`, `pipeline`, `context`, `expected_outputs`, and `safety`. Registered functions and actions must resolve; paths remain release-relative; natural-language expected outputs still require executable tests.

`DecisionContext.inputs` holds requests, `derived` reusable intermediate material, `constraints` structured rules, `solutions` and `best_solution` alternatives, and `metadata/history` execution and audit information.

Pipeline supports linear flows, DAG dependency-aware branches, and FSM bounded state-driven response. Failures return a controlled `failed` result. Result dispatch supports only an explicitly configured standalone JSON file and leaves `data.db` unchanged.
