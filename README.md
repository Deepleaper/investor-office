# Investor Office 🏦

**AI Agent 驱动的投资人工作系统 | AI-Powered Investment Office**

---

## 简介 | Overview

Investor Office 是面向 VC/PE 投资人的 AI Agent 工作系统。用 5 个 AI 工位覆盖投资全生命周期——从项目发现、筛选、尽调、投后管理到基金运营，替代投资团队 70% 的重复性分析工作。

Investor Office is an AI Agent-powered workspace for VC/PE investors. It deploys 5 AI workstations across the full investment lifecycle—deal sourcing, screening, due diligence, portfolio management, and fund operations—automating 70% of repetitive analytical work.

## 核心价值 | Core Value

| 场景 | Before | After |
|------|--------|-------|
| BP 初筛 | 30 min/份 | 3 min/份 (10x) |
| 尽调覆盖 | 串行，2-4 周 | 四维并行，3-5 天 (3x) |
| 投后管理 | 季度回顾 | 实时监控 |
| LP 报告 | 2 周 | 2 小时 |

## 5 个工位 | 5 Workstations

| # | 工位 | 英文名 | 核心职责 |
|---|------|--------|---------|
| 1 | 🔍 项目筛选 | Deal Scout | BP 解析、五维评分、红旗检查、赛道匹配 |
| 2 | 📊 尽职调查 | DD Analyst | 财务/技术/市场/法律四维尽调 |
| 3 | 📈 投后管理 | Portfolio Manager | 里程碑跟踪、风险预警、增值服务 |
| 4 | 🌐 行业研究 | Sector Radar | 趋势扫描、竞品图谱、政策监控 |
| 5 | 💰 基金运营 | Fund Ops | 业绩计算、LP 报告、募资材料 |

## 目标用户 | Target Users

- 管理基金规模 ¥1-50 亿的 GP/合伙人
- 年看项目 200-1000 个，投资 5-20 个
- 团队 3-15 人，人均管理 10-30 个被投

## 快速开始 | Quick Start

### 1. 配置基金信息

编辑 `config/fund-profile.yaml`，填入基金的基本信息和投资策略：

```yaml
fund_name: "你的基金名称"
strategy: "早期 AI/SaaS 投资"
preferred_sectors:
  - enterprise-ai
  - developer-tools
stage_focus: [pre-a, series-a]
ticket_size:
  min: 5000000
  max: 30000000
```

### 2. 配置评分标准

编辑 `config/scoring-criteria.yaml`，调整 BP 筛选的评分权重和红旗规则：

```yaml
scoring_weights:
  team: 0.30
  market: 0.25
  product: 0.20
  traction: 0.15
  financials: 0.10
```

### 3. 启动工位

每个工位是一个独立的 OpenClaw Agent。将 `agents/{workstation}/` 目录配置到 OpenClaw 中即可使用。

```bash
# 示例：启动 Deal Scout 工位
openclaw agent create --from agents/deal-scout/

# 启动全部 5 个工位
for ws in deal-scout dd-analyst portfolio-mgr sector-radar fund-ops; do
  openclaw agent create --from agents/$ws/
done
```

### 4. 投递第一份 BP

向 Deal Scout 发送 BP 文件，即可获得结构化筛选报告。

## 目录结构 | Directory Structure

```
investor-office/
├── README.md                    # 本文件
├── LICENSE                      # MIT License
├── agents/                      # 5 个工位 Agent 配置
│   ├── deal-scout/              # 项目筛选工位
│   ├── dd-analyst/              # 尽职调查工位
│   ├── portfolio-mgr/           # 投后管理工位
│   ├── sector-radar/            # 行业研究工位
│   └── fund-ops/                # 基金运营工位
├── config/                      # 全局配置
│   ├── fund-profile.yaml        # 基金信息
│   └── scoring-criteria.yaml    # 评分标准
├── templates/                   # 报告模板
│   ├── screening-report.md      # 筛选报告
│   ├── dd-report.md             # 尽调报告
│   ├── portfolio-report.md      # 投后报告
│   └── lp-quarterly.md          # LP 季报
└── examples/                    # 示例数据
    └── sample-bp/
        └── demo-ai-startup.md   # 示例 BP
```

## 技术架构 | Architecture

- **Agent 框架**: OpenClaw Agent Framework
- **LLM**: Claude Opus 4 (DD Analyst) + Claude Sonnet 4 (其他工位)
- **交互渠道**: Telegram / Web
- **数据存储**: 文件系统 + JSON（初期），可扩展到 SQLite
- **知识管理**: DeepBrain Knowledge Engine

## 设计原则 | Design Principles

1. **AI Native** — 不是在 CRM 上加 AI，而是从 AI Agent 出发设计
2. **投资人信任** — 所有推荐附带推理链和数据来源，不黑箱
3. **松耦合** — 每个工位可独立使用，也可串联
4. **安全第一** — BP 等敏感数据本地存储，不泄露给第三方
5. **渐进式** — MVP 先上 Deal Scout + Sector Radar，逐步扩展

## License

MIT License. See [LICENSE](./LICENSE).
