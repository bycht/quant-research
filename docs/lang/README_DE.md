<div align="center">

# 📈 quant-research

### *Halte Erfolge, Fehlschläge und Annahmen sichtbar.*

[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](#-forschung-reproduzieren) [![Python 3.13](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](#-installation) [![Daten](https://img.shields.io/badge/Data-through%202026--03--28-0D9488)](#-datenschnappschüsse) [![Letzter Commit](https://img.shields.io/github/last-commit/bycht/quant-research?color=7C3AED)](https://github.com/bycht/quant-research/commits/main) [![Sterne](https://img.shields.io/github/stars/bycht/quant-research?style=social)](https://github.com/bycht/quant-research)

[![A-Aktien](https://img.shields.io/badge/A--shares-factor%20research-E11D48)](#-a-aktien-faktorforschung) [![Krypto](https://img.shields.io/badge/Crypto-BTC%20timing-F59E0B)](#-btc-timing-forschung) [![Maschinelles Lernen](https://img.shields.io/badge/ML-XGBoost-65A30D)](#-signale-des-maschinellen-lernens) [![Nur Backtest](https://img.shields.io/badge/Use-backtest%20only-EF4444)](#-einschränkungen)

<br>

<table>
<tr><td align="left">

🧪 &nbsp;Du möchtest den vollständigen Forschungsweg einschließlich schwacher Faktoren und gescheiterter Strategieideen prüfen?<br>
💸 &nbsp;Transaktionskosten, Attribution, Drawdown und Validierung sollen neben den Renditen sichtbar bleiben?<br>
🗂️ &nbsp;Du bevorzugst Notebooks und Datenschnappschüsse, die sich Zelle für Zelle untersuchen lassen?

</td></tr>
</table>

### ✨ quant-research ist eine öffentliche Notebook-Chronik für systematische Strategieexperimente.

**Daten → Hypothese → Signal → Backtest → Validierung → dokumentierte Erkenntnis**

<br>

[📣 Übersicht](#-forschungsübersicht) · [🧪 Bereiche](#-forschungsbereiche) · [🏆 Ergebnisse](#-dokumentierte-ergebnisse) · [⚡ Installation](#-installation) · [🚀 Reproduzieren](#-forschung-reproduzieren) · [📐 Methodik](#-methodik-und-annahmen) · [🗂 Daten](#-datenschnappschüsse) · [📂 Struktur](#-projektstruktur) · [📌 Einschränkungen](#-einschränkungen)

[**English**](../../README.md) · [**简体中文**](README_ZH.md) · [**Español**](README_ES.md) · [**Deutsch**](README_DE.md) · [**日本語**](README_JA.md) · [**Русский**](README_RU.md) · [**Português**](README_PT.md) · [**한국어**](README_KO.md)

</div>

---

## 📣 Forschungsübersicht

| Eintrag | Aktueller Repository-Stand |
|---------|----------------------------|
| **Format** | Sechs primäre Jupyter-Notebooks mit gespeicherten Ausgaben |
| **Forschungsbereiche** | Faktoren chinesischer A-Aktien, BTC/USDT-Timing und XGBoost-Signale |
| **A-Aktien-Schnappschuss** | 2023-01-03 bis 2026-03-27 |
| **Krypto-Schnappschuss** | Tages- und Stundendaten bis 2026-03-28 |
| **Ausführung** | Ausschließlich Backtests und explorative Analysen |
| **Produktionsschicht** | Kein Live-Trading-Modul, keine CLI, kein Paket, keine Testsuite und kein CI-Workflow |

Dieses Repository zeichnet auf, wie sich Schlussfolgerungen durch weitere Filter, Kosten, Frequenzen und Modelle verändert haben. Negative Ergebnisse bleiben Teil der Forschungshistorie.

---

## 🧪 Forschungsbereiche

| Bereich | Kernfrage | Wichtigste Artefakte |
|---------|-----------|----------------------|
| 🇨🇳 **A-Aktien-Faktoren** | Erklären Momentum, Umkehr, Handelsumschlag und ROE querschnittliche Renditen? | IC-Tests, zusammengesetzter Faktor, Backtest mit Risikokontrolle, Renditeattribution |
| ₿ **BTC-Timing** | Können Trend, Stimmung, Funding und Stoppregeln eine BTC/USDT-Timing-Strategie verbessern? | Parametersuche, Walk-Forward-Prüfungen, Kostenschätzung, gescheiterte Erweiterungen |
| 🤖 **Maschinelles Lernen** | Kann XGBoost zukünftige Renditeziele oder Volatilitätsregime klassifizieren? | Klassifikation auf Tages- und Stundenebene, Risikofilter, Experiment zur Gebührenbelastung |

```mermaid
flowchart LR
    A([Datenschnappschüsse])

    A --> B[A-Aktien-Faktoren] --> E[IC-Tests] --> F[Attribution] --> L([Dokumentierte Erkenntnisse])
    A --> C[BTC-Timing] --> G[Parametersuche] --> H[Walk-Forward] --> I[Kostenprüfung] --> L
    A --> D[XGBoost-Signale] --> J[Richtungsmodelle] --> K[Volatilitätsmodelle] --> L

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

## 🏆 Dokumentierte Ergebnisse

Diese Zahlen sind gespeicherte Notebook-Ausgaben aus dem Repository-Schnappschuss. Sie beschreiben historische Experimente unter den unten aufgeführten Annahmen.

### BTC-Schnappschuss des Backtests über den gesamten Zeitraum

Die dokumentierte Referenzvariante über den gesamten Zeitraum kombiniert `MACD(16,35,9)`, einen Fear-&-Greed-Filter unter `80` und eine simulierte tägliche Stoppregel von `3%`. Das Notebook dokumentiert außerdem `+1335.98%` und `+612.25%` bei engeren Clipping-Schwellen von `1%` und `2%`, wodurch die Stoppauswahl in diesem vereinfachten Modell sehr empfindlich ist.

| Kennzahl | Dokumentierter Wert | Einordnung |
|----------|---------------------:|------------|
| Stichprobe | 2023-01-01 → 2026-03-28 | Täglicher BTC/USDT-Schnappschuss |
| Kumulierte Bruttorendite | `+423.22%` | Vor der abschließenden Transaktionskostenschätzung |
| Geschätzte Rendite nach Kosten | `+383.97%` | Verwendet `0.1%` je Signalwechsel |
| Buy-and-Hold-Rendite | `+301.59%` | Dasselbe tägliche Backtest-Fenster |
| Geschätzter maximaler Drawdown nach Kosten | `-16.25%` | Abschließende Kostenschätzungszelle mit dem begrenzten täglichen Stoppmodell |
| Berichtete Sharpe Ratio | `1.7001` | Berechnet aus Signalrenditen vor Stopp- und Gebührenanpassungen |
| Durchschnittliche Signalwechsel | Etwa `21` pro Jahr | Das Notebook schätzt einen jährlichen Gebührenabzug von ungefähr `2.13%` |

Die berichtete Sharpe Ratio und die Rendite nach Kosten verwenden unterschiedliche Renditereihen. Eine Sharpe Ratio nach Kosten muss noch sauber neu berechnet werden.

### Walk-Forward-Prüfung

| Prüfung | Dokumentiertes Ergebnis | Interpretation |
|---------|------------------------:|----------------|
| Abschließender BTC-Ablauf, durchschnittliche Validierungs-Sharpe | `0.6224` | Niedriger als das Ergebnis über den gesamten Zeitraum; die Parameterstabilität ist begrenzt |
| Frühere reine MACD-Walk-Forward-Prüfung, durchschnittliche Validierungs-Sharpe | `0.4348` | Positiver Durchschnitt mit deutlichen Unterschieden zwischen den Folds |

### Was Bestand hatte und was scheiterte

| Experiment | Dokumentiertes Ergebnis | Status |
|------------|--------------------------|--------|
| BTC MACD + Stimmung + 3%-Stopp | Tägliches Referenzergebnis über den gesamten Zeitraum | Ausschließlich Forschungsreferenz; die Empfindlichkeit gegenüber der Stoppschwelle ist hoch |
| Reine Timing-Attribution für A-Aktien | `+65.28%`, Sharpe `1.1479` | Stärker als der Aktienauswahl-Teil |
| Drei-Faktoren-Auswahl für A-Aktien | `+8.56%`, Sharpe `0.2423` | Schwach |
| BTC-Konfluenz mehrerer Zeitebenen | `+199.01%`, Sharpe `1.4897` | Niedriger als bei der einfacheren Strategie mit voller Position |
| BTC-Long-Short-Varianten | Sharpe `0.9833` bis `1.1150` | Niedriger als reines Long-Timing |
| XGBoost für tägliches Renditeziel | Genauigkeit nahe `51%` | Nahe am Zufall |
| Stündlicher Volatilitätsklassifikator | Genauigkeit nahe `67%` | Explorativ; die Label-Konstruktion enthält Informationen aus der Gesamtstichprobe |
| Stündlicher MACD + ML nach Kosten | `+48.42%`, Sharpe `1.1212` | Gebührenbelastung verringert das Ergebnis vor Gebühren deutlich |

---

## 🇨🇳 A-Aktien-Faktorforschung

### Schnappschuss der Faktor-IC

| Faktor | IC-Mittelwert | ICIR | Einordnung |
|--------|--------------:|-----:|------------|
| 20-Tage-Momentum | `-0.0023` | `-0.0112` | Kein nützliches Signal in dieser Stichprobe |
| 5-Tage-Umkehr | `0.0062` | `0.0323` | Kein nützliches Signal in dieser Stichprobe |
| Handelsumschlag | `0.0290` | `0.1089` | Schwach |
| Drei-Faktoren-Kompositum | `0.0328` | `0.2237` | Schwach |
| ROE | — | `0.0097` | Schwach und durch die Daten begrenzt |

### Renditeattribution

| Strategieteil | Kumulierte Rendite | Sharpe | Maximaler Drawdown |
|---------------|--------------------:|-------:|-------------------:|
| Drei-Faktoren-Auswahl | `+8.56%` | `0.2423` | `-22.73%` |
| Timing und Risikokontrolle | `+65.28%` | `1.1479` | `-11.97%` |
| Auswahl + Risikokontrolle bei 20% Position | `+16.75%` | `0.4341` | `-15.06%` |

Die Attribution deutet darauf hin, dass das Timing in diesem Experiment die Hauptquelle der historischen Performance ist. Die Zusammensetzung der Titel verwendet die aktuelle CSI-300-Liste, daher kann die A-Aktien-Studie einen Survivorship Bias enthalten.

---

## ₿ BTC-Timing-Forschung

| Stufe | Kumulierte Rendite | Sharpe | Maximaler Drawdown |
|-------|--------------------:|-------:|-------------------:|
| Standard-MACD `12,26,9` | `+135.44%` | `0.9987` | `-32.10%` |
| Optimierter MACD `16,35,9` | `+338.95%` | `1.6079` | `-21.65%` |
| MACD + Fear & Greed + 3%-Stopp | `+423.22%` brutto | `1.7001` in der Reihe vor Kosten | `-15.66%` simuliert |
| Abschließende Kostenschätzung | `+383.97%` netto | Neuberechnung ausstehend | `-16.25%` |

Weitere Experimente behandeln Funding-Rate-Filter, aktive On-Chain-Adressen, Volumen, Bestätigung über mehrere Zeitebenen, Leerverkäufe und dynamische Positionsgrößen. Das Notebook behält diese Zweige auch dann bei, wenn sie die Performance verringern.

---

## 🤖 Signale des maschinellen Lernens

| Ziel | Frequenz | Stichproben | Genauigkeit | Einordnung |
|------|----------|------------:|-------------:|------------|
| 5-Tage-Rendite über 1% | Täglich | `1,123` | `51%` | Nahe am Zufall |
| Positive 10-Tage-Rendite | Täglich | `1,123` | `45%` | Unter Zufallsniveau |
| Preisrichtung über 24 Stunden | Stündlich | `28,217` | `47%` | Nahe am Zufall |
| Volatilitätsniveau über 24 Stunden | Stündlich | `28,217` | `67%` | Explorativ; der Schwellenwert verwendet die Gesamtstichprobe |

Der Volatilitätsklassifikator wurde außerdem als Risikofilter getestet. Sein höherer Klassifikationswert beseitigte das Gebührenproblem der höherfrequenten Strategie nicht.

---

## ⚡ Installation

Die gespeicherten Notebooks wurden zuletzt mit Kernels für Python `3.13.5` ausgeführt.

```bash
git clone https://github.com/bycht/quant-research.git
cd quant-research

python -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab pandas numpy matplotlib akshare ccxt requests xgboost scikit-learn

jupyter lab
```

Unter Windows PowerShell aktivierst du die Umgebung mit:

```powershell
.\.venv\Scripts\Activate.ps1
```

Das Repository besitzt weder eine Lockdatei noch eine automatisierte Umgebungsprüfung. Das Verhalten der Pakete kann sich zwischen Versionen unterscheiden.

---

## 🚀 Forschung reproduzieren

Empfohlene Lese- und Ausführungsreihenfolge:

| Reihenfolge | Notebook | Zweck |
|------------:|----------|-------|
| 1 | [`01_data/01_data_cleaning.ipynb`](../../01_data/01_data_cleaning.ipynb) | Beschaffung und Bereinigung von A-Aktien-Daten sowie erste Faktorprüfungen |
| 2 | [`02_factors/02_factor_ictest.ipynb`](../../02_factors/02_factor_ictest.ipynb) | IC-Tests für Momentum, Umkehr, Handelsumschlag und Kompositum |
| 3 | [`03_backtest/03_backtest.ipynb`](../../03_backtest/03_backtest.ipynb) | A-Aktien-Backtest, Risikokontrolle, Positionsgrößen und Attribution |
| 4 | [`03_backtest/03_roe_factor.ipynb`](../../03_backtest/03_roe_factor.ipynb) | ROE-Datenexperiment |
| 5 | [`04_crypto/01_crypto_data.ipynb`](../../04_crypto/01_crypto_data.ipynb) | Kryptodaten, Timing-Strategien, Validierung und Kostenprüfungen |
| 6 | [`02_factors/04_ml_factor.ipynb`](../../02_factors/04_ml_factor.ipynb) | XGBoost-Experimente mit den Kryptodatenschnappschüssen |

Einige Zellen laden eingecheckte CSV-Schnappschüsse, andere rufen öffentliche Marktdaten-Endpunkte auf. Die Aktualisierung des Binance-Funding-Rate-Abschnitts setzt derzeit einen lokalen Proxy unter `127.0.0.1:7897` voraus. Entferne diese Proxy-Konfiguration oder passe sie an, bevor du den Abschnitt in einer anderen Umgebung erneut ausführst.

Die Notebooks enthalten aufeinanderfolgende explorative Zellen. Starte den Kernel neu und führe sie sorgfältig aus; prüfe dabei, welche Variablen und Datenbereiche jede spätere Zelle übernimmt.

---

## 📐 Methodik und Annahmen

| Thema | Aktuelle Umsetzung |
|-------|--------------------|
| Signal-Timing | Strategiesignale werden im Allgemeinen um eine Periode verschoben, bevor die Rendite angewendet wird |
| BTC-Transaktionskosten | Die abschließende Schätzung zieht bei einem Signalwechsel `0.1%` ab |
| Slippage und Spread | Nicht berücksichtigt |
| Stop-Loss | Simuliert, indem eine tägliche Strategierendite am gewählten Schwellenwert begrenzt wird |
| Parametersuche | Mehrere MACD-Raster werden getestet; Ergebnisse über den Gesamtzeitraum und aus Walk-Forward-Prüfungen bleiben erhalten |
| A-Aktien-Universum | Aus einem aktuellen Abruf der CSI-300-Bestandteile aufgebaut, mit möglichem Survivorship Bias |
| ML-Volatilitätslabel | Verwendet einen Median-Schwellenwert der Gesamtstichprobe, wodurch Informationen aus dem Testzeitraum einfließen |
| Reproduzierbarkeit | Datenschnappschüsse und Ausgaben sind eingecheckt; Abhängigkeitsversionen sind nicht festgeschrieben |

Diese Annahmen beeinflussen die Ergebnisse wesentlich. Eine Evaluation in Produktionsqualität bräuchte zeitpunktgerechte Universen, saubere Grenzen zwischen Training, Validierung und Test, Slippage, Ausführungsbeschränkungen, Risikokennzahlen nach Kosten und unabhängige Wiederholungen.

---

## 🗂 Datenschnappschüsse

| Datei | Zeilen | Abdeckung oder Funktion |
|-------|-------:|-------------------------|
| `03_backtest/close_data.csv` | `781 × 296 assets` | Schlusskurspanel für A-Aktien |
| `03_backtest/volume_data.csv` | `781 × 296 assets` | Handelsumschlagspanel für A-Aktien |
| `03_backtest/roe_data.csv` | `781 × 46 assets` | Unvollständiges ROE-Panel |
| `04_crypto/btc_daily.csv` | `1,183` | BTC/USDT täglich, 2023-01-01 → 2026-03-28 |
| `04_crypto/btc_1h.csv` | `28,385` | BTC/USDT stündlich, 2023-01-01 → 2026-03-28 |
| `04_crypto/btc_funding_full.csv` | `7,174` | Funding Rate von BTC-Perpetuals |
| `04_crypto/btc_fng.csv` | `2,000` | Fear & Greed Index |
| `04_crypto/btc_active_addr.csv` | `2,000` | Schnappschuss aktiver On-Chain-Adressen |
| `04_crypto/crypto_close.csv` | `1,183 × 10 assets` | Schlusskurspanel für mehrere Kryptowährungen |

Eingecheckte Marktdaten können Lizenz-, Weiterverteilungs-, Revisions- und Zeitstempelaspekte besitzen. Prüfe die Bedingungen der Quelle, bevor du sie an anderer Stelle wiederverwendest.

---

## 📂 Projektstruktur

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

Derzeit gibt es im Repository weder `02_live_trading.ipynb` noch ein Modul für die Live-Ausführung.

---

## 📌 Einschränkungen

- Dieses Repository ist ein Forschungsarchiv auf Grundlage historischer Daten und explorativer Notebooks.
- Ergebnisse über den gesamten Zeitraum enthalten Modell- und Parameterauswahlrisiken.
- Die abschließende BTC-Rendite nach Kosten und die berichtete Sharpe Ratio stammen aus unterschiedlichen Renditereihen.
- Das tägliche Stoppmodell lässt den Intraday-Pfad, Kurslücken, Orderbuchtiefe, Spread und Slippage aus.
- Eine enge Begrenzung der Tagesrendite kann simulierte Renditen mechanisch aufblähen und bildet kein ausführbares Stop-Loss-Verhalten ab.
- Das A-Aktien-Universum kann einen Survivorship Bias enthalten.
- Das ML-Volatilitätslabel verwendet Informationen aus dem vollständigen Datensatz.
- Gespeicherte Ausgaben können abweichen, wenn Datenanbieter historische Werte revidieren oder sich Abhängigkeiten ändern.
- Es sind keine Broker-Integration, Auftragsverwaltung, kein Risikodienst, Monitoring oder Schutzmechanismen für Live-Trading enthalten.

Ausschließlich für Forschung und Bildung. Dies ist weder eine Anlageberatung noch ein produktives Handelssystem.

---

<div align="center">

**Ein Forschungsergebnis ist nützlich, wenn seine Annahmen und Fehlschläge überprüfbar bleiben.**

<br>

Betreut von [bycht](https://github.com/bycht)

</div>
