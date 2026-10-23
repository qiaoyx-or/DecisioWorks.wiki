> **供工业软件、工业智能体、智能制造及相关研究与实践活动参考**

---

## 📖 阅读指引

- 如果您关注**术语统一**，请直接阅读第 3 节；
- 如果您关注**决策流程**，请阅读第 5 节；
- 如果您关注**与现有标准方向的关系**，请阅读第 7 节；
- 如果您关注**这套术语的工程验证**，请阅读第 8 节。

---

## 编制说明

随着工业智能体（Industrial Agents）、工业人工智能（Industrial AI）、智能制造（Intelligent Manufacturing）以及决策智能（Decision Intelligence）的持续发展，制造业正在从传统的信息化、数字化阶段，逐步迈向以智能决策为核心的新阶段。

在这一过程中，不同领域对于“决策”的描述方式存在明显差异：

- **工业软件领域**更关注计划、排程、优化与执行；
- **工业智能体领域**更关注感知、推理、规划与协同；
- **运筹优化领域**更关注目标、约束与求解；
- **制造企业**则更关注交付、资源利用率、生产效率与经营目标。

虽然关注点不同，但其背后往往指向同一个问题：

> **如何在复杂、多约束、多目标、多主体环境下，形成可信、可执行、可验证、可持续运行的生产决策。**

近年来，作者围绕制造业生产决策问题持续开展研究与实践工作，并逐步形成由 **Decision Layer（决策层）**、**Decision Lifecycle（决策生命周期）**、**Decision Capability（决策能力）**、**Decision Runtime（决策运行机制）** 等组成的体系化框架。

为了降低跨领域沟通成本，提升相关概念在技术交流、工程实践和标准讨论中的可理解性与可复用性，本文档尝试对 Decision Layer 体系中的核心术语、架构要素和能力模型进行统一整理，并采用更接近标准化文档的表达方式进行描述。

需要特别说明的是：

> 本文档不是标准提案，不构成任何标准制定建议，也不试图定义标准内容。

本文档的定位仅为：对 Decision Layer 体系进行标准化表达整理（Standardized Expression），为工业软件、工业智能体、智能制造、决策智能及相关研究与实践活动提供参考材料。文档中涉及的术语定义、能力划分、架构关系以及参考映射，仅代表当前阶段的研究成果与工程实践总结。

对于相关标准组织、标准工作组、产业联盟、学术机构或企业而言，本文档可作为理解和讨论相关问题的一种参考视角。**是否采纳、如何采纳，以及最终形成何种术语体系、能力模型与标准内容，应由相关标准组织和起草工作组独立决定。**

作者欢迎来自制造业、工业软件、工业 AI、工业智能体、运筹优化及标准化领域的专家、学者和实践者共同讨论和完善相关内容。

---

## 1. 背景

随着 Agentic Manufacturing、Decision Intelligence、Industrial AI 等技术的发展，工业系统正经历新的架构演进。过去几十年，工业软件主要沿着以下路径发展：

```text
MRP
 ↓
ERP
 ↓
MES
 ↓
APS
 ↓
Industrial Agents
```

这些系统分别解决了：数据管理问题、资源管理问题、执行透明化问题、计划优化问题、感知与协同问题。

然而，当越来越多智能体参与生产运营时，一个新的问题开始出现：

> **Agent 能够提出建议 ≠ 系统能够形成决策**

系统开始面临：多目标冲突、多主体协同、决策授权、决策验证、决策追溯、决策共识等问题。这些问题已经超出了传统规划与调度系统的范围。

Decision Layer 的提出，旨在为这些问题提供统一的架构表达方式。

---

## 2. Decision Layer 参考架构

### 2.1 架构概览

```text
Agent Layer
        ↓
Decision Layer
        ↓
Execution Layer
```

### 2.2 Agent Layer（智能体层）

**主要职责**：感知变化、组织上下文、智能推理、任务协调、人机交互。

**回答的问题**：*What do we want to do?（我们想做什么？）*

### 2.3 Decision Layer（决策层）

**主要职责**：目标管理、约束管理、场景生成、决策验证、方案优化、决策治理、决策共识。

**回答的问题**：*What can we actually do?（我们实际上能够做什么？）*

### 2.4 Execution Layer（执行层）

**主要职责**：ERP 执行、MES 执行、APS 执行、WMS 执行、SCADA 执行、自动化控制。

**回答的问题**：*How do we execute it?（如何执行？）*

---

## 3. 术语标准化表达（Terminology Expression）

| Decision Layer 术语 | 标准化表达 | 定义说明 |
| :--- | :--- | :--- |
| **Agent Layer** | 智能体交互层 | 提供感知、推理、规划与协调能力 |
| **Decision Layer** | 生产决策能力层 | 位于 Agent 与执行系统之间的决策协调层 |
| **Decision Lifecycle** | 决策生命周期 | 决策形成与运行的全过程 |
| **Decision Input** | 决策输入 | 构成决策依据的数据与事实 |
| **Decision Target** | 决策目标管理 | 决策目标及优先级管理 |
| **Decision Space** | 决策空间管理 | 可行方案与约束空间管理 |
| **Decision Response** | 决策响应机制 | 决策对环境变化的响应机制 |
| **Decision Capability** | 决策能力模型 | 支撑决策形成的能力集合 |
| **Decision Runtime** | 决策运行机制 | 决策运行过程中的控制机制 |
| **Decision Consensus** | 协同决策共识机制 | 多主体形成统一决策结果的方法 |
| **Decision Governance** | 决策治理机制 | 决策授权、审计和追责机制 |
| **Decision Validation** | 决策验证机制 | 决策可行性验证机制 |
| **Margin-Based Constraint Expression** | 基于边缘的约束表达 | 对约束边界和偏好的结构化表达方法 |

---

## 4. 问题域与能力对应

| 行业问题 | 对应能力 |
| :--- | :--- |
| 多智能体建议冲突 | Decision Consensus |
| 多目标优先级冲突 | Decision Target |
| 方案可执行性验证 | Decision Validation |
| 数据结构异构 | Decision Input |
| 执行前验证 | Decision Runtime |
| 人机协同决策 | Decision Governance |
| 动态重排程 | Decision Response |
| 多系统协同优化 | Decision Capability |
| 责任边界不清 | Decision Governance |
| 审计与追溯需求 | Decision Governance |

---

## 5. 决策生命周期框架

Decision Layer 采用如下决策生命周期模型：

```text
Decision Input
        ↓
Decision Target
        ↓
Decision Space
        ↓
Decision Response
        ↓
Decision Capability
        ↓
Decision Runtime
        ↓
Decision Consensus
```

### 5.1 生命周期说明

- **Decision Input**：形成决策所需的输入事实与决策对象。
- **Decision Target**：形成目标体系与优先级结构。
- **Decision Space**：构建可行决策空间与约束空间。
- **Decision Response**：响应扰动、异常与环境变化。
- **Decision Capability**：组织和调用决策能力资源。
- **Decision Runtime**：管理决策执行与持续运行。
- **Decision Consensus**：形成统一且可执行的决策结果。

---

## 6. 能力域标准化表达（Capability Expression）

| Decision Layer 能力 | 对应能力域 |
| :--- | :--- |
| Decision Input | 数据互操作 |
| Decision Target | 目标管理 |
| Decision Space | 决策建模 |
| Decision Response | 动态响应 |
| Decision Capability | 决策能力管理 |
| Decision Runtime | 运行机制管理 |
| Decision Consensus | 协同决策机制 |
| Decision Governance | 决策治理 |
| Decision Validation | 决策验证 |

---

## 7. 参考方向对照（Reference Direction Mapping）

| Decision Layer 内容 | 参考领域 | 关系说明 |
| :--- | :--- | :--- |
| Agent Layer | 工业智能体参考架构 | 提供智能体能力来源 |
| Decision Layer | 智能决策体系研究 | 提供决策能力层参考 |
| Decision Input | 数据互操作 | 提供统一决策对象基础 |
| Decision Space | 决策建模 | 提供约束与方案空间管理 |
| Decision Runtime | 决策运行 | 支撑持续决策场景 |
| Decision Consensus | 协同决策 | 支撑多主体协调机制 |
| Decision Governance | 决策治理与审计 | 支撑授权与责任边界 |
| Margin-Based Constraint Expression | 约束表达 | 支撑统一约束描述 |

---

## 8. 与 DecisioWorks 的对应关系

| 理论层 | 工程实现 |
| :--- | :--- |
| Decision Input | 标准化数据接口体系 |
| Decision Target | 目标系统 |
| Decision Space | GOCK 模型体系 |
| Decision Response | 响应体系 |
| Decision Capability | 能力体系 |
| Decision Runtime | DecisioCore |
| Decision Consensus | 协同决策机制 |

> 对应工程实现的开源参考代码和 Wiki 文档，可在 Gitee / GitHub 检索 **DecisioWorks** 获取。

---

## 9. 文档定位

- **理论来源**：Decision Layer White Paper
- **工程来源**：DecisioWorks / OpenAPS
- **知识产权来源**：Decision Layer Patent Framework
- **文档性质**：Reference Notes

**用途**：术语表达参考、架构表达参考、能力模型参考、技术交流参考。

**非用途**：标准提案、标准立项申请、标准条文建议、标准制定指导文件。

---

## 10. 结语

随着工业智能体、工业人工智能和 Agentic Manufacturing 的发展，工业系统正在从：

```text
自动化
 ↓
数字化
 ↓
智能化
 ↓
决策智能化
```

持续演进。

Decision Layer 并非用于替代工业智能体，也并非替代 ERP、MES、APS 等执行系统。

其目标是：**在智能体与执行系统之间，建立一个可验证、可治理、可审计、可持续运行的生产决策能力层。**

本文档仅作为对 Decision Layer 体系进行标准化表达整理的参考材料。希望能够为工业软件、工业智能体、智能制造与决策智能领域的研究、实践和交流提供一种可讨论、可理解、可复用的架构语言。

---
