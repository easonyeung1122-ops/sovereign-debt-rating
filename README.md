<!-- Bilingual README: Chinese (primary) + English -->

<h1 align="center">
  🏛️ 主权债务信用评级框架<br>
  <sub>Sovereign Debt Credit Rating Framework</sub>
</h1>

<p align="center">
  <strong>暨主权债务违约研究</strong><br>
  <em>& Sovereign Debt Default Research</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.2.0-blue" alt="version">
  <img src="https://img.shields.io/badge/skill-CodeBuddy-orange" alt="CodeBuddy Skill">
  <img src="https://img.shields.io/badge/license-Proprietary-red" alt="license">
</p>

---

## 📖 中文

### 概述

本仓库是一个 **CodeBuddy Skill**，基于系统化的**五大维度分析框架**，对任意主权国家/地区执行深度主权信用评级。框架涵盖定量指标分析、货币制度穿透、贸易结构拆解、定性制度判断、违约历史回顾、综合评分卡以及完整投资逻辑映射。

**v1.2 新增**：综合评级判断与跟踪展望（短期流动性/中长期债务可持续性/三大评级迁移表格/6-12月触发事件）、EU EDP专项分析、主权-银行风险共振、VAT Gap/Diaspora/城乡二元化ESG子指标。

### 研究方法作者

> **研究方法作者：伟大的信用分析员/三爪之王 — Peter Li**

本评级框架及方法论由 **Peter Li** 原创开发，基于对主权债务市场、IMF 机制、国际收支理论和全球违约案例的多年深入研究。

### 触发方式

在 CodeBuddy 中，说出以下关键词即可自动调用此技能：

- `分析XX主权信用风险` / `XX主权评级`
- `比较XX和XX主权信用`
- `主权评级` / `sovereign rating`
- `主权违约` / `国家信用风险` / `债务危机`

### 五大评级维度 + 增效模块

| 维度/模块 | 核心评估内容 |
|------|-------------|
| **① 政府与制度** | WGI六大治理指数、政治制度矩阵、政策传导链条、偿债意愿 |
| **② 经济结构与增长** | GDP规模/增速/人均（含PPP）、通胀与失业、EM国家分类、HHI集中度 |
| **③ 财政与债务可持续性** | 债务/GDP、赤字率、财政结构穿透（收入端/支出端）、IMF外部支持、福利刚性风险 |
| **④ 流动性与外部均衡** | 外汇储备覆盖、BOP三大账户、贸易结构穿透（前5大出口/进口/伙伴）、预警阈值 |
| **⑤ 市场与金融稳定性** | 5Y CDS利差、FX波动率、银行CAR/NPL、央行独立性、公共部门净外币头寸 |
| **🆕 货币制度深度** | 汇率制度矩阵、通胀目标制、央行法律独立性、利率曲线传导、UIP/IRP利差管理 |
| **🆕 贸易结构穿透** | 前5大出口/进口商品拆解、前5大贸易伙伴、HHI集中度、单点故障风险评估 |
| **🆕 评级迁移历史** | S&P/Moody's/Fitch 5年迁移轨迹、上调/下调触发条件分析 |
| **🆕 综合评分卡** | 四维加权打分（经济20%+制度20%+财政30%+风险30%），评分→信用等级映射 |
| **🆕 ESG/社会结构** | 基尼系数、HDI、养老金替代率、VAT Gap、劳动人口外流、城乡二元化 |
| **🆕 综合评级与跟踪展望** | 短期再融资敞口、中长期债务可持续方向、三大评级迁移与触发表格、6-12月关键跟踪事件 |
| **🆕 EU EDP专项分析** | EU超额赤字程序审查周期、RRF资金冻结风险→评级降级传导 |
| **🆕 主权-银行风险共振** | 银行持主权债比例→国债贬值→资本侵蚀→隐性担保→评级下调闭环 |

### 数据韧性与实战经验

v1.1 新增基于智利深度评级的实战数据教训：

| 常见数据陷阱 | 解决方案 |
|-------------|---------|
| World Bank IDS 不覆盖 OECD 高收入国家外债 | → 改用央行 BOP 年报 / CEIC / Trading Economics |
| WGI API 偶有同步延迟 | → 交叉验证 DataBank 官网 + AI Deep Research |
| 银行 CAR 在 WB 与央行间口径差异可达 50%+ | → 优先使用央行原始数据并标注来源 |
| CDS 免费 API 均为 JS 动态渲染 | → Bloomberg 终端 / worldgovernmentbonds.com 历史 CSV |

详见 SKILL.md「数据韧性与实战经验」完整章节。

### 文件结构

```
sovereign-debt-rating/
├── SKILL.md                        # 主技能文件（完整五维框架+违约研究+案例方法+投资逻辑）
├── README.md                       # 本文件
└── references/
    ├── data-sources.md             # 数据源API接入指南（含Python调用示例）
    └── cases.md                    # 违约案例库（斯里兰卡、希腊、阿根廷、巴林）
```

### 使用前提

- 本 Skill 设计用于 **CodeBuddy** 平台
- 安装路径：`~/.codebuddy/skills/sovereign-debt-rating/`
- 需要 Python 环境用于 API 数据拉取（`pip install sdmx1 requests pandas`）

### 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| **1.2** | 2026-07-29 | 新增综合评级与跟踪展望、EU EDP、主权-银行风险共振、VAT Gap/Diaspora（罗马尼亚深度评级实战） |
| 1.1 | 2026-07-28 | 新增数据韧性经验、货币制度分析、贸易穿透、评分卡、ESG |
| 1.0 | 2026-07-28 | 初始发布：五大维度 + 违约研究 + 案例框架 |

---

## 📖 English

### Overview

This repository is a **CodeBuddy Skill** that performs systematic sovereign credit assessments on any country/region using a structured **five-dimension analytical framework** enhanced with monetary regime analysis, trade penetration, integrated scoring, and ESG dimensions. It covers quantitative indicators, qualitative institutional judgments, default history review, and complete investment logic mapping.

**v1.2 New**: Integrated rating & outlook (short-term liquidity/medium-term debt sustainability/3-agency migration table/6-12mo triggers), EU EDP analysis, sovereign-bank nexus, VAT Gap/Diaspora/urban-rural ESG sub-indicators.

### Methodology Author

> **Methodology Author: Peter Li — The Great Credit Analyst / King of the Three Claws**

This rating framework and methodology was originally developed by **Peter Li**, based on years of in-depth research on sovereign debt markets, IMF mechanisms, balance of payments theory, and global default case studies.

### Trigger Phrases

The skill activates automatically when the following phrases are used in CodeBuddy:

- `analyze XX sovereign credit risk` / `XX sovereign rating`
- `compare XX and XX sovereign credit`
- `sovereign rating` / `sovereign default`
- `country credit risk` / `debt crisis`

### Five Rating Dimensions + Enhanced Modules

| Dimension / Module | Core Assessment |
|------|-------------|
| **① Government & Institutions** | WGI six indicators, political system matrix, policy transmission, willingness to pay |
| **② Economic Structure & Growth** | GDP scale/growth/per capita (incl. PPP), inflation & unemployment, EM classification, HHI |
| **③ Fiscal Structure & Debt Sustainability** | Debt/GDP, deficit rate, fiscal structure penetration (revenue/expenditure), IMF support |
| **④ Liquidity & External Balance** | FX reserve coverage, BOP decomposition, trade penetration (top-5 exports/imports/partners) |
| **⑤ Market & Financial Stability** | 5Y CDS, FX volatility, bank CAR/NPL, central bank independence, public sector net FX position |
| **🆕 Monetary Regime Deep-Dive** | FX regime matrix, inflation targeting, CB legal independence, yield curve transmission |
| **🆕 Trade Penetration** | Top-5 export/import breakdown, top-5 trade partners, HHI concentration, single-point failure risk |
| **🆕 Rating Migration History** | S&P/Moody's/Fitch 5-year migration path, upgrade/downgrade trigger conditions |
| **🆕 Integrated Scorecard** | 4-dim weighted scoring (Economic 20% + Institutional 20% + Fiscal 30% + Risk 30%) |
| **🆕 ESG / Social Structure** | Gini coefficient, HDI, pension replacement rate, VAT Gap, labor emigration, urban-rural divide |
| **🆕 Integrated Rating & Outlook** | Short-term refinancing exposure, medium-term debt sustainability direction, 3-agency migration & trigger table, 6-12mo key tracking events |
| **🆕 EU EDP Analysis** | EU Excessive Deficit Procedure review cycle, RRF fund freeze risk → rating downgrade transmission |
| **🆕 Sovereign-Bank Nexus** | Bank sovereign bond holdings → debt devaluation → capital erosion → implicit guarantee → rating downgrade loop |

### Data Resilience & Field Experience

v1.1 adds practical data lessons from Chile deep-dive rating:

| Common Data Trap | Solution |
|-------------|---------|
| World Bank IDS excludes OECD high-income countries | → Use central bank BOP reports / CEIC / Trading Economics |
| WGI API occasional sync lag | → Cross-validate with DataBank web + AI Deep Research |
| Bank CAR can differ 50%+ between WB and central bank | → Prioritize central bank data, annotate source |
| CDS free sources are JS-rendered only | → Bloomberg Terminal / worldgovernmentbonds.com historical CSV |

See SKILL.md "Data Resilience & Field Experience" for the full chapter.

### File Structure

```
sovereign-debt-rating/
├── SKILL.md                        # Main skill file (full 5-D framework + default research + case methodology + investment logic)
├── README.md                       # This file
└── references/
    ├── data-sources.md             # Data source API integration guide (with Python examples)
    └── cases.md                    # Default case library (Sri Lanka, Greece, Argentina, Bahrain)
```

### Prerequisites

- This Skill is designed for the **CodeBuddy** platform
- Installation path: `~/.codebuddy/skills/sovereign-debt-rating/`
- Python environment required for API data fetching (`pip install sdmx1 requests pandas`)

### Version History

| Version | Date | Changes |
|------|------|------|
| **1.2** | 2026-07-29 | Added Integrated Rating & Outlook, EU EDP, Sovereign-Bank Nexus, VAT Gap/Diaspora (Romania deep-dive) |
| 1.1 | 2026-07-28 | Added data resilience, monetary regime analysis, trade penetration, scorecard, ESG |
| 1.0 | 2026-07-28 | Initial release: 5-D framework + default research + case studies |

---

<p align="center">
  <sub>© 2026 Peter Li. All rights reserved.</sub><br>
  <sub>Internal research material — not reviewed by the SFC.</sub>
</p>
