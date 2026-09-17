[English](Global-Manufacturing-Pain-Points-and-Capability-Mapping) | **中文**

> 适用于 DecisioWorks v1.4.0

# 制造业行业痛点与能力映射

本页把制造业数字化转型中的行业共识问题映射到 DecisioWorks 的具体能力与验证入口。文中区分工程机制、运行证据和客户收益，市场规模不在本页讨论范围内。

## 行业共识

近年的制造业研究反复指向几类共同障碍：数据标准与互操作不足、复杂转型带来的运营风险、计划与排程人才短缺、系统采用和培训困难、价值跟踪薄弱，以及 AI 结果的可解释性、可追溯性和适用范围问题。

Deloitte 的 2025 年制造业调查覆盖 600 名大型制造企业管理者。受访企业把领导支持、技术投资、资源限制、变革采用和价值跟踪列为主要阻力；54% 已采用统一数据模型，46% 表示计划与排程岗位招聘存在中度至显著困难。NIST 则持续强调制造数据的互操作、质量、安全，以及工业 AI 的语义正确性、可解释性、追溯和适用性验证。

## 痛点到能力的映射

| 行业共识痛点 | DecisioWorks 承接能力 | 当前验证入口 | 应保留的证据 |
| --- | --- | --- | --- |
| 数据分散且语义不一致 | 标准化数据接口、对象关系和四条业务链校验 | 数据接口规范、场景实验台数据表 | 字段映射、关系闭合、校验报告 |
| ERP、MES 与计划系统集成复杂 | 面向业务对象的映射层，隔离源系统结构差异 | 数据接入样例、`data.db` 模板 | 来源字段、目标语义、转换规则 |
| 目标函数与管理意图脱节 | `objective_system` 管理目标方向、权重、作用范围和审计 | 能力演示、目标配置 | 基线配置、调整配置、目标审计 |
| 现场规则散落在人工经验中 | `marginal_control` 表达规则、瓶颈、共识和偏好 | 规则配置与场景重算 | 规则来源、生效范围、冲突处理 |
| 黑箱结果难以采用 | 受控求解、结果分析和目标材料审计 | 结果页、分析页 | 输入、参数、结果、解释、诊断 ID |
| 计划遇到扰动后迅速失效 | PlanBias、PlanSignal、释放包和反馈联动 | 场景实验台基线与重算 | 前后差异、冻结范围、反馈信号 |
| 系统培训成本高 | 可见的数据、关系、参数、过程和证据 | Web 驾驶舱、场景教程 | 操作步骤、字段解释、参数边界 |
| 能力被一次性交付锁定 | 分层接口、标准动作、能力注册和编排配方 | 开发手册、样例与测试 | 扩展点、兼容性、回归测试 |

## 三种证据层级

阅读 Wiki 时应区分三种表述：

1. **设计能力**：项目已经定义了相应结构、模块和接口。
2. **运行证据**：某个数据集或场景已经通过校验、求解和结果分析。
3. **业务成效**：需要在具体企业、基线和评价周期内测量，不能由样例结果代替。

DecisioWorks 当前最适合证明前两层。第三层应通过明确场景、基线指标、试运行周期和企业复盘逐步形成。

## 建议从哪里进入

- 制造企业：先阅读[价值验证与采用框架](Value-Validation-and-Adoption-Framework-zh-CN)，选择一个可复盘的小场景。
- 数据与 IT 团队：阅读[ERP/MES 数据映射指南](ERP-MES-Data-Mapping-Guide-zh-CN)。
- 计划与生产团队：阅读[端到端场景演练](End-to-End-Scenario-Walkthrough-zh-CN)。
- AI 与开发团队：阅读[可信运行与人工复核](Trusted-Operation-and-Human-Review-zh-CN)和[开发手册索引](Developer-Guide-Index-zh-CN)。
- 咨询、集成与园区伙伴：阅读[伙伴接入与集成路径](Partner-Onboarding-and-Integration-zh-CN)。

## 参考资料

- [Deloitte: 2025 Smart Manufacturing and Operations Survey](https://www.deloitte.com/us/en/insights/industry/manufacturing-industrial-products/2025-smart-manufacturing-survey.html)
- [European Commission AI Watch: AI Uptake in Manufacturing](https://ai-watch.ec.europa.eu/publications/ai-watch-ai-uptake-manufacturing_en)
- [NIST: Data Integration, Management and Fusion for AM Industrialization](https://www.nist.gov/programs-projects/data-integration-management-and-fusion-am-industrialization)
- [NIST: Artificial Intelligence for Manufacturing](https://www.nist.gov/programs-projects/artificial-intelligence-ai-manufacturing)
