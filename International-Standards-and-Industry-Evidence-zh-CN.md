[English](International-Standards-and-Industry-Evidence) | **简体中文**

> 适用于 DecisioWorks v1.4.0

# 国际标准与行业证据映射

本页说明 DecisioWorks 的设计方向与国际制造业常见问题之间的对应关系；文中引用用于设计校准，不构成合规认证。

## 系统集成：从字段交换走向对象与职责清晰

ISA-95 以活动、对象、属性和系统间信息交换组织企业与制造控制系统集成，并将降低接口实施的风险、成本与错误作为目标。DecisioWorks 不声称替代 ISA-95；它在生产决策范围内进一步把订单、制品、工艺、工作中心、物料、时间和结果组织成可计算关系，帮助 ERP、MES、WMS 与决策能力之间建立稳定语义。

对应文档：[标准化数据接口](Standardized-Data-Interface-zh-CN)、[数据对象与字段参考](Data-Object-and-Field-Reference-zh-CN)、[ERP/MES 数据映射](ERP-MES-Data-Mapping-Guide-zh-CN)。

## 数据与反馈：分析必须进入决策循环

NIST 的智能制造研究强调将采集、建模、分析、沟通和行动连接成数据反馈循环，也指出中小制造企业常受工具选择、数据管理和系统集成复杂度限制。DecisioWorks 对应的工程落点是标准动作、结果分析和计划联动：结果不止形成报表，还要成为复核和下一轮调整的输入。

对应文档：[结果、证据与反馈](Results-Evidence-and-Feedback-zh-CN)、[计划与排程](Planning-and-Scheduling-Overview-zh-CN)。

## AI 可信使用：能调用不等于能越过责任

NIST AI RMF 将有效可靠、安全、透明、可解释、可问责等列为可信特征。DecisioWorks 允许 AI Agent 读取能力目录、组织配方和辅助分析，但授权、资源限制、运行记录与人工确认仍由受控链路承担。

对应文档：[可信运行与人工复核](Trusted-Operation-and-Human-Review-zh-CN)、[运行状态、错误与限制](Runtime-Status-Errors-and-Limits-Reference-zh-CN)。

## 行业采用：统一数据与计划人才仍是现实卡点

Deloitte 2025 智能制造调查覆盖 600 名制造业高管：54% 的受访企业采用统一数据模型，46% 报告计划与排程岗位存在中度至显著招聘挑战。这并不能直接证明某个产品有效，但说明数据标准、计划能力和采用机制仍是规模化建设的重要条件。

## 参考来源

- [ISA-95 Series of Standards](https://www.isa.org/standards-and-publications/isa-standards/isa-95-standard)
- [NIST: Data Analytics for Smart Manufacturing Systems](https://www.nist.gov/programs-projects/data-analytics-smart-manufacturing-systems)
- [NIST AI Risk Management Framework 1.0](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10)
- [Deloitte 2025 Smart Manufacturing and Operations Survey](https://www2.deloitte.com/us/en/insights/industry/manufacturing/2025-smart-manufacturing-survey.html)
