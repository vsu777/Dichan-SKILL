code

复制
real-estate-strategy/
├── SKILL.md # 核心定义（触发词、工作流程、使用指南）
└── references/
 ├── agents/ # 6个Agent角色定义
 │ ├── orchestrator.md
 │ ├── writer.md
 │ ├── architecture.md
 │ ├── landscape.md
 │ ├── interior.md
 │ └── commercial.md
 ├── knowledge/ # 5个专业知识库
 │ ├── market/ # 市场趋势 + 项目产品系
 │ ├── architecture/ # 建筑知识（四代住宅、得房率革命等）
 │ ├── landscape/ # 景观知识（台地式园林、宠物友好等）
 │ ├── interior/ # 精装知识（智慧科技、酒店化精装等）
 │ └── commercial/ # 商业知识（非标商业、城市更新等）
 └── benchmarks/ # 3个标杆案例库
 ├── residential/ # 住宅标杆（经典+2024-2026）
 ├── hotel-landmark/ # 酒店标杆（国际奢华+城市度假/野奢）
 └── commercial-urban-renewal/ # 商业/城市更新
触发词：地产策划、产品定位、建筑规划、景观设计、室内设计、精装标准、商业策划、综合体、城市更新、文案策划、传播策略、标杆对标、产品力分析…

使用方式：

把 .skill 文件放到 OpenClaw 的 skills 目录
用户说"帮我策划一个地产项目"就自动触发
总指挥 Agent 解析需求 → 分发任务 → 各 Agent 读取知识库 → 并行分析 → 整合输出
