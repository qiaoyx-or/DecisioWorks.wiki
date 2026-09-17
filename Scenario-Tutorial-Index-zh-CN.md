[English](Scenario-Tutorial-Index) | **简体中文**

> 适用于 DecisioWorks v1.4.0

# 场景学习指南

本页按“输入数据、约束配置、处理流程、输出结果、业务解释、调整重算”组织学习材料。当前 Wiki 提供一条完整演练路径，并将数据、计划、排程和验证主题连接成可执行的学习顺序。

## 第一阶段：完成一次完整运行

实际运行前，可以先从[学习中心](https://github.com/qiaoyx-or/decisioworks/wiki/Learning-Center-zh-CN)阅读案例并完成练习，尤其是[专题 D：从真实记录读懂计划](https://github.com/qiaoyx-or/decisioworks/wiki/Learning-Topic-D-Read-Real-Planning-Cases-zh-CN)。课程区分教学算例与已有运行记录，并提供配置说明和工作表。

1. [快速开始](Quick-Start-zh-CN)：启动 Web 驾驶舱并完成首次检查。
2. [端到端场景演练](End-to-End-Scenario-Walkthrough-zh-CN)：选择 SolverReady 数据集，完成基线、调整和重算。
3. [价值验证与采用框架](Value-Validation-and-Adoption-Framework-zh-CN)：把运行结果转成 Go、Adjust 或 Stop 判断。

## 第二阶段：理解输入和约束

- [标准化数据接口](Standardized-Data-Interface-zh-CN)：理解订单、制品、工艺、产能、物料和时间关系。
- [ERP/MES 数据映射指南](ERP-MES-Data-Mapping-Guide-zh-CN)：将现有系统数据映射为可计算业务。
- [数据准备与校验](Data-Readiness-and-Validation-zh-CN)：区分字段可读、关系闭合和 SolverReady。
- [目标与规则控制](Objectives-and-Rule-Control-zh-CN)：区分结构约束、目标偏好和现场规则。

## 第三阶段：理解结果和联动

- [计划与排程](Planning-and-Scheduling-Overview-zh-CN)：理解不同计划层级的职责和衔接。
- [结果、证据与反馈](Results-Evidence-and-Feedback-zh-CN)：从总指标下钻到订单、工作中心和任务。
- [可信运行与人工复核](Trusted-Operation-and-Human-Review-zh-CN)：明确自动运行与人工确认的边界。

## 主题覆盖状态

| 主题 | 当前入口 | 状态 |
|---|---|---|
| 端到端基线与重算 | 端到端场景演练 | 已发布 |
| 主生产计划与作业排程 | 计划与排程、场景实验台 | 已有说明与 SolverReady 数据集 |
| 工序级 BOM 与齐套 | 标准化数据接口、场景实验台 | 已有说明与 SolverReady 数据集 |
| 共享资源、设备维护与班制 | 场景实验台、数据表字段说明 | 持续补充专题教程 |
| 计划联动与扰动响应 | 计划与排程、结果与反馈 | 持续补充专题教程 |

## 阅读结果应回答什么

完成一次学习后，读者应能说明：输入了哪些业务数据，哪些约束和目标生效，运行过程如何组织，输出结果怎样解释，调整带来了什么收益和代价，以及哪些判断仍需企业人员确认。

## 真实样例路径

- [冲压计划案例](Stamping-Planning-Case-Walkthrough-zh-CN)：订单、产能、工艺级物料与齐套进入车间计划。
- [注塑排程案例](Injection-Molding-Scheduling-Case-Walkthrough-zh-CN)：业务属性、批量检查与切换规则进入循环序列排程。
