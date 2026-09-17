[English](Actions-Recipes-and-Execution-Reference) | **简体中文**

> 适用于 DecisioWorks v1.4.0

# 标准动作、配方与执行参考

标准动作描述“做哪一步”，能力处理器负责实现，能力编排配方（recipe）声明一个场景需要哪些动作、参数和顺序。

## 标准动作

| 动作 | 关键输入 | 关键输出 | 状态 |
|---|---|---|---|
| `data_acquisition` | `source`、类型、校验配置 | `business_data`、数据接口规范元数据 | 已实现 |
| `constraint_parsing` | 业务数据、`engine_type` | 生产引擎、结构化约束 | 已实现 |
| `objective_construction` | 目标项、方向、权重 | 目标系统、原始与治理后权重 | 已实现 |
| `solution_generation` | 生产引擎、求解参数 | 计划结果、候选方案 | 已实现 |
| `solution_selection` | 候选方案 | `best_solution` | 已实现 |
| `solution_evaluation` | 计划结果、业务数据 | `production_analysis` | 已实现 |
| `execution_dispatch` | 可选独立结果文件 | 派发记录 | 已实现；未配置时跳过 |
| `impact_analysis` | 计划报告、规则或共识 | 影响报告、偏差与信号 | 已实现 |
| `local_adjustment` | 明确规则和调整项 | 与求解器解耦的局部约束 | 已实现 |
| `disturbance_detection` | 事件或状态变化 | 扰动列表 | 规划中 |
| `collaborative_reconstruction` | 局部决策 | 协同候选方案 | 规划中 |

标记为“规划中”的动作尚未提供可调用实现。编写可执行配方时，应选择已实现并已注册的动作。

## 配方顶层字段

| 字段 | 用途 | 检查重点 |
|---|---|---|
| `recipe_version` | 配方结构版本 | 与产品发行版本分别管理 |
| `name/purpose` | 稳定标识和业务目的 | 名称可识别，说明清楚对应的业务任务 |
| `register` | 注册能力函数 | 点分路径必须存在且可调用 |
| `pipeline` | 标准动作顺序 | 动作已注册并可解析 |
| `context.inputs` | 数据、生产、目标和规则配置 | 使用发行目录相对路径 |
| `expected_outputs` | 面向人和 Agent 的验收声明 | 仍需测试真正执行断言 |
| `safety` | 持久化与运行说明 | 不能替代代码安全控制 |

## DecisionContext 写入位置

- 原始请求和配置写入 `inputs`；
- 可复用中间材料写入 `derived`；
- 结构化规则写入 `constraints`；
- 候选与选中方案写入 `solutions`、`best_solution`；
- 运行、审计和诊断信息写入 `metadata` 与 `history`。

## 执行方式

Pipeline 用于线性计划和排程；DAG 用于依赖明确的并行分支；FSM 用于状态驱动且需要限制循环次数的响应流程。动作失败应返回规范 `failed` 结果，不能让未处理异常穿透整条链路。

## 持久化规则

结构数据来自标准接口。只有显式配置的独立 JSON 结果文件可以由 `execution_dispatch` 写出，不能把 `data.db` 设置为结果写回目标。
