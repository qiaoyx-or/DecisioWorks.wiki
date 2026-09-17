[English](Data-Object-and-Field-Reference) | **简体中文**

> 适用于 DecisioWorks v1.4.0。字段类型和必填要求应以当前数据模板及校验器为准。

# 数据对象与字段参考

标准化数据接口先表达业务对象和关系，再处理来源系统字段。下面是主要字段的语义参考，具体类型、可空性和默认值按所用模板版本核对。字段存在、关系有效、模型采用以及得到可行方案，是不同的检查结论。

## 时间、需求与制品

逐字段定义、类型与空值说明见[完整字段参考](Interface-Fields-zh-CN)；业务语义与配置练习见[标准化数据接口语义详解](Interface-Guide-zh-CN)。本页保留常用字段的快速查询入口。

| 对象.字段 | 含义 | 口径或检查 |
|---|---|---|
| `time_unit.id` | 时间单元标识 | 被交期、产能、齐套和结果共同引用 |
| `time_unit.offset` | 相对计划起点的顺序偏移 | 与主键分开，不能将编号差直接当分钟数 |
| `time_unit.scale` | 时间单元长度，单位秒 | 小时为3600秒；工作日窗口可按已说明班制配置 |
| `time_unit.status` | 1正常、0不可用、-1特殊或可选 | 可选时段的采用方式由计划配置说明 |
| `product.code/name` | 制品编码与名称 | 编码在场景内保持稳定 |
| `product.property_1..3` | 业务属性槽位 | 通过映射定义颜色、型号、模具或产品族等含义 |
| `order_info.priority` | 订单头优先级 | 不能替代明细交期和规则 |
| `order_item.product` | 需求制品 | 必须能解析到 `product` |
| `order_item.delivery_time` | 交付时间单元 | 必须能解析到 `time_unit` |
| `order_item.number` | 需求数量 | 应为有效非负业务数量 |
| `order_info.created_at` | 订单创建时间戳 | 保留来源时间，不代替交期时间单元 |
| `product.vin` | 所属成品的唯一编码 | 与装配数量、物料消耗关系分别表达 |

属性机制可以扩展到多个维度。`property_1..3`是当前模板的三个实例，引用相应属性记录，不直接存储颜色等文本。属性的`name/code/value/is_key`分别表达名称、编码、值和关键属性标识；规则采用某属性时，还要确认它已被加载和映射。

## 工艺与产能

| 对象.字段 | 含义 | 口径或检查 |
|---|---|---|
| `process_route.product` | 路线所属制品 | 一个制品可有一条或多条候选路线 |
| `process.route` | 工序所属路线 | 必须指向有效路线 |
| `process.operation_number` | 路线内工序编号 | 路线内唯一，与执行顺序分开 |
| `process.seqno` | 工序顺序数 | 相同值不规定先后；是否可并行还取决于资源等条件 |
| `process_adaptor.process/workcenter` | 工序可执行资源 | 连接工艺与工作中心 |
| `process_adaptor.productivity` | 离散单次产出；连续加工的单位时间产出 | 明确件/次、升/小时等量纲及所选能力的解释 |
| `process_adaptor.processing_time/setup_time` | 标准加工时长/工艺切换时长 | 当前接口按秒；首次准备和重复切换分别说明，避免重复计时 |
| `process_adaptor.batch_size` | 按批加工的产出数量 | 离散场景应为单次出件数的整数倍；需求不必天然为整批 |
| `process_adaptor.OEE` | 设备综合效率 | 当前模板默认100，按百分数使用；说明损失在哪一层计入 |
| `process_adaptor.wip_buffer_size` | 在制品缓存容量 | 明确容量单位、默认值及具体模型如何使用 |
| `process_adaptor.binding` | 共同加工关系 | 与共享资源竞争、物料依赖分别解释 |
| `capacity.used` | 已占用或不可用比例，包括按约定计入的维护 | 范围0至1；不是本次计划结果的利用率 |
| `workcenter.parallelism/station_count` | 并行能力与工位数 | 不应与产能记录重复计算 |
| `workcenter.parent_id` | 父工作中心 | 支持组织层级、属性继承、分层规则与汇总分析；不额外增加产能 |
| `workcenter.equipping_time` | 工作中心配置准备时间 | 与工艺切换时间分别定义核算范围 |
| `shared_resource.binding/to` | 共享资源工作中心/依赖它的工作中心 | 共享资源有自己的产能日历；同一资源的多条依赖不产生多份能力 |

完整产能数量表达为`scale×(1−used)×|status|`。正常时段可简写为`scale×(1−used)`；可选时段保留可用量表达，但是否采用还需计划策略确认。时间粒度按计划层级和执行需要选择，同时权衡精度、计算规模与调整弹性。

## 工序级物料与齐套

| 对象.字段 | 含义 | 口径或检查 |
|---|---|---|
| `ingredient.process` | 消耗物料的工序 | 工序级 BOM 的关键关联 |
| `ingredient.material` | 所需物料 | 必须能解析到 `material` |
| `ingredient.number` | 按已声明工序产出单位计算的物料单耗 | 与产出量相乘；不能与加工次数混用 |
| `kitting_information.time_unit` | 物料可用时间 | 与计划采用相同时间坐标 |
| `kitting_information.number` | 时点上的就绪或可用数量 | 区分增量输入、累计供给和库存余额，按运行链路进行明确投影 |
| `material.substitute` | 替代关系 | 启用前确认替代范围和优先级 |
| `material.binding` | 物料依赖与配套选型关系 | 与替代料分组分别说明 |
| `material.vendor/extend` | 供应商/预留扩展信息 | extend可用于供应商优先级，不固定为外键 |
| `inventory_limit.upper_bound_acc/lower_bound_acc` | 累计入库数量上下限 | 由期初库存、收支与库容要求推导，不是期末库存余额 |
| `inventory_limit.binding/urgency` | 库存共用标记/紧迫性 | 明确共用单位、容量分配及优先规则 |

## 结果

`planning_result`以`workcenter`、`time_unit`、`process`和`number`表达工序级结果。`number`为产出数量，不是加工次数；不同工序的数量不能直接相加作为成品交付量。`value_1..3`为预留字段，圈次和圈内位置是其中的场景用法。

演示页本次运行的结果在求解前为空，完成后更新；样例数据库中可能保留历史结果，不能冒充本次运行。标准化结果可用于下一轮输入，当前默认结果派发保留来源业务库，使用独立结果输出；明确配置回写时，应保留数据与结果版本。

## 最小关系检查

订单制品存在；制品有路线；路线有合法工序顺序；工序有可执行工作中心；启用物料约束时，工序级需求连接到对应物料与时间；所有时间与数量字段单位明确。不同名称的字段通过显式映射对应，不能通过改字段含义来适配场景。

统一用语见[术语表](Glossary-zh-CN)；配置关系见[标准化数据接口](Standardized-Data-Interface-zh-CN)。
