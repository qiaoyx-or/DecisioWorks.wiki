**English** | [中文](End-to-End-Scenario-Walkthrough-zh-CN)

> Applies to DecisioWorks v1.4.0

# End-to-End Scenario Walkthrough

This walkthrough covers dataset inspection, baseline solving, controlled adjustment, rerun, and business review. All reported outcomes come from the selected dataset and its retained run output.

## 1. Select a SolverReady scenario

Read the business type, planning level, time unit, and decision objects. A dataset name alone is not evidence of fit.

## 2. Inspect the input

Review orders and due dates; products, routes, operations, and eligible work centers; capacity, shifts, maintenance, time units, and `used` ratios; operation-level BOM and readiness; and objective-material semantics.

Tables should report the real row count and support pagination. Field help explains meaning but does not replace source documentation.

## 3. Separate configuration types

- Structural constraints come from data, such as routes, capacity, shifts, and BOM.
- Objective preferences belong to `objective_system`.
- Shop-floor rules and bottleneck guidance belong to `marginal_control`.

Record value, allowed range, and unit for every adjustable parameter. Runtime limits may differ by edition or license level.

## 4. Run the baseline

Retain dataset ID, recipe, solver parameters, start and end time, status, and diagnostics. The planning-result table should be empty before execution and populated by the completed run.

## 5. Read the result

Start with feasibility, fulfillment, shortage, and load, then drill down to time units, work centers, products, orders, or jobs. Keep weighted objective values separate from physical business quantities.

## 6. Adjust and rerun

Choose the correct editing path, change only a few conditions at a time, and record why:

- Editable objective weights: change a weight within the displayed range and rerun. For fixed-objective scenarios, review the baseline first.
- Run parameters such as solving time and threads: use only the controls offered by the current page and respect scenario and license limits.
- Business rules, work centers or resource calendars: edit the relevant data or orchestration recipe, save a new version, then reload through the dataset's supported loading path. Read-only data tables do not provide these editing controls.

After rerunning, compare improvements, trade-offs, affected work centers or orders, structural effects, objective effects, and candidates for the next PlanBias or PlanSignal.

## 7. Produce a review record

Include input version, configuration delta, result delta, interpretation, human decision, open issues, and next action. Executability is more important than a generic “optimal” label.

Continue with [Value Validation and Adoption Framework](Value-Validation-and-Adoption-Framework) and [Web Cockpit Guide](Web-Cockpit-Guide).
