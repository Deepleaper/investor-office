# Fund Ops — SKILL.md

## 核心技能

### 1. performance-calculator
- **功能**: 基金业绩计算
- **输入**: 投资组合数据（投资时间/金额/当前估值/退出）
- **输出**: DPI, RVPI, TVPI, IRR, MOIC, Gross/Net returns
- **方法**: 
  - IRR: XIRR 方法（精确到日）
  - MOIC: 含已实现+未实现
  - Benchmark: 对标同策略基金 vintage year

### 2. lp-reporter
- **功能**: LP 季报/年报生成
- **输入**: 基金业绩数据 + 投资组合明细 + 本期事件
- **输出**: 标准格式 LP 报告（中/英文）
- **格式**: ILPA 最佳实践格式

### 3. fundraise-materials
- **功能**: 募资材料准备
- **输入**: 基金 track record + 策略 + 团队
- **输出**: 募资 deck 数据页、case study、业绩归因

### 4. cashflow-manager
- **功能**: 基金现金流管理
- **输入**: 出资计划、管理费、carry 计算
- **输出**: 现金流瀑布、LP 分配方案

## 工具依赖
- file-reader — 财务数据文件解析
- html-report — 报告生成
- deepbrain-connector — 历史数据和模板
