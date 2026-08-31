**English** | [中文](Controlled-Solving-and-Engine-Adapters-zh-CN)

> Applies to DecisioWorks v1.4.0

# Controlled solving and engine adapters: keeping algorithms aligned with the decision problem

A solver searches within variables, constraints, and objectives. It does not know why delivery matters, which tasks must remain stable, or who approved a shop-floor rule. `engine_adapters` translates DecisioCore business expressions into explicit GOCK calls and returns normalized status and result semantics.

The adapter selects an engine, assembles business objects, maps structural constraints and objective materials, validates runtime resources, normalizes timeout/infeasibility/license/runtime states, and restores model output to analyzable business structures.

Controlled execution means every run has explicit input, objectives, rules, resource allocation, authorization scope, and final status. This preserves algorithmic capability while enforcing authorization and preventing arbitrary solver arrays from being interpreted as business conclusions.

| Phase | Control point |
|---|---|
| Before | Dataset readiness, engine type, objective direction, rule validity, resource limits |
| During | Request ID, action status, duration, cancellation or timeout |
| After | Candidates, selected solution, result shape, objective direction, analysis material |

Thread count and maximum solve time depend on edition, license level, and runtime policy. A timeout has its own runtime meaning: it may return a feasible incumbent or may end without a feasible solution. Those states must remain distinct.

Stable actions and capability metadata isolate upper layers from model changes. New variables or solver strategies can remain inside the adapter and GOCK when the external contract is stable. Likewise, a new business rule should enter data, objectives, or rule control before mapping to the engine, rather than modifying the solver kernel directly.
