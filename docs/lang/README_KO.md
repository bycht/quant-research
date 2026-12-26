<div align="center">

# 📈 quant-research

### *성공, 실패, 가정을 모두 보이는 곳에 남기세요.*

[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](#-연구-재현) [![Python 3.13](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](#-설치) [![Data](https://img.shields.io/badge/Data-through%202026--03--28-0D9488)](#-데이터-스냅샷) [![Last Commit](https://img.shields.io/github/last-commit/bycht/quant-research?color=7C3AED)](https://github.com/bycht/quant-research/commits/main) [![Stars](https://img.shields.io/github/stars/bycht/quant-research?style=social)](https://github.com/bycht/quant-research)

[![A-shares](https://img.shields.io/badge/A--shares-factor%20research-E11D48)](#-중국-a주식-팩터-연구) [![Crypto](https://img.shields.io/badge/Crypto-BTC%20timing-F59E0B)](#-btc-타이밍-연구) [![Machine Learning](https://img.shields.io/badge/ML-XGBoost-65A30D)](#-머신-러닝-신호) [![Backtest Only](https://img.shields.io/badge/Use-backtest%20only-EF4444)](#-한계)

<br>

<table>
<tr><td align="left">

🧪 &nbsp;약한 팩터와 실패한 전략 아이디어까지 포함한 전체 연구 경로를 살펴보고 싶나요?<br>
💸 &nbsp;수익률 옆에서 거래 비용, 성과 귀속, 낙폭, 검증 결과를 함께 확인하고 싶나요?<br>
🗂️ &nbsp;셀 단위로 검토할 수 있는 Notebook과 데이터 스냅샷을 선호하나요?

</td></tr>
</table>

### ✨ quant-research는 체계적인 전략 실험을 공개한 Notebook 기록입니다.

**데이터 → 가설 → 신호 → 백테스트 → 검증 → 기록된 발견**

<br>

[📣 스냅샷](#-연구-스냅샷) · [🧪 트랙](#-연구-트랙) · [🏆 결과](#-기록된-결과) · [⚡ 설치](#-설치) · [🚀 재현](#-연구-재현) · [📐 방법론](#-방법론과-가정) · [🗂 데이터](#-데이터-스냅샷) · [📂 구조](#-프로젝트-구조) · [📌 한계](#-한계)

[**English**](../../README.md) · [**简体中文**](README_ZH.md) · [**Español**](README_ES.md) · [**Deutsch**](README_DE.md) · [**日本語**](README_JA.md) · [**Русский**](README_RU.md) · [**Português**](README_PT.md) · [**한국어**](README_KO.md)

</div>

---

## 📣 연구 스냅샷

| 항목 | 현재 저장소 상태 |
|------|------------------|
| **형식** | 저장된 출력이 포함된 주요 Jupyter Notebook 6개 |
| **연구 트랙** | 중국 A주식 팩터, BTC/USDT 타이밍, XGBoost 신호 |
| **중국 A주식 스냅샷** | 2023-01-03부터 2026-03-27까지 |
| **암호화폐 스냅샷** | 2026-03-28까지의 일간 및 시간별 데이터 |
| **실행 범위** | 백테스트와 탐색적 분석만 포함 |
| **프로덕션 계층** | 실거래 모듈, CLI, 패키지, 테스트 모음, CI 워크플로 없음 |

이 저장소는 더 많은 필터, 비용, 주기, 모델을 시험하면서 결론이 어떻게 바뀌었는지 기록합니다. 부정적인 결과도 연구 이력의 일부로 남아 있습니다.

---

## 🧪 연구 트랙

| 트랙 | 핵심 질문 | 주요 결과물 |
|------|-----------|-------------|
| 🇨🇳 **중국 A주식 팩터** | 모멘텀, 반전, 회전율, ROE가 횡단면 수익률을 설명하는가? | IC 테스트, 복합 팩터, 위험 관리 백테스트, 수익 귀속 |
| ₿ **BTC 타이밍** | 추세, 심리, 펀딩비, 손절 규칙이 BTC/USDT 타이밍 전략을 개선하는가? | 매개변수 탐색, 워크포워드 검사, 비용 추정, 실패한 확장안 |
| 🤖 **머신 러닝** | XGBoost가 미래 수익률 목표 또는 변동성 국면을 분류할 수 있는가? | 일간 및 시간별 분류, 위험 필터, 수수료 영향 실험 |

```mermaid
flowchart LR
    A([데이터 스냅샷])

    A --> B[중국 A주식 팩터] --> E[IC 테스트] --> F[성과 귀속] --> L([기록된 발견])
    A --> C[BTC 타이밍] --> G[매개변수 탐색] --> H[워크포워드] --> I[비용 확인] --> L
    A --> D[XGBoost 신호] --> J[방향 모델] --> K[변동성 모델] --> L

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

## 🏆 기록된 결과

이 수치는 현재 저장소 스냅샷에 저장된 Notebook 출력입니다. 아래에 나열한 가정에 따라 수행한 과거 실험을 설명합니다.

### BTC 전체 표본 백테스트 스냅샷

문서에 기록한 참조용 전체 표본 변형은 `MACD(16,35,9)`, `80` 미만의 Fear & Greed 필터, 시뮬레이션된 일간 `3%` 손절 규칙을 결합합니다. Notebook은 더 엄격한 `1%`와 `2%` 절단 임계값에서 `+1335.98%`와 `+612.25%`도 기록하며, 이 단순화된 모델에서 손절 선택의 민감도가 매우 높음을 보여 줍니다.

| 지표 | 기록값 | 해석 |
|------|-------:|------|
| 표본 | 2023-01-01 → 2026-03-28 | BTC/USDT 일간 스냅샷 |
| 총 누적 수익률 | `+423.22%` | 최종 거래 비용 추정 전 |
| 비용 차감 후 추정 수익률 | `+383.97%` | 신호 변경 1회당 `0.1%` 적용 |
| 매수 후 보유 수익률 | `+301.59%` | 같은 일간 백테스트 기간 |
| 비용 차감 후 추정 최대 낙폭 | `-16.25%` | 일간 손절 수익률 절단 모델을 사용한 최종 비용 추정 셀 |
| 보고된 Sharpe | `1.7001` | 손절 및 수수료 조정 전 신호 수익률로 계산 |
| 연평균 신호 변경 횟수 | 약 `21`회 | Notebook은 연간 약 `2.13%`의 수수료 영향을 추정 |

보고된 Sharpe와 비용 차감 후 수익률은 서로 다른 수익률 계열을 사용합니다. 비용 차감 후 Sharpe는 정확하게 다시 계산해야 합니다.

### 워크포워드 검사

| 검사 | 기록 결과 | 해석 |
|------|----------:|------|
| 최종 BTC 워크플로, 평균 검증 Sharpe | `0.6224` | 전체 표본 결과보다 낮아 매개변수 안정성이 제한적 |
| 이전 MACD 단독 워크포워드, 평균 검증 Sharpe | `0.4348` | 평균은 양수지만 fold별 차이가 큼 |

### 유지된 결과와 실패한 결과

| 실험 | 기록 결과 | 상태 |
|------|-----------|------|
| BTC MACD＋심리＋3% 손절 | 참조용 전체 표본 일간 결과 | 이 스냅샷 안에서는 유망하며 손절 임계값 민감도가 높음 |
| 중국 A주식 타이밍 단독 귀속 | `+65.28%`, Sharpe `1.1479` | 종목 선택 부분보다 강함 |
| 중국 A주식 3팩터 선택 | `+8.56%`, Sharpe `0.2423` | 약함 |
| BTC 다중 시간대 일치 | `+199.01%`, Sharpe `1.4897` | 단순한 전체 포지션 전략보다 낮음 |
| BTC 롱숏 변형 | Sharpe `0.9833`～`1.1150` | 롱 전용 타이밍보다 낮음 |
| 일간 수익률 목표 XGBoost | 정확도 약 `51%` | 무작위에 가까움 |
| 시간별 변동성 분류기 | 정확도 약 `67%` | 탐색 단계이며 라벨 구성에 전체 표본 정보가 누출됨 |
| 시간별 MACD＋ML 비용 차감 후 | `+48.42%`, Sharpe `1.1212` | 수수료 영향으로 비용 차감 전 결과가 크게 감소 |

---

## 🇨🇳 중국 A주식 팩터 연구

### 팩터 IC 스냅샷

| 팩터 | IC 평균 | ICIR | 해석 |
|------|--------:|-----:|------|
| 20일 모멘텀 | `-0.0023` | `-0.0112` | 이 표본에서 유용한 신호 없음 |
| 5일 반전 | `0.0062` | `0.0323` | 이 표본에서 유용한 신호 없음 |
| 회전율 | `0.0290` | `0.1089` | 약함 |
| 3팩터 복합 | `0.0328` | `0.2237` | 약함 |
| ROE | — | `0.0097` | 약하고 데이터도 제한적 |

### 수익 귀속

| 전략 부분 | 누적 수익률 | Sharpe | 최대 낙폭 |
|-----------|------------:|-------:|----------:|
| 3팩터 선택 | `+8.56%` | `0.2423` | `-22.73%` |
| 타이밍과 위험 관리 | `+65.28%` | `1.1479` | `-11.97%` |
| 20% 포지션 선택＋위험 관리 | `+16.75%` | `0.4341` | `-15.06%` |

이 귀속 분석은 실험의 과거 성과가 주로 타이밍에서 나왔음을 가리킵니다. 구성 종목을 만들 때 현재 CSI 300 목록을 사용하므로 중국 A주식 연구에는 생존 편향이 포함될 수 있습니다.

---

## ₿ BTC 타이밍 연구

| 단계 | 누적 수익률 | Sharpe | 최대 낙폭 |
|------|------------:|-------:|----------:|
| 기본 MACD `12,26,9` | `+135.44%` | `0.9987` | `-32.10%` |
| 최적화 MACD `16,35,9` | `+338.95%` | `1.6079` | `-21.65%` |
| MACD＋Fear & Greed＋3% 손절 | 총 `+423.22%` | 비용 차감 전 계열 `1.7001` | 시뮬레이션 `-15.66%` |
| 최종 비용 추정 | 순 `+383.97%` | 재계산 대기 | `-16.25%` |

추가 실험에는 펀딩비 필터, 온체인 활성 주소, 거래량, 다중 시간대 확인, 공매도, 동적 포지션 크기 조절이 포함됩니다. 성과를 낮춘 분기도 Notebook에 그대로 남아 있습니다.

---

## 🤖 머신 러닝 신호

| 예측 대상 | 주기 | 표본 수 | 정확도 | 해석 |
|-----------|------|--------:|-------:|------|
| 5일 수익률 1% 초과 | 일간 | `1,123` | `51%` | 무작위에 가까움 |
| 10일 양의 수익률 | 일간 | `1,123` | `45%` | 무작위보다 낮음 |
| 24시간 가격 방향 | 시간별 | `28,217` | `47%` | 무작위에 가까움 |
| 24시간 변동성 수준 | 시간별 | `28,217` | `67%` | 탐색 단계이며 임계값에 전체 표본 사용 |

변동성 분류기는 위험 필터로도 시험했습니다. 더 높은 분류 점수도 고빈도 전략의 수수료 문제를 없애지는 못했습니다.

---

## ⚡ 설치

저장된 Notebook은 마지막으로 Python `3.13.5` 커널에서 실행되었습니다.

```bash
git clone https://github.com/bycht/quant-research.git
cd quant-research

python -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab pandas numpy matplotlib akshare ccxt requests xgboost scikit-learn

jupyter lab
```

Windows PowerShell에서는 다음 명령으로 환경을 활성화하세요.

```powershell
.\.venv\Scripts\Activate.ps1
```

저장소에는 lockfile이나 자동 환경 검사가 없습니다. 패키지 동작은 버전에 따라 달라질 수 있습니다.

---

## 🚀 연구 재현

권장 읽기 및 실행 순서:

| 순서 | Notebook | 목적 |
|-----:|----------|------|
| 1 | [`01_data/01_data_cleaning.ipynb`](../../01_data/01_data_cleaning.ipynb) | 중국 A주식 데이터 수집, 정리, 첫 팩터 검사 |
| 2 | [`02_factors/02_factor_ictest.ipynb`](../../02_factors/02_factor_ictest.ipynb) | 모멘텀, 반전, 회전율, 복합 IC 테스트 |
| 3 | [`03_backtest/03_backtest.ipynb`](../../03_backtest/03_backtest.ipynb) | 중국 A주식 백테스트, 위험 관리, 포지션 크기, 성과 귀속 |
| 4 | [`03_backtest/03_roe_factor.ipynb`](../../03_backtest/03_roe_factor.ipynb) | ROE 데이터 실험 |
| 5 | [`04_crypto/01_crypto_data.ipynb`](../../04_crypto/01_crypto_data.ipynb) | 암호화폐 데이터, 타이밍 전략, 검증, 비용 검사 |
| 6 | [`02_factors/04_ml_factor.ipynb`](../../02_factors/04_ml_factor.ipynb) | 암호화폐 데이터 스냅샷을 사용한 XGBoost 실험 |

일부 셀은 커밋된 CSV 스냅샷을 불러오고 다른 셀은 공개 시장 데이터 엔드포인트를 호출합니다. Binance 펀딩비 섹션을 새로 고칠 때 현재는 `127.0.0.1:7897`의 로컬 프록시를 가정합니다. 다른 환경에서 다시 실행하기 전에 이 프록시 설정을 제거하거나 조정하세요.

Notebook에는 순차적인 탐색 셀이 들어 있습니다. 커널을 다시 시작해 신중하게 실행하고, 뒤의 셀이 어떤 변수와 데이터 범위를 이어받는지 확인하세요.

---

## 📐 방법론과 가정

| 항목 | 현재 구현 |
|------|-----------|
| 신호 시점 | 전략 신호는 일반적으로 수익률에 적용하기 전에 한 기간 이동 |
| BTC 거래 비용 | 최종 추정에서 신호가 바뀔 때 `0.1%` 차감 |
| 슬리피지와 스프레드 | 미포함 |
| 손절 | 일간 전략 수익률을 선택한 임계값에서 잘라 시뮬레이션 |
| 매개변수 탐색 | 여러 MACD 그리드를 검사하고 전체 표본과 워크포워드 결과를 모두 유지 |
| 중국 A주식 유니버스 | 현재 CSI 300 구성 종목을 가져와 만들며 생존 편향 가능성 존재 |
| ML 변동성 라벨 | 전체 표본 중앙값 임계값을 사용해 테스트 기간 정보가 누출됨 |
| 재현성 | 데이터 스냅샷과 출력을 커밋했으며 의존성 버전은 고정하지 않음 |

이 가정들은 결과에 큰 영향을 줍니다. 프로덕션 수준 평가에는 시점별 유니버스, 명확한 학습・검증・테스트 경계, 슬리피지, 실행 제약, 비용 차감 후 위험 지표, 독립적인 재실행이 필요합니다.

---

## 🗂 데이터 스냅샷

| 파일 | 행 | 범위 또는 역할 |
|------|---:|----------------|
| `03_backtest/close_data.csv` | `781 × 296개 자산` | 중국 A주식 종가 패널 |
| `03_backtest/volume_data.csv` | `781 × 296개 자산` | 중국 A주식 회전율 패널 |
| `03_backtest/roe_data.csv` | `781 × 46개 자산` | 일부 ROE 패널 |
| `04_crypto/btc_daily.csv` | `1,183` | BTC/USDT 일간, 2023-01-01 → 2026-03-28 |
| `04_crypto/btc_1h.csv` | `28,385` | BTC/USDT 시간별, 2023-01-01 → 2026-03-28 |
| `04_crypto/btc_funding_full.csv` | `7,174` | BTC 무기한 선물 펀딩비 |
| `04_crypto/btc_fng.csv` | `2,000` | Fear & Greed Index |
| `04_crypto/btc_active_addr.csv` | `2,000` | 온체인 활성 주소 스냅샷 |
| `04_crypto/crypto_close.csv` | `1,183 × 10개 자산` | 여러 암호화폐 종가 패널 |

커밋된 시장 데이터에는 라이선스, 재배포, 수정, 타임스탬프 관련 고려 사항이 있을 수 있습니다. 다른 곳에서 재사용하기 전에 출처의 이용 약관을 확인하세요.

---

## 📂 프로젝트 구조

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

현재 저장소에는 `02_live_trading.ipynb` 또는 실거래 실행 모듈이 없습니다.

---

## 📌 한계

- 이 저장소는 과거 데이터와 탐색적 Notebook으로 만든 연구 기록입니다.
- 전체 표본 결과에는 모델 및 매개변수 선택 위험이 포함됩니다.
- 최종 비용 차감 후 BTC 수익률과 보고된 Sharpe는 서로 다른 수익률 계열에서 나옵니다.
- 일간 손절 모델은 장중 경로, 갭, 호가창 깊이, 스프레드, 슬리피지를 포함하지 않습니다.
- 지나치게 엄격한 일간 수익률 절단은 시뮬레이션 수익률을 기계적으로 부풀릴 수 있으며 실행 가능한 손절 동작을 나타내지 않습니다.
- 중국 A주식 유니버스에는 생존 편향이 포함될 수 있습니다.
- ML 변동성 라벨은 전체 데이터 세트의 정보를 사용합니다.
- 데이터 제공자가 과거 기록을 수정하거나 의존성이 바뀌면 저장된 출력과 다른 결과가 나올 수 있습니다.
- 브로커 연동, 주문 관리, 위험 서비스, 모니터링, 실거래 안전장치는 포함하지 않습니다.

연구 및 교육 목적으로만 제공합니다. 투자 조언이나 프로덕션 거래 시스템을 제공하지 않습니다.

---

<div align="center">

**가정과 실패를 계속 살펴볼 수 있을 때 연구 결과는 유용합니다.**

<br>

Maintained by [bycht](https://github.com/bycht)

</div>
