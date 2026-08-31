**English** | [简体中文](Data-Object-and-Field-Reference-zh-CN)

> Applies to DecisioWorks v1.4.0. Current templates and validators remain authoritative for type and required-field rules.

# Data-object and field reference

The standardized interface models business objects and relationships before source-system columns.

## Time, demand, and products

| Object.field | Meaning | Validation |
|---|---|---|
| `time_unit.id/offset/scale` | Shared time coordinate | Used by due dates, capacity, kitting, and results |
| `product.code/name` | Stable product identity | Code remains stable within a scenario |
| `product.property_1..3` | Mapped business attributes | Define color, model, mold, family, or another real meaning |
| `order_item.product` | Demanded product | Resolves to `product` |
| `order_item.delivery_time` | Due time unit | Resolves to `time_unit` |
| `order_item.number` | Demand quantity | Valid nonnegative business quantity |

## Routing and capacity

| Object.field | Meaning | Validation |
|---|---|---|
| `process_route.product` | Product owning the route | Supports one or more candidate routes |
| `process.route/seqno` | Route membership and sequence | Ordered without semantic conflict |
| `process_adaptor.process/workcenter` | Executable resource mapping | Connects an operation to a work center |
| `productivity` | Production rate | Uses compatible time and quantity units |
| `processing_time/setup_time` | Processing and setup duration | Requires an explicit time unit |
| `batch_size` | Batch or multiple rule | Checked against demand and productivity |
| `capacity.used` | Existing utilization | Ratio from 0 to 1 |

## Operation-level material and kitting

`ingredient.process` and `ingredient.material` form the operation-level BOM. `ingredient.number` gives per-operation demand. `kitting_information.time_unit/material/number` expresses available quantity on the shared time coordinate. Substitute scope, priority, and inventory limits require explicit scenario semantics.

## Results

`planning_result` carries `workcenter`, `time_unit`, `process`, and `number`; `value_1..3` require an explicit mapping. The table may be empty before solving and updated by the result chain afterward. Default result dispatch leaves the standard business database unchanged.
