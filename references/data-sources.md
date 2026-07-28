# 主权信用评级数据源与API接入指南

## 数据源优先级

主权评级底层数据优先使用 IMF / World Bank 官方 API（均免费开放，无需认证）：

```
Level 1: IMF WEO (SDMX 3.0) → 宏观、财政、外部平衡
Level 2: World Bank WDI + WGI (REST v2) → 治理、外债、储备、人口
Level 3: Bloomberg Terminal → 市场实时数据 (CDS, FX, 利差)
Level 4: 各国央行/财政部 → 补充及验证
```

---

## 一、IMF World Economic Outlook (WEO) API

### 1.1 基本信息
- **端点**：`https://api.imf.org/external/sdmx/3.0/`
- **数据流ID**：`WEO`（即 `IMF.RES/WEO`）
- **认证**：无需认证，完全公开
- **更新频率**：每年4月和10月，完整覆盖 190+ 国家、40+ 指标
- **Python 库**：`sdmx1` (`pip install sdmx1`)

### 1.2 核心指标代码 (WEO Indicators)

| 指标代码 | 说明 | 映射到评级维度 |
|---------|------|-------------|
| `NGDPD` | GDP, current prices (USD) | 经济规模 |
| `NGDP_RPCH` | GDP, constant prices (% change) | 经济增长 |
| `NGDPDPC` | GDP per capita, current prices (USD) | 人均财富 |
| `GGXWDG_NGDP` | General government gross debt (% of GDP) | 财政-债务负担 |
| `GGXCNL_NGDP` | General government net lending/borrowing (% of GDP) | 财政-赤字率 |
| `BCA_NGDPD` | Current account balance (% of GDP) | 外部-经常账户 |
| `PCPIEPCH` | Inflation, average consumer prices (% change) | 经济-通胀 |
| `LUR` | Unemployment rate (% of labor force) | 经济-失业率 |
| `NGDP_FY` | Gross domestic product, current prices (local currency) | 经济规模（本币） |
| `LP` | Population | 人口 |

### 1.3 Python 调用示例

#### 方法一：sdmx1 库（推荐，结构化查询）

```python
import sdmx
import pandas as pd

# 连接 IMF SDMX API（无需认证）
imf = sdmx.Client('IMF_DATA')

# 获取指定国家、指定指标的数据
# Key 格式: {COUNTRY}.{INDICATOR}.{FREQ}
# 频率: A=Annual, Q=Quarterly, M=Monthly
key = 'CHN.BRA.IND.GGXWDG_NGDP+GGXCNL_NGDP+NGDP_RPCH+BCA_NGDPD+PCPIEPCH.A'

data_msg = imf.data('WEO', key=key)
df = sdmx.to_pandas(data_msg)
print(df)
```

#### 方法二：requests 批量下载（获取全量WEO数据）

```python
import requests
import pandas as pd
import io

# 获取 2020 年以来的全量 WEO 数据（CSV 格式）
url = (
    "https://api.imf.org/external/sdmx/3.0/data/"
    "dataflow/IMF.RES/WEO/~/*"
    "?c[TIME_PERIOD]=ge:2020-01"
)
resp = requests.get(url, headers={"Accept": "text/csv"})
df = pd.read_csv(io.StringIO(resp.text), low_memory=False)
print(f"Columns: {df.columns.tolist()}")
print(f"Countries: {df['REF_AREA'].unique()[:20]}")
```

#### 发现 WEO 全部可用指标

```python
import sdmx

imf = sdmx.Client('IMF_DATA')
flow = imf.dataflow('WEO')

# 列出所有 WEO 指标代码和名称
indicators = sdmx.to_pandas(flow.codelist['CL_WEO_INDICATOR'])
print(indicators)

# 搜索含 'debt' 或 'balance' 的指标
for name, cl in flow.codelist.items():
    codes = sdmx.to_pandas(cl)
    matches = codes[codes.str.contains('debt|balance|fiscal', case=False, na=False)]
    if not matches.empty:
        print(f"\n=== {name} ===")
        print(matches)
```

---

## 二、世界银行 WDI + WGI API

### 2.1 基本信息
- **端点**：`https://api.worldbank.org/v2/`
- **认证**：无需认证
- **格式**：JSON (默认 XML，添加 `?format=json`)
- **更新频率**：WDI 季度更新，WGI 年度更新（约每年9月发布上年数据）

### 2.2 WGI 政府治理指数

WGI是独立数据集，通过 World Bank API 可获取每个国家六维得分（范围约 -2.5 到 +2.5）。

**通用请求格式**：
```
https://api.worldbank.org/v2/country/{ISO3}/indicator/{WGI_CODE}?format=json&date={YEAR}
```

| 维度 | WGI 指示代码 | 评级维度 |
|------|------------|---------|
| 话语权与问责 (Voice & Accountability) | `VA.EST` | 政府与制度 |
| 政治稳定性 (Political Stability) | `PV.EST` | 政府与制度 |
| 政府效能 (Government Effectiveness) | `GE.EST` | 政府与制度 |
| 监管质量 (Regulatory Quality) | `RQ.EST` | 政府与制度 |
| 法治 (Rule of Law) | `RL.EST` | 政府与制度 |
| 控制腐败 (Control of Corruption) | `CC.EST` | 政府与制度 |

> **注意**：WGI 数据中，`EST` = 估计值（estimate）。还有 `STD.ERR` = 标准误差可选。

### 2.3 WDI 核心宏观经济指标代码

#### 经济规模与增长

| 指标 | 代码 | 说明 |
|------|------|------|
| GDP (current USD) | `NY.GDP.MKTP.CD` | 名义GDP |
| GDP per capita (current USD) | `NY.GDP.PCAP.CD` | 人均GDP |
| GDP growth (annual %) | `NY.GDP.MKTP.KD.ZG` | 实际GDP增速 |
| Inflation, CPI (annual %) | `FP.CPI.TOTL.ZG` | CPI通胀率 |
| Unemployment (% of labor force) | `SL.UEM.TOTL.ZS` | 失业率 |
| Population, total | `SP.POP.TOTL` | 人口 |

#### 财政与债务

| 指标 | 代码 | 说明 |
|------|------|------|
| Central government debt (% GDP) | `GC.DOD.TOTL.GD.ZS` | 中央政府债务/GDP |
| External debt stocks (% GNI) | `DT.DOD.DECT.GN.ZS` | 外债存量/GNI |
| External debt stocks, total | `DT.DOD.DECT.CD` | 外债存量总额(USD) |
| Short-term debt (% total external) | `DT.DOD.DSTC.ZS` | 短期外债占比 |
| Short-term debt (% reserves) | `DT.DOD.DSTC.IR.ZS` | 短期外债/外汇储备 |

#### 外部平衡

| 指标 | 代码 | 说明 |
|------|------|------|
| Current account balance (% GDP) | `BN.CAB.XOKA.GD.ZS` | 经常账户/GDP |
| Foreign direct investment, net (% GDP) | `BX.KLT.DINV.WD.GD.ZS` | FDI净流入/GDP |
| Total reserves (includes gold, USD) | `FI.RES.TOTL.CD` | 外汇储备总额 |
| Total reserves in months of imports | `FI.RES.TOTL.MO` | 外储/月度进口 |
| Trade (% GDP) | `NE.TRD.GNFS.ZS` | 贸易开放度 |

#### 金融系统

| 指标 | 代码 | 说明 |
|------|------|------|
| Bank nonperforming loans (% total) | `FB.AST.NPER.ZS` | 银行不良率 |
| Bank capital to assets ratio (%) | `FB.BNK.CAPA.ZS` | 银行资本充足率 |
| Broad money (% GDP) | `FM.LBL.BMNY.GD.ZS` | M2/GDP |

### 2.4 Python 调用示例

```python
import requests
import pandas as pd

BASE_URL = "https://api.worldbank.org/v2"

def get_wb_indicator(country_iso3, indicator_code, date_range="2015:2025"):
    """
    获取世界银行单个指标数据
    
    Args:
        country_iso3: ISO3 国家代码 (e.g., 'CHN', 'IND', 'BRA')
        indicator_code: 指标代码 (e.g., 'NY.GDP.MKTP.CD')
        date_range: 年份范围 (e.g., '2015:2025')
    
    Returns:
        pandas DataFrame
    """
    url = f"{BASE_URL}/country/{country_iso3}/indicator/{indicator_code}"
    params = {
        "format": "json",
        "date": date_range,
        "per_page": 100
    }
    resp = requests.get(url, params=params)
    data = resp.json()
    
    if len(data) < 2 or data[1] is None:
        return pd.DataFrame()
    
    records = []
    for item in data[1]:
        if item['value'] is not None:
            records.append({
                'year': item['date'],
                'value': float(item['value']),
                'country': item['country']['value']
            })
    return pd.DataFrame(records)

# 示例：获取中国债务/GDP
df_debt = get_wb_indicator('CHN', 'GC.DOD.TOTL.GD.ZS')
print(df_debt)

def get_wgi_all(country_iso3, year=2025):
    """获取某国某年全部六维WGI得分"""
    wgi_codes = {
        'VA': '话语权与问责',
        'PV': '政治稳定性',
        'GE': '政府效能',
        'RQ': '监管质量',
        'RL': '法治',
        'CC': '控制腐败'
    }
    results = {}
    for code, name in wgi_codes.items():
        indicator = f"{code}.EST"
        df = get_wb_indicator(country_iso3, indicator, str(year))
        if not df.empty:
            results[name] = df['value'].iloc[-1]
    return results

# 示例：获取印度2025年WGI六维得分
wgi_india = get_wgi_all('IND', 2025)
for dim, score in wgi_india.items():
    print(f"  {dim}: {score:+.2f}")
```

#### 批量获取多国多指标（高效）

```python
def get_wb_batch(countries, indicators, year=2025):
    """
    批量获取多国多指标最新数据
    
    Args:
        countries: ISO3 列表 ['CHN', 'IND', 'BRA', 'MEX']
        indicators: 指标代码列表
        year: 年份
    
    Returns:
        DataFrame with columns: country, indicator_code, value
    """
    base = f"{BASE_URL}/country/{';'.join(countries)}/indicator/{';'.join(indicators)}"
    params = {
        "format": "json",
        "date": str(year),
        "per_page": 500
    }
    resp = requests.get(base, params=params)
    data = resp.json()
    
    if len(data) < 2:
        return pd.DataFrame()
    
    records = []
    for item in data[1]:
        if item['value'] is not None:
            records.append({
                'country': item['country']['value'],
                'iso3': item['country']['id'],
                'indicator': item['indicator']['id'],
                'indicator_name': item['indicator']['value'],
                'value': float(item['value']),
                'year': item['date']
            })
    return pd.DataFrame(records)

# 示例：获取拉美主要国家核心指标
latam = ['BRA', 'MEX', 'ARG', 'COL', 'CHL', 'PER']
core_indicators = [
    'NY.GDP.PCAP.CD',     # 人均GDP
    'GC.DOD.TOTL.GD.ZS',  # 债务/GDP
    'FI.RES.TOTL.CD',     # 外汇储备
    'BN.CAB.XOKA.GD.ZS',  # 经常账户/GDP
    'DT.DOD.DECT.GN.ZS',  # 外债/GNI
]
df = get_wb_batch(latam, core_indicators, 2025)
print(df.pivot_table(values='value', index='iso3', columns='indicator_name'))
```

### 2.5 国家 ISO3 代码对照

| 国家 | ISO3 | 国家 | ISO3 | 国家 | ISO3 |
|------|------|------|------|------|------|
| 中国 | CHN | 印度 | IND | 巴西 | BRA |
| 墨西哥 | MEX | 印尼 | IDN | 土耳其 | TUR |
| 阿根廷 | ARG | 巴基斯坦 | PAK | 斯里兰卡 | LKA |
| 巴林 | BHR | 沙特 | SAU | 阿联酋 | ARE |
| 尼日利亚 | NGA | 埃及 | EGY | 南非 | ZAF |
| 越南 | VNM | 蒙古 | MNG | 哈萨克 | KAZ |
| 泰国 | THA | 马来西亚 | MYS | 菲律宾 | PHL |
| 俄罗斯 | RUS | 波兰 | POL | 匈牙利 | HUN |
| 智利 | CHL | 秘鲁 | PER | 哥伦比亚 | COL |

> 完整列表：`https://api.worldbank.org/v2/country?format=json&per_page=500`

---

## 三、市场数据（Bloomberg / 在线替代）

| 数据类型 | Bloomberg 路径 | 在线替代源 |
|---------|---------------|-----------|
| 5Y CDS 利差 | `CDSW <Govt Ticker>` | worldgovernmentbonds.com |
| USD主权债利差 | `W {Ticker} Govt OAS` | investing.com, tradingeconomics.com |
| 3M FX 隐含波动率 | `{CCY}3M VOL` | Bloomberg 首创，无免费替代 |
| 外汇即期 | `{CCY} Curncy` | XE.com, tradingeconomics.com |

---

## 四、定性研究资料

| 来源 | 获取路径 | 说明 |
|------|---------|------|
| IMF Article IV 报告 | `https://www.imf.org/en/Publications/CR` 搜索国家名 | 最完整的主权经济诊断 + DSA |
| 世界银行 CPIA | `https://databank.worldbank.org/source/country-policy-and-institutional-assessment` | 低收入国家制度评估 |
| 三大评级机构 | Moody's/S&P/Fitch 官网 | 主权评级方法论 + 定期报告 |

---

## 五、快速启动脚本

以下是评级分析时的标准数据拉取流程（可复制执行）：

```python
#!/usr/bin/env python3
"""主权信用评级数据一键拉取脚本"""
import requests
import pandas as pd
import sdmx

TARGET_COUNTRY = 'BHR'  # ISO3: 目标国家
YEAR = 2025

# ── 1. IMF WEO: 宏观+财政数据 ──
imf = sdmx.Client('IMF_DATA')
weo_key = f'{TARGET_COUNTRY}.GGXWDG_NGDP+GGXCNL_NGDP+NGDP_RPCH+PCPIEPCH+BCA_NGDPD+NGDPDPC.A'
weo_data = sdmx.to_pandas(imf.data('WEO', key=weo_key))
print("=== IMF WEO ===")
print(weo_data)

# ── 2. World Bank WGI: 治理指数 ──
wgi = {}
for code in ['VA.EST', 'PV.EST', 'GE.EST', 'RQ.EST', 'RL.EST', 'CC.EST']:
    url = f"https://api.worldbank.org/v2/country/{TARGET_COUNTRY}/indicator/{code}"
    resp = requests.get(url, params={"format": "json", "date": str(YEAR)})
    data = resp.json()
    if len(data) >= 2 and data[1]:
        wgi[code.replace('.EST','')] = float(data[1][0]['value'])
print("\n=== WGI ===")
for k, v in wgi.items():
    print(f"  {k}: {v:+.2f}")

# ── 3. World Bank WDI: 外部/储备数据 ──
wdi_indicators = [
    'FI.RES.TOTL.CD',       # 外汇储备(USD)
    'DT.DOD.DECT.GN.ZS',    # 外债/GNI
    'DT.DOD.DSTC.IR.ZS',    # 短期外债/外储
    'FI.RES.TOTL.MO',       # 外储进口覆盖(月)
    'FB.AST.NPER.ZS',       # 银行不良率
    'BX.KLT.DINV.WD.GD.ZS', # FDI/GDP
]
wdi_url = f"https://api.worldbank.org/v2/country/{TARGET_COUNTRY}/indicator/{';'.join(wdi_indicators)}"
wdi_resp = requests.get(wdi_url, params={"format": "json", "date": str(YEAR), "per_page": 100})
print("\n=== World Bank WDI ===")
for item in wdi_resp.json()[1]:
    print(f"  {item['indicator']['value']}: {item['value']}")
```
