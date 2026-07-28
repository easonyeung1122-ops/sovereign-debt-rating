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
  <img src="https://img.shields.io/badge/version-1.0.0-blue" alt="version">
  <img src="https://img.shields.io/badge/skill-CodeBuddy-orange" alt="CodeBuddy Skill">
  <img src="https://img.shields.io/badge/license-Proprietary-red" alt="license">
</p>

---

## 📖 中文

### 概述

本仓库是一个 **CodeBuddy Skill**，基于系统化的**五大维度分析框架**，对任意主权国家/地区执行深度主权信用评级。该框架涵盖定量指标分析、定性制度判断、违约历史回顾以及完整投资逻辑映射。

### 研究方法作者

> **研究方法作者：伟大的信用分析员 — Peter Li**

本评级框架及方法论由 **Peter Li** 原创开发，基于对主权债务市场、IMF 机制、国际收支理论和全球违约案例的多年深入研究。

### 触发方式

在 CodeBuddy 中，说出以下关键词即可自动调用此技能：

- `分析XX主权信用风险` / `XX主权评级`
- `比较XX和XX主权信用`
- `主权评级` / `sovereign rating`
- `主权违约` / `国家信用风险` / `债务危机`

### 五大评级维度

| 维度 | 核心评估内容 |
|------|-------------|
| **① 政府与制度** | WGI六大治理指数、政治制度矩阵、政策传导链条、偿债意愿 |
| **② 经济结构与增长** | GDP规模/增速/人均、通胀与失业、EM国家分类判断、增长韧性 |
| **③ 财政与债务可持续性** | 债务/GDP、赤字率、外债结构、IMF外部支持分析、福利驱动型扩张风险 |
| **④ 流动性与外部均衡** | 外汇储备覆盖、BOP三大账户拆解、贸易集中度(HHI)、预警阈值 |
| **⑤ 市场与金融稳定性** | 5Y CDS利差、FX波动率、银行系统不良率、资本充足率 |

### 数据源

| 优先级 | 来源 | 接入方式 |
|--------|------|---------|
| 1 | **IMF WEO** (SDMX 3.0) | `sdmx1` Python 库，无需认证 |
| 2 | **World Bank WDI + WGI** (REST v2) | 直接 `requests.get()`，无需认证 |
| 3 | Bloomberg Terminal | BLP/BPIPE API |
| 4 | 各国央行/财政部 | 网页抓取 |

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

---

## 📖 English

### Overview

This repository is a **CodeBuddy Skill** that performs systematic sovereign credit assessments on any country/region using a structured **five-dimension analytical framework**. It covers quantitative indicators, qualitative institutional judgments, default history review, and complete investment logic mapping.

### Methodology Author

> **Methodology Author: Peter Li — The Great Credit Analyst**

This rating framework and methodology was originally developed by **Peter Li**, based on years of in-depth research on sovereign debt markets, IMF mechanisms, balance of payments theory, and global default case studies.

### Trigger Phrases

The skill activates automatically when the following phrases are used in CodeBuddy:

- `analyze XX sovereign credit risk` / `XX sovereign rating`
- `compare XX and XX sovereign credit`
- `sovereign rating` / `sovereign default`
- `country credit risk` / `debt crisis`

### Five Rating Dimensions

| Dimension | Core Assessment |
|-----------|----------------|
| **① Government & Institutions** | WGI six governance indicators, political system matrix, policy transmission chain, willingness to pay |
| **② Economic Structure & Growth** | GDP scale/growth/per capita, inflation & unemployment, EM country classification, growth resilience |
| **③ Fiscal Structure & Debt Sustainability** | Debt/GDP, deficit rate, external debt structure, IMF support analysis, welfare-driven fiscal expansion risk |
| **④ Liquidity & External Balance** | FX reserve coverage, BOP three-account decomposition, trade concentration (HHI), warning thresholds |
| **⑤ Market & Financial Stability** | 5Y CDS spread, FX volatility, banking NPL ratio, capital adequacy ratio |

### Data Sources

| Priority | Source | Access Method |
|----------|--------|---------------|
| 1 | **IMF WEO** (SDMX 3.0) | `sdmx1` Python library, no auth required |
| 2 | **World Bank WDI + WGI** (REST v2) | Direct `requests.get()`, no auth required |
| 3 | Bloomberg Terminal | BLP/BPIPE API |
| 4 | Central Banks / Ministries of Finance | Web scraping |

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

---

<p align="center">
  <sub>© 2026 Peter Li. All rights reserved.</sub><br>
  <sub>Internal research material — not reviewed by the SFC.</sub>
</p>
