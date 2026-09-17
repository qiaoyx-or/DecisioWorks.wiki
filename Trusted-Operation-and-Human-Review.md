**English** | [中文](Trusted-Operation-and-Human-Review-zh-CN)

> Applies to DecisioWorks v1.4.0

# Trusted Operation and Human Review

Trust comes from versioned input, bounded parameters, recorded fitness-for-purpose, object-level output, and accountable approval, not from an “AI” or “optimal” label.

## Before a run

Confirm data version, horizon, unit, source, relationship closure, constraints, objective directions, rule conflicts, authorized runtime limits, decision owner, and evaluation measures.

## During a run

Retain recipe, capability version, solver configuration, timestamps, and status. Return stable error codes for data, licensing, parameter, and runtime failures. Public responses should provide a diagnostic ID and the minimum redacted guidance required for action. Distinguish a time limit reached, no feasible solution found, proven infeasibility, and empty output, and check whether a usable candidate exists.

## After a run

Drill aggregate measures down to work centers, orders, products, operations, or time units. Audit objective direction, units, weighted values, and physical quantities. Compare baseline and adjusted runs and retain the human reason for accepting, rejecting, or modifying a result.

## Decisions that require accountable approval

Capacity changes, overtime, outsourcing, customer commitments, material substitution, inventory policy, and bottleneck intervention affect contracts, cost, quality, workforce, cash flow, and responsibility. The system can assess impact and produce candidates; accountable people and organizations approve execution.

## Trusted AI Agent access

An AI Agent may read documentation, prepare mappings, select standard actions, draft configurations, and explain results. It should call only registered capabilities and allowed parameters, expose critical input and configuration, retain status and evidence, route high-impact actions to human review, and stop safely on failure.

## Fitness-for-purpose record

Each scenario should retain data scope, assumptions, enabled constraints, objectives, known limitations, and failure conditions. Maintain where the model is reliable and when revalidation is required alongside the result.

Continue with [Security and Support](Security-and-Support) and [Results, Evidence, and Feedback](Results-Evidence-and-Feedback).
