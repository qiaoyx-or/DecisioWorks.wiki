[English](Glossary) | **简体中文**

> 适用于 DecisioWorks v1.4.0

# 术语表

| 术语 | 含义 |
|---|---|
| APS | 高级计划与排程，用于组织生产计划、资源分配和作业顺序。 |
| GOCK | DecisioWorks 的模型与优化能力层，在明确数据、约束和目标内形成计划。 |
| DecisioCore | 组织数据、目标、规则、求解、分析与反馈的生产决策能力层。 |
| DataSets | 行业场景与标准数据接口实例集合。 |
| Web Cockpit | 展示数据、配置、运行过程、结果和证据的 Web 驾驶舱。 |
| Recipe / 能力编排配方 | 描述动作、参数、依赖和执行顺序的可复用运行配置。 |
| Standard Action / 标准动作 | 具有明确输入、输出、状态、异常和审计信息的基本执行单元。 |
| Capability Registry / 能力注册 | 让运行时发现、选择和调用已登记能力的机制。 |
| SolverReady | 数据、关系、约束和必要目标已经满足求解入口要求。 |
| Baseline Run / 基线求解 | 在调整前保留的一次完整运行，用于后续比较。 |
| Rerun / 调整重算 | 修改少量目标、规则或资源配置后重新运行并比较结果。 |
| Structural Constraint / 结构约束 | 由工艺、产能、日历、班制、BOM 等业务事实表达的约束。 |
| Objective Preference / 目标偏好 | 对交付、负荷、库存、等待或切换等结果方向的可治理选择。 |
| Shop-floor Rule / 现场规则 | 来自现场经验、瓶颈、优先级或管理共识的显式控制要求。 |
| `objective_system` | 管理目标项、方向、权重、范围和审计信息的模块。 |
| `marginal_control` | 表达现场规则、瓶颈、优先级和经验控制的模块。 |
| `planning_system` | 组织计划偏差、信号、释放和跨周期联动的模块。 |
| PlanBias | 计划偏差量，用于表达需求、产能、物料或执行变化造成的影响。 |
| PlanSignal | 计划信号，把偏差转为目标、规则、释放或排程候选。 |
| Release Package / 计划释放包 | 将已经确认、可进入下游排程或执行的任务与条件组织成标准输入。 |
| Objective Material / 目标材料 | 记录目标计算方向、单位、对象粒度与语义口径，供运行和审计使用。 |
| Controlled Solving / 受控求解 | 在明确数据、约束、目标、规则、资源限制和授权范围内运行模型。 |
| Operation-level BOM / 工序级 BOM | 将产品物料总量进一步绑定到具体工序和使用时点。 |
| Material Readiness / 物料齐套 | 判断任务在指定工序和时间位置是否具备所需物料。 |
| Computable Business Semantics / 业务可计算 | 数据不仅字段可读，而且对象、关系、单位和约束能够进入计算链路。 |
