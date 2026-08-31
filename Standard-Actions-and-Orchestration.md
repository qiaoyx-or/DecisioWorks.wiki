**English** | [中文](Standard-Actions-and-Orchestration-zh-CN)

> Applies to DecisioWorks v1.4.0

# Standard Actions and Orchestration

Standard actions divide production decision work into stable business steps: data acquisition, constraint parsing, objective construction, solution generation, solution selection, result evaluation, and execution output.

A recipe is an orchestration configuration describing actions, parameters, and execution order for a scenario. Pipelines, directed acyclic graphs, and finite-state machines can manage dependencies, state transitions, failure handling, and audit evidence.

Web pages, scripts, and AI Agents can therefore reuse the same registered actions and execution states. Scenario changes are expressed through data, parameters, and action composition rather than duplicated systems.

## The pain point it solves

When every scenario rewrites its invocation logic, workflows become tightly coupled to project code, making testing, reuse, and AI access difficult. Standard actions turn stable capabilities into execution units with explicit inputs, outputs, states, and errors.

## Standard action chain

Data acquisition → constraint parsing → objective construction → solution generation → solution selection → result evaluation → execution dispatch.

A recipe, meaning a scenario execution specification, selects actions, parameters, and dependencies. Pipelines suit sequential flows, directed acyclic graphs suit dependency orchestration, and finite-state machines suit state-driven processes.

## Differentiated value

Scenario changes can be handled by recomposing actions and parameters. Web, scripts, and AI Agents reuse the same execution chain, while audit records preserve the inputs, configuration, and outcome of each step.
