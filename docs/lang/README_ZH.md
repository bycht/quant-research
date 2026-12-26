<div align="center">

# 📈 quant-research

### *把有效结果、失败实验与关键假设都留在明面上。*

[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](#-复现研究) [![Python 3.13](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](#-安装) [![Data](https://img.shields.io/badge/Data-through%202026--03--28-0D9488)](#-数据快照) [![Last Commit](https://img.shields.io/github/last-commit/bycht/quant-research?color=7C3AED)](https://github.com/bycht/quant-research/commits/main) [![Stars](https://img.shields.io/github/stars/bycht/quant-research?style=social)](https://github.com/bycht/quant-research)

[![A-shares](https://img.shields.io/badge/A--shares-factor%20research-E11D48)](#-a-股因子研究) [![Crypto](https://img.shields.io/badge/Crypto-BTC%20timing-F59E0B)](#-btc-择时研究) [![Machine Learning](https://img.shields.io/badge/ML-XGBoost-65A30D)](#-机器学习信号) [![Backtest Only](https://img.shields.io/badge/Use-backtest%20only-EF4444)](#-局限)

<br>

<table>
<tr><td align="left">

🧪 &nbsp;想检查完整研究路径，包括弱因子和失败策略？<br>
💸 &nbsp;希望手续费、收益归因、回撤和验证结果与收益数字一起展示？<br>
🗂️ &nbsp;更愿意逐个单元格检查 notebook 与数据快照？

</td></tr>
</table>

### ✨ quant-research 是一份公开的系统化策略实验 notebook 记录。

**数据 → 假设 → 信号 → 回测 → 验证 → 记录结论**

<br>

[📣 快照](#-研究快照) · [🧪 路线](#-研究路线) · [🏆 结果](#-已记录结果) · [⚡ 安装](#-安装) · [🚀 复现](#-复现研究) · [📐 方法](#-方法与假设) · [🗂 数据](#-数据快照) · [📂 结构](#-项目结构) · [📌 局限](#-局限)

[**English**](../../README.md) · [**简体中文**](README_ZH.md) · [**Español**](README_ES.md) · [**Deutsch**](README_DE.md) · [**日本語**](README_JA.md) · [**Русский**](README_RU.md) · [**Português**](README_PT.md) · [**한국어**](README_KO.md)

</div>

---

## 📣 研究快照

| 项目 | 当前仓库状态 |
|------|--------------|
| **形式** | 六份主要 Jupyter notebook，保留执行输出 |
| **研究路线** | A 股因子、BTC/USDT 择时、XGBoost 信号 |
| **A 股快照** | 2023-01-03 至 2026-03-27 |
| **加密数据快照** | 日线与小时线数据截至 2026-03-28 |
| **执行范围** | 历史回测与探索性分析 |
| **生产层** | 没有实盘交易模块、CLI、软件包、测试套件或 CI 工作流 |

仓库记录了结论如何随着过滤条件、手续费、频率和模型的变化而变化。负面结果也保留在研究轨迹中。

---

## 🧪 研究路线

| 路线 | 核心问题 | 主要产物 |
|------|----------|----------|
| 🇨🇳 **A 股因子** | 动量、反转、换手率与 ROE 能否解释横截面收益？ | IC 检验、合成因子、风控回测、收益归因 |
| ₿ **BTC 择时** | 趋势、情绪、资金费率与止损规则能否改善 BTC/USDT 择时？ | 参数搜索、walk-forward、手续费估计、失败扩展方向 |
| 🤖 **机器学习** | XGBoost 能否分类未来收益目标或波动率状态？ | 日频与小时级分类、风险过滤、手续费拖累实验 |

```mermaid
flowchart LR
    A([数据快照])

    A --> B[A 股因子] --> E[IC 检验] --> F[收益归因] --> L([记录结论])
    A --> C[BTC 择时] --> G[参数搜索] --> H[Walk-forward] --> I[手续费检查] --> L
    A --> D[XGBoost 信号] --> J[方向模型] --> K[波动率模型] --> L

    style A fill:#FEF3C7,stroke:#F59E0B,stroke-width:2px,color:#000,font-size:12px
    style B fill:#DBEAFE,stroke:#3B82F6,stroke-width:2px,color:#000,font-size:12px
    style C fill:#DBEAFE,stroke:#3B82F6,stroke-width:2px,color:#000,font-size:12px
    style D fill:#DBEAFE,stroke:#3B82F6,stroke-width:2px,color:#000,font-size:12px
    style E fill:#F1F5F9,stroke:#64748B,stroke-width:1px,color:#000,font-size:12px
    style F fill:#F1F5F9,stroke:#64748B,stroke-width:1px,color:#000,font-size:12px
    style G fill:#EDE9FE,stroke:#8B5CF6,stroke-width:1px,color:#000,font-size:12px
    style H fill:#EDE9FE,stroke:#8B5CF6,stroke-width:1px,color:#000,font-size:12px
    style I fill:#FEF2F2,stroke:#EF4444,stroke-width:1px,color:#000,font-size:12px
    style J fill:#F1F5F9,stroke:#64748B,stroke-width:1px,color:#000,font-size:12px
    style K fill:#F1F5F9,stroke:#64748B,stroke-width:1px,color:#000,font-size:12px
    style L fill:#DCFCE7,stroke:#22C55E,stroke-width:2px,color:#000,font-size:12px
```

---

## 🏆 已记录结果

下面的数字来自仓库快照中保存的 notebook 输出，描述的是特定假设下的历史实验。

### BTC 全样本回测快照

当前文档采用的全样本参考变体组合了 `MACD(16,35,9)`、低于 `80` 的恐惧与贪婪过滤，以及模拟的 `3%` 单日止损规则。Notebook 还记录了 `1%` 与 `2%` 更紧截断阈值对应的 `+1335.98%` 和 `+612.25%`，说明简化模型对止损参数极其敏感。

| 指标 | 已记录数值 | 解读 |
|------|-----------:|------|
| 样本 | 2023-01-01 → 2026-03-28 | BTC/USDT 日线快照 |
| 毛累计收益 | `+423.22%` | 最终手续费估计之前 |
| 估算扣费后收益 | `+383.97%` | 每次信号切换按 `0.1%` 计算 |
| 买入持有收益 | `+301.59%` | 相同的日频回测窗口 |
| 估算扣费后最大回撤 | `-16.25%` | 最终手续费估计单元使用截断单日收益模型 |
| 已报告 Sharpe | `1.7001` | 使用止损与手续费调整前的信号收益计算 |
| 平均信号切换 | 每年约 `21` 次 | notebook 估算年化手续费拖累约为 `2.13%` |

已报告 Sharpe 和扣费后收益使用了两条不同的收益序列。扣费后 Sharpe 仍需要一次干净重算。

### Walk-forward 检查

| 检查 | 已记录结果 | 解读 |
|------|-----------:|------|
| 最终 BTC 工作流，平均验证 Sharpe | `0.6224` | 明显低于全样本结果，参数稳定性有限 |
| 较早的纯 MACD walk-forward，平均验证 Sharpe | `0.4348` | 平均值为正，各折差异明显 |

### 哪些结果较稳，哪些方向失效

| 实验 | 已记录结果 | 状态 |
|------|------------|------|
| BTC MACD + 情绪 + 3% 止损 | 全样本日线参考结果 | 仅作研究参考；止损阈值敏感性较高 |
| A 股纯择时归因 | `+65.28%`，Sharpe `1.1479` | 强于选股部分 |
| A 股三因子选股 | `+8.56%`，Sharpe `0.2423` | 弱 |
| BTC 多周期共振 | `+199.01%`，Sharpe `1.4897` | 低于更简单的全仓策略 |
| BTC 多空变体 | Sharpe `0.9833` 至 `1.1150` | 低于纯多头择时 |
| 日频收益目标 XGBoost | 准确率约 `51%` | 接近随机 |
| 小时级波动率分类器 | 准确率约 `67%` | 探索性结果；标签构造使用全样本信息 |
| 小时级 MACD + ML 扣费后 | `+48.42%`，Sharpe `1.1212` | 手续费显著压缩扣费前结果 |

---

## 🇨🇳 A 股因子研究

### 因子 IC 快照

| 因子 | IC 均值 | ICIR | 解读 |
|------|--------:|-----:|------|
| 20 日动量 | `-0.0023` | `-0.0112` | 当前样本内没有有效信号 |
| 5 日反转 | `0.0062` | `0.0323` | 当前样本内没有有效信号 |
| 换手率 | `0.0290` | `0.1089` | 弱 |
| 三因子合成 | `0.0328` | `0.2237` | 弱 |
| ROE | — | `0.0097` | 弱，且数据有限 |

### 收益归因

| 策略部分 | 累计收益 | Sharpe | 最大回撤 |
|----------|---------:|-------:|---------:|
| 三因子选股 | `+8.56%` | `0.2423` | `-22.73%` |
| 择时与风控 | `+65.28%` | `1.1479` | `-11.97%` |
| 20% 仓位的选股 + 风控 | `+16.75%` | `0.4341` | `-15.06%` |

这次归因显示，择时贡献了实验中的主要历史表现。成分股构造使用当前沪深 300 列表，因此 A 股研究可能包含幸存者偏差。

---

## ₿ BTC 择时研究

| 阶段 | 累计收益 | Sharpe | 最大回撤 |
|------|---------:|-------:|---------:|
| 默认 MACD `12,26,9` | `+135.44%` | `0.9987` | `-32.10%` |
| 优化 MACD `16,35,9` | `+338.95%` | `1.6079` | `-21.65%` |
| MACD + 恐贪指数 + 3% 止损 | 毛收益 `+423.22%` | 扣费前序列 `1.7001` | 模拟值 `-15.66%` |
| 最终手续费估计 | 净收益 `+383.97%` | 待重新计算 | `-16.25%` |

其他实验覆盖资金费率过滤、链上活跃地址、成交量、多周期确认、做空与动态仓位。即使这些分支降低了表现，notebook 仍保留对应记录。

---

## 🤖 机器学习信号

| 目标 | 频率 | 样本数 | 准确率 | 解读 |
|------|------|-------:|-------:|------|
| 未来 5 日收益超过 1% | 日频 | `1,123` | `51%` | 接近随机 |
| 未来 10 日收益为正 | 日频 | `1,123` | `45%` | 低于随机 |
| 24 小时价格方向 | 小时级 | `28,217` | `47%` | 接近随机 |
| 24 小时波动率水平 | 小时级 | `28,217` | `67%` | 探索性结果；阈值使用全样本计算 |

波动率分类器也被用于风险过滤。较高的分类分数没有消除高频策略中的手续费问题。

---

## ⚡ 安装

已保存的 notebook 最后一次使用 Python `3.13.5` 内核执行。

```bash
git clone https://github.com/bycht/quant-research.git
cd quant-research

python -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab pandas numpy matplotlib akshare ccxt requests xgboost scikit-learn

jupyter lab
```

Windows PowerShell 使用下面的命令激活环境：

```powershell
.\.venv\Scripts\Activate.ps1
```

仓库没有锁定依赖版本，也没有自动环境检查。不同版本的软件包可能产生不同结果。

---

## 🚀 复现研究

建议按照下面的顺序阅读和执行：

| 顺序 | Notebook | 用途 |
|-----:|----------|------|
| 1 | [`01_data/01_data_cleaning.ipynb`](../../01_data/01_data_cleaning.ipynb) | A 股数据获取、清洗与第一轮因子检查 |
| 2 | [`02_factors/02_factor_ictest.ipynb`](../../02_factors/02_factor_ictest.ipynb) | 动量、反转、换手率与合成因子 IC 检验 |
| 3 | [`03_backtest/03_backtest.ipynb`](../../03_backtest/03_backtest.ipynb) | A 股回测、风控、仓位与收益归因 |
| 4 | [`03_backtest/03_roe_factor.ipynb`](../../03_backtest/03_roe_factor.ipynb) | ROE 数据实验 |
| 5 | [`04_crypto/01_crypto_data.ipynb`](../../04_crypto/01_crypto_data.ipynb) | 加密数据、择时策略、验证与手续费检查 |
| 6 | [`02_factors/04_ml_factor.ipynb`](../../02_factors/04_ml_factor.ipynb) | 使用加密数据快照进行 XGBoost 实验 |

部分单元格会读取仓库中的 CSV 快照，另一些会调用公开市场数据接口。刷新 Binance 资金费率的代码目前假设本机代理位于 `127.0.0.1:7897`；在其他环境重跑前，请删除或调整代理配置。

这些 notebook 包含顺序执行的探索性单元格。建议重启内核后谨慎运行，并检查后续单元格继承了哪些变量和数据范围。

---

## 📐 方法与假设

| 主题 | 当前实现 |
|------|----------|
| 信号时点 | 策略信号通常会滞后一周期后再应用到收益 |
| BTC 手续费 | 最终估计在信号变化时扣除 `0.1%` |
| 滑点与价差 | 没有纳入 |
| 止损 | 通过把策略单日收益截断到指定阈值来模拟 |
| 参数搜索 | 测试多个 MACD 网格，同时保留全样本与 walk-forward 结果 |
| A 股股票池 | 使用当前沪深 300 成分股列表，可能存在幸存者偏差 |
| ML 波动率标签 | 使用全样本中位数阈值，包含测试期信息泄漏 |
| 可复现性 | 仓库提交了数据快照与输出，依赖版本没有锁定 |

这些假设会显著影响结果。面向生产的评估还需要点时股票池、清晰的训练与验证及测试边界、滑点、执行约束、扣费后风险指标和独立复跑。

---

## 🗂 数据快照

| 文件 | 行数 | 覆盖范围或用途 |
|------|-----:|----------------|
| `03_backtest/close_data.csv` | `781 × 296 个资产` | A 股收盘价面板 |
| `03_backtest/volume_data.csv` | `781 × 296 个资产` | A 股换手率面板 |
| `03_backtest/roe_data.csv` | `781 × 46 个资产` | 部分 ROE 面板 |
| `04_crypto/btc_daily.csv` | `1,183` | BTC/USDT 日线，2023-01-01 → 2026-03-28 |
| `04_crypto/btc_1h.csv` | `28,385` | BTC/USDT 小时线，2023-01-01 → 2026-03-28 |
| `04_crypto/btc_funding_full.csv` | `7,174` | BTC 永续合约资金费率 |
| `04_crypto/btc_fng.csv` | `2,000` | 恐惧与贪婪指数 |
| `04_crypto/btc_active_addr.csv` | `2,000` | 链上活跃地址快照 |
| `04_crypto/crypto_close.csv` | `1,183 × 10 个资产` | 多币种收盘价面板 |

已提交的市场数据可能涉及许可、再分发、修订与时间戳问题。用于其他项目之前，请核对数据源条款。

---

## 📂 项目结构

```text
quant-research/
├── README.md
├── README_CN.md
├── 01_data/
│   └── 01_data_cleaning.ipynb
├── 02_factors/
│   ├── 02_factor_ictest.ipynb
│   └── 04_ml_factor.ipynb
├── 03_backtest/
│   ├── 03_backtest.ipynb
│   ├── 03_roe_factor.ipynb
│   ├── close_data.csv
│   ├── volume_data.csv
│   └── roe_data.csv
└── 04_crypto/
    ├── 01_crypto_data.ipynb
    ├── btc_daily.csv
    ├── btc_1h.csv
    ├── btc_funding_full.csv
    ├── btc_fng.csv
    ├── btc_active_addr.csv
    └── crypto_close.csv
```

仓库当前没有 `02_live_trading.ipynb` 或实盘执行模块。

---

## 📌 局限

- 这是一份基于历史数据与探索性 notebook 的研究记录。
- 全样本结果包含模型选择和参数选择风险。
- 最终扣费后 BTC 收益与已报告 Sharpe 来自不同收益序列。
- 日线止损模型没有纳入日内路径、跳空、订单簿深度、价差与滑点。
- 过紧的单日收益截断会机械性放大模拟收益，无法代表可执行的止损行为。
- A 股股票池可能包含幸存者偏差。
- ML 波动率标签使用了全数据集信息。
- 数据提供方修订历史数据或依赖版本变化后，保存结果可能发生变化。
- 仓库没有券商接入、订单管理、风险服务、监控或实盘交易保护机制。

内容仅用于研究与教育，不提供投资建议或生产交易系统。

---

<div align="center">

**当假设与失败过程都可检查时，研究结果才更有价值。**

<br>

维护者：[bycht](https://github.com/bycht)

</div>
