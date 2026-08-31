[English](Data-Object-and-Field-Reference) | **简体中文**

> 适用于 DecisioWorks v1.4.0。字段类型和必填要求应以当前数据模板及校验器为准。

# 数据对象与字段参考

标准数据接口先表达业务对象和关系，再处理来源系统字段。下面列出进入计划、排程和分析链路的主要对象。

## 时间、需求与制品

| 对象.字段 | 含义 | 口径或检查 |
|---|---|---|
| `time_unit.id` | 时间单元标识 | 被交期、产能、齐套和结果共同引用 |
| `time_unit.offset` | 相对时间位置 | 与 `scale` 共同解释时间 |
| `time_unit.scale` | 时间尺度 | 需与场景说明保持一致 |
| `product.code/name` | 制品编码与名称 | 编码在场景内保持稳定 |
| `product.property_1..3` | 业务属性槽位 | 通过映射定义颜色、型号、模具或产品族等含义 |
| `order_info.priority` | 订单头优先级 | 不能替代明细交期和规则 |
| `order_item.product` | 需求制品 | 必须能解析到 `product` |
| `order_item.delivery_time` | 交付时间单元 | 必须能解析到 `time_unit` |
| `order_item.number` | 需求数量 | 应为有效非负业务数量 |

## 工艺与产能

| 对象.字段 | 含义 | 口径或检查 |
|---|---|---|
| `process_route.product` | 路线所属制品 | 一个制品可有一条或多条候选路线 |
| `process.route` | 工序所属路线 | 必须指向有效路线 |
| `process.seqno` | 工序顺序 | 同一路线内应可排序且无语义冲突 |
| `process_adaptor.process/workcenter` | 工序可执行资源 | 连接工艺与工作中心 |
| `process_adaptor.productivity` | 生产率 | 与数量和时间单位一致 |
| `processing_time/setup_time` | 加工与准备时间 | 必须注明时间单位 |
| `batch_size` | 批量或批量倍数 | 与需求数量、生产率共同校验 |
| `OEE` | 设备综合效率 | 取值范围和是否启用由场景说明 |
| `capacity.used` | 已占用产能比例 | 使用 0 到 1 的比例语义 |
| `workcenter.parallelism/station_count` | 并行能力与工位数 | 不应与产能记录重复计算 |

## 工序级物料与齐套

| 对象.字段 | 含义 | 口径或检查 |
|---|---|---|
| `ingredient.process` | 消耗物料的工序 | 工序级 BOM 的关键关联 |
| `ingredient.material` | 所需物料 | 必须能解析到 `material` |
| `ingredient.number` | 单位工序需求量 | 与计划数量形成总需求 |
| `kitting_information.time_unit` | 物料可用时间 | 与计划采用相同时间坐标 |
| `kitting_information.number` | 可用数量 | 与需求量使用一致单位 |
| `material.substitute` | 替代关系 | 启用前确认替代范围和优先级 |
| `inventory_limit.upper/lower_bound_acc` | 累计库存上下限 | 用于库存策略，不等同于当前库存快照 |

## 结果

`planning_result` 以 `workcenter`、`time_unit`、`process` 和 `number` 承载主要结果，`value_1..3` 只在明确映射后使用。结果表在求解前可以为空；求解后由结果链更新。标准业务数据库默认不作为结果写回目标。

## 最小关系检查

订单制品存在；制品有路线；路线有有序工序；工序有可执行工作中心；启用物料约束时，工序级需求可连接到物料可用量；所有时间与数量字段单位明确。
