[English](Developer-Guide-Index) | **中文**

> 适用于 DecisioWorks v1.4.0

# 开发手册索引

建议开发者按以下顺序阅读和扩展：

1. [总体架构](Architecture-Overview-zh-CN)
2. [组件职责](Component-Responsibilities-zh-CN)
3. [标准化数据接口](Standardized-Data-Interface-zh-CN)
4. [标准动作与能力编排](Standard-Actions-and-Orchestration-zh-CN)
5. [目标与规则控制](Objectives-and-Rule-Control-zh-CN)
6. [受控求解与模型适配](Controlled-Solving-and-Engine-Adapters-zh-CN)
7. [结果、证据与反馈](Results-Evidence-and-Feedback-zh-CN)
8. [ERP/MES 数据映射指南](ERP-MES-Data-Mapping-Guide-zh-CN)

扩展时优先复用能力注册、标准动作和适配接口。新增数据对象应补充字段语义与关系校验；新增运行能力应补充状态、异常、审计和回归测试。

## 开发扩展的基本原则

扩展 DecisioWorks 时，应先判断变化属于数据、动作、目标、规则、计划联动、模型适配还是展示层，再进入对应模块。新增能力需要同时定义输入输出、异常信息、审计证据、最小示例和测试边界。

这种扩展方式让合作伙伴可以实现自己的数据映射、业务能力、编排配方和应用界面，同时继续复用 GOCK 与 DecisioCore 已有能力。

建议从 [组件职责](Component-Responsibilities-zh-CN)、[标准动作与能力编排](Standard-Actions-and-Orchestration-zh-CN) 和 [受控求解与模型适配](Controlled-Solving-and-Engine-Adapters-zh-CN) 开始。

## 可查阅参考

- [数据对象与字段参考](Data-Object-and-Field-Reference-zh-CN)
- [标准动作、配方与执行参考](Actions-Recipes-and-Execution-Reference-zh-CN)
- [运行状态、错误与资源限制参考](Runtime-Status-Errors-and-Limits-Reference-zh-CN)
