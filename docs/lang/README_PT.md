<div align="center">

# 📈 quant-research

### *Mantenha visíveis os acertos, as falhas e as premissas.*

[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](#-reproduzir-a-pesquisa) [![Python 3.13](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](#-instalação) [![Data](https://img.shields.io/badge/Data-through%202026--03--28-0D9488)](#-instantâneos-de-dados) [![Last Commit](https://img.shields.io/github/last-commit/bycht/quant-research?color=7C3AED)](https://github.com/bycht/quant-research/commits/main) [![Stars](https://img.shields.io/github/stars/bycht/quant-research?style=social)](https://github.com/bycht/quant-research)

[![A-shares](https://img.shields.io/badge/A--shares-factor%20research-E11D48)](#-pesquisa-de-fatores-de-ações-a) [![Crypto](https://img.shields.io/badge/Crypto-BTC%20timing-F59E0B)](#-pesquisa-de-timing-de-btc) [![Machine Learning](https://img.shields.io/badge/ML-XGBoost-65A30D)](#-sinais-de-aprendizado-de-máquina) [![Backtest Only](https://img.shields.io/badge/Use-backtest%20only-EF4444)](#-limitações)

<br>

<table>
<tr><td align="left">

🧪 &nbsp;Quer inspecionar todo o percurso da pesquisa, incluindo fatores fracos e ideias de estratégia que falharam?<br>
💸 &nbsp;Precisa manter custos de transação, atribuição, drawdown e validação visíveis ao lado dos retornos?<br>
🗂️ &nbsp;Prefere notebooks e instantâneos de dados que possam ser examinados célula por célula?

</td></tr>
</table>

### ✨ quant-research é um registro público de notebooks para experimentos com estratégias sistemáticas.

**Dados → hipótese → sinal → backtest → validação → conclusão documentada**

<br>

[📣 Resumo](#-resumo-da-pesquisa) · [🧪 Linhas](#-linhas-de-pesquisa) · [🏆 Resultados](#-resultados-registrados) · [⚡ Instalação](#-instalação) · [🚀 Reproduzir](#-reproduzir-a-pesquisa) · [📐 Metodologia](#-metodologia-e-premissas) · [🗂 Dados](#-instantâneos-de-dados) · [📂 Estrutura](#-estrutura-do-projeto) · [📌 Limitações](#-limitações)

[**English**](../../README.md) · [**简体中文**](README_ZH.md) · [**Español**](README_ES.md) · [**Deutsch**](README_DE.md) · [**日本語**](README_JA.md) · [**Русский**](README_RU.md) · [**Português**](README_PT.md) · [**한국어**](README_KO.md)

</div>

---

## 📣 Resumo da pesquisa

| Item | Estado atual do repositório |
|------|-----------------------------|
| **Formato** | Seis notebooks Jupyter principais com saídas salvas |
| **Linhas de pesquisa** | Fatores de ações A, timing de BTC/USDT e sinais XGBoost |
| **Instantâneo de ações A** | De 2023-01-03 a 2026-03-27 |
| **Instantâneo de cripto** | Dados diários e horários até 2026-03-28 |
| **Execução** | Apenas backtests e análise exploratória |
| **Camada de produção** | Sem módulo de trading ao vivo, CLI, pacote, suíte de testes ou fluxo de CI |

Este repositório registra como as conclusões mudaram conforme novos filtros, custos, frequências e modelos foram testados. Os resultados negativos continuam fazendo parte do histórico da pesquisa.

---

## 🧪 Linhas de pesquisa

| Linha | Pergunta principal | Principais artefatos |
|-------|--------------------|----------------------|
| 🇨🇳 **Fatores de ações A** | Momentum, reversão, giro e ROE explicam os retornos transversais? | Testes de IC, fator composto, backtest com controle de risco e atribuição de retorno |
| ₿ **Timing de BTC** | Tendência, sentimento, funding e regras de stop podem melhorar uma estratégia de timing de BTC/USDT? | Busca de parâmetros, verificações walk-forward, estimativa de custos e extensões que falharam |
| 🤖 **Aprendizado de máquina** | O XGBoost pode classificar alvos de retorno futuro ou regimes de volatilidade? | Classificação diária e horária, filtro de risco e experimento de impacto das taxas |

```mermaid
flowchart LR
    A([Instantâneos de dados])

    A --> B[Fatores de ações A] --> E[Testes de IC] --> F[Atribuição] --> L([Conclusões registradas])
    A --> C[Timing de BTC] --> G[Busca de parâmetros] --> H[Walk-forward] --> I[Verificação de custos] --> L
    A --> D[Sinais XGBoost] --> J[Modelos de direção] --> K[Modelos de volatilidade] --> L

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

## 🏆 Resultados registrados

Estes números são saídas salvas dos notebooks no instantâneo do repositório. Eles descrevem experimentos históricos sob as premissas listadas abaixo.

### Instantâneo do backtest de BTC na amostra completa

A variante de referência documentada para a amostra completa combina `MACD(16,35,9)`, um filtro Fear & Greed abaixo de `80` e uma regra diária simulada de stop de `3%`. O notebook também registra `+1335.98%` e `+612.25%` com limites de corte mais apertados de `1%` e `2%`, o que torna a seleção do stop altamente sensível a esse modelo simplificado.

| Métrica | Valor registrado | Interpretação |
|---------|-----------------:|---------------|
| Amostra | 2023-01-01 → 2026-03-28 | Instantâneo diário de BTC/USDT |
| Retorno acumulado bruto | `+423.22%` | Antes da estimativa final de custos de transação |
| Retorno estimado após custos | `+383.97%` | Usa `0.1%` por mudança de sinal |
| Retorno de comprar e manter | `+301.59%` | Mesma janela diária do backtest |
| Drawdown máximo estimado após custos | `-16.25%` | Célula final de estimativa de custos com o modelo de stop diário limitado |
| Sharpe reportado | `1.7001` | Calculado com retornos de sinal anteriores aos ajustes de stop e taxas |
| Média de mudanças de sinal | Cerca de `21` por ano | O notebook estima aproximadamente `2.13%` de impacto anual das taxas |

O Sharpe reportado e o retorno após custos usam séries de retorno diferentes. Um Sharpe após custos ainda precisa ser recalculado de forma consistente.

### Verificação walk-forward

| Verificação | Resultado registrado | Leitura |
|-------------|---------------------:|---------|
| Fluxo final de BTC, Sharpe médio de validação | `0.6224` | Menor que o resultado da amostra completa; a estabilidade dos parâmetros é limitada |
| Walk-forward anterior apenas com MACD, Sharpe médio de validação | `0.4348` | Média positiva com variação significativa entre as partições |

### O que se sustentou e o que falhou

| Experimento | Resultado registrado | Status |
|-------------|----------------------|--------|
| BTC MACD + sentimento + stop de 3% | Resultado diário de referência na amostra completa | Apenas como referência de pesquisa; a sensibilidade ao limite do stop é alta |
| Atribuição de ações A apenas com timing | `+65.28%`, Sharpe `1.1479` | Mais forte que a parte de seleção de ações |
| Seleção de três fatores em ações A | `+8.56%`, Sharpe `0.2423` | Fraca |
| Confluência de múltiplos timeframes em BTC | `+199.01%`, Sharpe `1.4897` | Menor que a estratégia mais simples de posição completa |
| Variantes long-short de BTC | Sharpe de `0.9833` a `1.1150` | Menores que o timing apenas comprado |
| XGBoost diário com alvo de retorno | Acurácia próxima de `51%` | Perto do aleatório |
| Classificador horário de volatilidade | Acurácia próxima de `67%` | Exploratório; a construção dos rótulos vaza informações da amostra completa |
| MACD horário + ML após custos | `+48.42%`, Sharpe `1.1212` | O impacto das taxas reduz materialmente o resultado antes dos custos |

---

## 🇨🇳 Pesquisa de fatores de ações A

### Instantâneo do IC dos fatores

| Fator | Média do IC | ICIR | Leitura |
|-------|------------:|-----:|---------|
| Momentum de 20 dias | `-0.0023` | `-0.0112` | Nenhum sinal útil nesta amostra |
| Reversão de 5 dias | `0.0062` | `0.0323` | Nenhum sinal útil nesta amostra |
| Giro | `0.0290` | `0.1089` | Fraco |
| Composto de três fatores | `0.0328` | `0.2237` | Fraco |
| ROE | — | `0.0097` | Fraco e limitado pelos dados |

### Atribuição de retorno

| Componente da estratégia | Retorno acumulado | Sharpe | Drawdown máximo |
|--------------------------|------------------:|-------:|----------------:|
| Seleção de três fatores | `+8.56%` | `0.2423` | `-22.73%` |
| Timing e controle de risco | `+65.28%` | `1.1479` | `-11.97%` |
| Seleção + controle de risco com posição de 20% | `+16.75%` | `0.4341` | `-15.06%` |

A atribuição aponta o timing como a principal fonte de desempenho histórico neste experimento. A construção do universo usa a lista atual de componentes do CSI 300, portanto o estudo de ações A pode conter viés de sobrevivência.

---

## ₿ Pesquisa de timing de BTC

| Etapa | Retorno acumulado | Sharpe | Drawdown máximo |
|-------|------------------:|-------:|----------------:|
| MACD padrão `12,26,9` | `+135.44%` | `0.9987` | `-32.10%` |
| MACD otimizado `16,35,9` | `+338.95%` | `1.6079` | `-21.65%` |
| MACD + Fear & Greed + stop de 3% | `+423.22%` bruto | `1.7001` na série anterior aos custos | `-15.66%` simulado |
| Estimativa final de custos | `+383.97%` líquido | Recálculo pendente | `-16.25%` |

Experimentos adicionais incluem filtros de taxa de funding, endereços ativos on-chain, volume, confirmação em múltiplos timeframes, venda a descoberto e dimensionamento dinâmico de posições. O notebook mantém essas ramificações mesmo quando reduzem o desempenho.

---

## 🤖 Sinais de aprendizado de máquina

| Alvo | Frequência | Amostras | Acurácia | Leitura |
|------|------------|---------:|---------:|---------|
| Retorno em 5 dias acima de 1% | Diária | `1,123` | `51%` | Perto do aleatório |
| Retorno positivo em 10 dias | Diária | `1,123` | `45%` | Abaixo do aleatório |
| Direção do preço em 24 horas | Horária | `28,217` | `47%` | Perto do aleatório |
| Nível de volatilidade em 24 horas | Horária | `28,217` | `67%` | Exploratório; o limite usa a amostra completa |

O classificador de volatilidade também foi testado como filtro de risco. Sua pontuação de classificação mais alta não eliminou o problema das taxas na estratégia de maior frequência.

---

## ⚡ Instalação

Os notebooks salvos foram executados pela última vez com kernels Python `3.13.5`.

```bash
git clone https://github.com/bycht/quant-research.git
cd quant-research

python -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab pandas numpy matplotlib akshare ccxt requests xgboost scikit-learn

jupyter lab
```

No Windows PowerShell, ative o ambiente com:

```powershell
.\.venv\Scripts\Activate.ps1
```

O repositório não possui lockfile nem verificação automatizada do ambiente. O comportamento dos pacotes pode variar entre versões.

---

## 🚀 Reproduzir a pesquisa

Ordem sugerida de leitura e execução:

| Ordem | Notebook | Finalidade |
|------:|----------|------------|
| 1 | [`01_data/01_data_cleaning.ipynb`](../../01_data/01_data_cleaning.ipynb) | Aquisição e limpeza de ações A, além das primeiras verificações de fatores |
| 2 | [`02_factors/02_factor_ictest.ipynb`](../../02_factors/02_factor_ictest.ipynb) | Testes de IC de momentum, reversão, giro e fator composto |
| 3 | [`03_backtest/03_backtest.ipynb`](../../03_backtest/03_backtest.ipynb) | Backtest de ações A, controle de risco, dimensionamento de posição e atribuição |
| 4 | [`03_backtest/03_roe_factor.ipynb`](../../03_backtest/03_roe_factor.ipynb) | Experimento com dados de ROE |
| 5 | [`04_crypto/01_crypto_data.ipynb`](../../04_crypto/01_crypto_data.ipynb) | Dados de cripto, estratégias de timing, validação e verificações de custos |
| 6 | [`02_factors/04_ml_factor.ipynb`](../../02_factors/04_ml_factor.ipynb) | Experimentos XGBoost com os instantâneos de dados de cripto |

Algumas células carregam instantâneos CSV versionados; outras consultam endpoints públicos de dados de mercado. A atualização da seção de taxas de funding da Binance pressupõe atualmente um proxy local em `127.0.0.1:7897`. Remova ou adapte essa configuração antes de executá-la novamente em outro ambiente.

Os notebooks contêm células exploratórias sequenciais. Reinicie o kernel e execute com cuidado, verificando quais variáveis e intervalos de dados cada célula posterior herda.

---

## 📐 Metodologia e premissas

| Tema | Implementação atual |
|------|---------------------|
| Momento do sinal | Os sinais da estratégia geralmente são deslocados em um período antes da aplicação do retorno |
| Custo de transação de BTC | A estimativa final subtrai `0.1%` quando o sinal muda |
| Slippage e spread | Omitidos |
| Stop loss | Simulado ao limitar o retorno diário da estratégia ao limite escolhido |
| Busca de parâmetros | Várias grades de MACD são testadas; resultados da amostra completa e walk-forward são mantidos |
| Universo de ações A | Construído a partir de uma consulta atual dos componentes do CSI 300, com possível viés de sobrevivência |
| Rótulo de volatilidade de ML | Usa um limite mediano da amostra completa, o que vaza informações do período de teste |
| Reprodutibilidade | Instantâneos de dados e saídas são versionados; as versões das dependências não são fixadas |

Essas premissas afetam materialmente os resultados. Uma avaliação com qualidade de produção exigiria universos point-in-time, fronteiras limpas entre treino, validação e teste, slippage, restrições de execução, métricas de risco após custos e novas execuções independentes.

---

## 🗂 Instantâneos de dados

| Arquivo | Linhas | Cobertura ou função |
|---------|-------:|---------------------|
| `03_backtest/close_data.csv` | `781 × 296 ativos` | Painel de preços de fechamento de ações A |
| `03_backtest/volume_data.csv` | `781 × 296 ativos` | Painel de giro de ações A |
| `03_backtest/roe_data.csv` | `781 × 46 ativos` | Painel parcial de ROE |
| `04_crypto/btc_daily.csv` | `1,183` | BTC/USDT diário, 2023-01-01 → 2026-03-28 |
| `04_crypto/btc_1h.csv` | `28,385` | BTC/USDT horário, 2023-01-01 → 2026-03-28 |
| `04_crypto/btc_funding_full.csv` | `7,174` | Taxa de funding perpétuo de BTC |
| `04_crypto/btc_fng.csv` | `2,000` | Índice Fear & Greed |
| `04_crypto/btc_active_addr.csv` | `2,000` | Instantâneo de endereços ativos on-chain |
| `04_crypto/crypto_close.csv` | `1,183 × 10 ativos` | Painel de preços de fechamento de múltiplas criptomoedas |

Os dados de mercado versionados podem envolver questões de licença, redistribuição, revisão e marcação temporal. Verifique os termos das fontes antes de reutilizá-los em outro lugar.

---

## 📂 Estrutura do projeto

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

Atualmente, não existe `02_live_trading.ipynb` nem módulo de execução ao vivo no repositório.

---

## 📌 Limitações

- Este repositório é um arquivo de pesquisa construído com dados históricos e notebooks exploratórios.
- Os resultados da amostra completa incluem risco de seleção de modelo e parâmetros.
- O retorno final de BTC após custos e o Sharpe reportado vêm de séries de retorno diferentes.
- O modelo de stop diário omite trajetória intradiária, gaps, profundidade do livro de ordens, spread e slippage.
- Um corte diário de retorno excessivamente apertado pode inflar mecanicamente os retornos simulados e não representa um stop loss executável.
- O universo de ações A pode conter viés de sobrevivência.
- O rótulo de volatilidade de ML usa informações de todo o conjunto de dados.
- As saídas salvas podem mudar quando os provedores de dados revisam o histórico ou quando as dependências mudam.
- Não há integração com corretoras, gestão de ordens, serviço de risco, monitoramento ou proteções para trading ao vivo.

Apenas para pesquisa e educação. Não é fornecido aconselhamento de investimento nem sistema de trading de produção.

---

<div align="center">

**Um resultado de pesquisa é útil quando suas premissas e falhas permanecem inspecionáveis.**

<br>

Mantido por [bycht](https://github.com/bycht)

</div>
