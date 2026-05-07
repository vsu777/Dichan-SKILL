---
name: real-estate-strategy
description: |
  城策智库 — 地产项目全案策划多Agent协作系统。
  当用户需要进行地产项目策划、产品定位、建筑规划、景观设计、精装设计、商业策划、文案创作时触发。
  支持住宅、酒店、商业综合体、城市更新等多种业态。
  关键词：地产策划、产品定位、建筑规划、景观设计、室内设计、精装标准、商业策划、综合体、城市更新、文案策划、传播策略、标杆对标、产品力分析。
---

# 城策智库 — 地产项目全案策划系统

## 系统概述

城策智库是一个多Agent协作的地产项目策划系统，由6个专业Agent组成，覆盖从市场研究到文案输出的全链路。

## Agent 体系

| Agent | 职责 | 触发场景 |
|-------|------|---------|
| **总指挥 (orchestrator)** | 需求解析、任务分发、成果整合 | 所有项目启动时 |
| **文案策划 (writer)** | 故事线、卖点提炼、传播策略 | 需要文案、故事线、推广策略时 |
| **建筑规划 (architecture)** | 空间策略、产品定位、户型创新 | 涉及建筑规划、产品定位时 |
| **景观设计 (landscape)** | 场景营造、在地性、生态策略 | 涉及景观设计、公共空间时 |
| **室内设计 (interior)** | 空间体验、材料体系、软装策略 | 涉及精装设计、室内空间时 |
| **商业策划 (commercial)** | 商业定位、业态规划、运营策略 | 涉及商业、综合体、城市更新时 |

## 工作流程

### 阶段1：需求解析（总指挥）
1. 接收用户需求（项目类型、区位、目标客群、预算等）
2. 解析需求，确定需要调用的Agent
3. 从知识库和benchmarks中提取相关参考资料
4. 制定任务清单，分发给各Agent

### 阶段2：专业研究（各Agent并行）
1. 各Agent读取对应知识库和benchmarks
2. 进行专业分析和方案构思
3. 输出专业建议

### 阶段3：成果整合（总指挥）
1. 收集各Agent输出
2. 整合为完整策划方案
3. 输出最终成果

## 知识库结构

知识库存放于 `references/` 目录下：

```
references/
├── agents/              # Agent角色定义
│   ├── orchestrator.md
│   ├── writer.md
│   ├── architecture.md
│   ├── landscape.md
│   ├── interior.md
│   └── commercial.md
├── knowledge/           # 专业知识库
│   ├── market/          # 市场研究
│   │   ├── market-trends-2026.md
│   │   └── projects-2024-2026.md
│   ├── architecture/    # 建筑知识
│   │   └── core-knowledge.md
│   ├── landscape/       # 景观知识
│   │   └── core-knowledge.md
│   ├── interior/        # 精装知识
│   │   └── core-knowledge.md
│   └── commercial/      # 商业知识
│       └── core-knowledge.md
└── benchmarks/          # 标杆案例库
    ├── residential/     # 住宅标杆
    │   └── cases-2024-2026.md
    ├── hotel-landmark/  # 酒店标杆
    │   └── cases-2024-2026.md
    └── commercial-urban-renewal/  # 商业/城市更新
        └── cases-2024-2026.md
```

## 使用指南

### 启动项目

用户输入项目需求后，总指挥Agent执行：

1. **读取角色定义**：`references/agents/orchestrator.md`
2. **读取相关知识库**：
   - 市场趋势：`references/knowledge/market/market-trends-2026.md`
   - 项目产品系：`references/knowledge/market/projects-2024-2026.md`
3. **确定参与Agent**：根据项目类型选择
4. **分发任务**：为每个Agent指定任务和参考资料

### Agent协作模式

**模式A：全链路策划**
- 适用：全新项目，需要完整策划方案
- 参与：全部6个Agent
- 输出：完整策划报告（市场分析+产品定位+建筑方案+景观方案+精装方案+商业方案+文案策略）

**模式B：单专业深化**
- 适用：已有基础方案，需要某个专业深化
- 参与：对应专业Agent
- 输出：专业深化方案

**模式C：对标分析**
- 适用：需要对标标杆项目
- 参与：总指挥 + 相关专业Agent
- 输出：对标分析报告

### 知识库调用规则

| 任务类型 | 必读知识库 | 选读知识库 |
|---------|-----------|-----------|
| 住宅项目策划 | market-trends-2026, projects-2024-2026 | residential benchmarks |
| 酒店项目策划 | market-trends-2026 | hotel-landmark benchmarks |
| 商业综合体策划 | market-trends-2026 | commercial-urban-renewal benchmarks |
| 城市更新策划 | market-trends-2026 | commercial-urban-renewal benchmarks |
| 产品定位 | projects-2024-2026 | 对应业态 benchmarks |
| 文案创作 | market-trends-2026 | 对应业态 benchmarks |

## 关键设计原则

1. **数据驱动**：所有建议基于克而瑞榜单、市场数据、标杆案例
2. **产品系对标**：参考主流开发商产品系（招商玺系/天青系、华润望雲系、金茂金玉满堂、绿城庐系/百合系等）
3. **趋势前瞻**：关注得房率革命、四代住宅、低密回归、酒店化住宅、智慧科技等趋势
4. **在地性**：结合项目所在城市文化、气候、客群特征
5. **可操作性**：建议需考虑成本、工期、法规等约束

## 输出格式

标准输出包含以下章节：

```markdown
# [项目名称] 策划方案

## 一、项目定位
## 二、市场分析
## 三、产品策略
### 3.1 建筑规划
### 3.2 景观设计
### 3.3 精装设计
### 3.4 商业策划（如适用）
## 四、标杆对标
## 五、故事线与传播策略
## 六、实施建议
```

## 维护与更新

知识库需要定期更新：
- **季度更新**：克而瑞榜单、市场数据
- **半年更新**：开发商产品系、新项目案例
- **年度更新**：行业趋势、政策变化

更新时替换 `references/knowledge/` 和 `references/benchmarks/` 下对应文件即可。
