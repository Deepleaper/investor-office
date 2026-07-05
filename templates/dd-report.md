# 尽职调查报告

## 项目信息

| 字段 | 内容 |
|------|------|
| 项目名称 | {company_name} |
| 融资轮次 | {round} |
| 融资金额 | {amount} |
| Pre-money 估值 | {valuation} |
| 尽调启动日 | {start_date} |
| 尽调完成日 | {end_date} |
| 负责人 | DD Analyst Agent |

## 四维尽调总览

| 维度 | 结论 | 置信度 | 关键风险 |
|------|:----:|:-----:|---------|
| 财务 | pass/flag/fail | high/medium/low | {key_risk} |
| 技术 | pass/flag/fail | high/medium/low | {key_risk} |
| 市场 | pass/flag/fail | high/medium/low | {key_risk} |
| 法律 | pass/flag/fail | high/medium/low | {key_risk} |

**综合结论: {invest / conditional_invest / pass}**

---

## 一、财务尽调

### 收入分析
{revenue_analysis}

### 单位经济模型
| 指标 | 数值 | 行业基准 | 判断 |
|------|------|---------|------|
| CAC | | | |
| LTV | | | |
| LTV/CAC | | | |
| 毛利率 | | | |
| Payback | | | |

### 现金流
- 月均 Burn: {amount}
- 当前 Runway: {months} 个月
- 融资后 Runway: {months} 个月

### 估值合理性
- 本轮 P/S: {ratio}
- 可比公司中位数 P/S: {ratio}
- 判断: {合理 / 偏高 / 偏低}

### 财务红旗
{flags_or_none}

---

## 二、技术尽调

### 技术架构评估
{architecture_assessment}

### 技术壁垒
| 壁垒类型 | 强度 | 证据 |
|---------|:----:|------|
| 算法 | strong/moderate/weak | |
| 数据 | strong/moderate/weak | |
| 专利 | strong/moderate/weak | |

### 技术团队
- CTO 背景: {background}
- 团队规模: {size}
- 关键人物风险: high/medium/low

### 技术红旗
{flags_or_none}

---

## 三、市场尽调

### 市场规模验证
| 口径 | BP 声称 | 验证结果 | 数据源 |
|------|--------|---------|--------|
| TAM | | | |
| SAM | | | |
| SOM | | | |

### 竞争格局
{competitive_landscape}

### 客户验证
- 标杆客户: {clients}
- 续约率: {rate}
- 客户反馈: {summary}

### 市场红旗
{flags_or_none}

---

## 四、法律尽调

### 公司治理
- 股权结构: {clean / needs_cleanup / problematic}
- 实控人: {identified}
- VIE: {yes / no / n_a}

### 知识产权
- 专利: {count} 项（已授权 {N} / 申请中 {N}）
- 核心 IP 归属: {公司 / 个人 / 待确认}

### 合规
- 行业资质: {完备 / 缺失 / 不适用}
- 数据合规: {合规 / 部分合规 / 不合规}

### 诉讼
- 未决诉讼: {count}
- 重大诉讼: {yes / no}

### 法律红旗
{flags_or_none}

---

## 投资建议

| 字段 | 内容 |
|------|------|
| 综合结论 | **invest / conditional_invest / pass** |
| 建议估值区间 | {range} |
| 关键条件 | {conditions_if_any} |
| 核心理由 | {top_3_reasons} |
| 核心风险 | {top_3_risks} |

## 附条件事项（如有）
1. {condition_1}
2. {condition_2}

---
*本报告由 DD Analyst Agent 生成，投委会决策前建议补充线下尽调。*
