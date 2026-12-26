<div align="center">

# 📈 quant-research

### *Mantén visibles los aciertos, los fallos y los supuestos.*

[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](#-reproducir-la-investigación) [![Python 3.13](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](#-instalación) [![Data](https://img.shields.io/badge/Data-through%202026--03--28-0D9488)](#-instantáneas-de-datos) [![Last Commit](https://img.shields.io/github/last-commit/bycht/quant-research?color=7C3AED)](https://github.com/bycht/quant-research/commits/main) [![Stars](https://img.shields.io/github/stars/bycht/quant-research?style=social)](https://github.com/bycht/quant-research)

[![A-shares](https://img.shields.io/badge/A--shares-factor%20research-E11D48)](#-investigación-de-factores-de-acciones-a) [![Crypto](https://img.shields.io/badge/Crypto-BTC%20timing-F59E0B)](#-investigación-de-timing-de-btc) [![Machine Learning](https://img.shields.io/badge/ML-XGBoost-65A30D)](#-señales-de-aprendizaje-automático) [![Backtest Only](https://img.shields.io/badge/Use-backtest%20only-EF4444)](#-limitaciones)

<br>

<table>
<tr><td align="left">

🧪 &nbsp;¿Quieres inspeccionar todo el recorrido de investigación, incluidos los factores débiles y las ideas de estrategia fallidas?<br>
💸 &nbsp;¿Necesitas que los costes de transacción, la atribución, el drawdown y la validación permanezcan visibles junto a los retornos?<br>
🗂️ &nbsp;¿Prefieres notebooks e instantáneas de datos que puedas revisar celda por celda?

</td></tr>
</table>

### ✨ quant-research es un registro público de notebooks para experimentos de estrategias sistemáticas.

**Datos → hipótesis → señal → backtest → validación → conclusión documentada**

<br>

[📣 Resumen](#-resumen-de-la-investigación) · [🧪 Líneas](#-líneas-de-investigación) · [🏆 Resultados](#-resultados-registrados) · [⚡ Instalación](#-instalación) · [🚀 Reproducir](#-reproducir-la-investigación) · [📐 Metodología](#-metodología-y-supuestos) · [🗂 Datos](#-instantáneas-de-datos) · [📂 Estructura](#-estructura-del-proyecto) · [📌 Limitaciones](#-limitaciones)

[**English**](../../README.md) · [**简体中文**](README_ZH.md) · [**Español**](README_ES.md) · [**Deutsch**](README_DE.md) · [**日本語**](README_JA.md) · [**Русский**](README_RU.md) · [**Português**](README_PT.md) · [**한국어**](README_KO.md)

</div>

---

## 📣 Resumen de la investigación

| Elemento | Estado actual del repositorio |
|----------|-------------------------------|
| **Formato** | Seis notebooks principales de Jupyter con resultados guardados |
| **Líneas de investigación** | Factores de acciones A, timing de BTC/USDT y señales de XGBoost |
| **Instantánea de acciones A** | Del 2023-01-03 al 2026-03-27 |
| **Instantánea de cripto** | Datos diarios y horarios hasta el 2026-03-28 |
| **Ejecución** | Solo backtests y análisis exploratorio |
| **Capa de producción** | Sin módulo de trading en vivo, CLI, paquete, conjunto de pruebas ni flujo de CI |

Este repositorio registra cómo cambiaron las conclusiones al probar más filtros, costes, frecuencias y modelos. Los resultados negativos siguen formando parte del historial de investigación.

---

## 🧪 Líneas de investigación

| Línea | Pregunta principal | Artefactos principales |
|-------|--------------------|------------------------|
| 🇨🇳 **Factores de acciones A** | ¿El momentum, la reversión, la rotación y el ROE explican los retornos transversales? | Pruebas IC, factor compuesto, backtest con control de riesgo y atribución de retornos |
| ₿ **Timing de BTC** | ¿Pueden la tendencia, el sentimiento, el funding y las reglas de stop mejorar una estrategia de timing de BTC/USDT? | Búsqueda de parámetros, comprobaciones walk-forward, estimación de costes y extensiones fallidas |
| 🤖 **Aprendizaje automático** | ¿Puede XGBoost clasificar objetivos de retorno futuros o regímenes de volatilidad? | Clasificación diaria y horaria, filtro de riesgo y experimento de impacto de comisiones |

```mermaid
flowchart LR
    A([Instantáneas de datos])

    A --> B[Factores de acciones A] --> E[Pruebas IC] --> F[Atribución] --> L([Conclusiones registradas])
    A --> C[Timing de BTC] --> G[Búsqueda de parámetros] --> H[Walk-forward] --> I[Comprobación de costes] --> L
    A --> D[Señales XGBoost] --> J[Modelos de dirección] --> K[Modelos de volatilidad] --> L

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

Estas cifras son resultados guardados de los notebooks en la instantánea del repositorio. Describen experimentos históricos bajo los supuestos indicados más adelante.

### Instantánea del backtest de BTC con la muestra completa

La variante de referencia documentada para toda la muestra combina `MACD(16,35,9)`, un filtro Fear & Greed por debajo de `80` y una regla diaria simulada de stop del `3%`. El notebook también registra `+1335.98%` y `+612.25%` con umbrales de recorte más ajustados del `1%` y el `2%`, lo que hace que la selección del stop sea muy sensible a este modelo simplificado.

| Métrica | Valor registrado | Interpretación |
|---------|-----------------:|----------------|
| Muestra | 2023-01-01 → 2026-03-28 | Instantánea diaria de BTC/USDT |
| Retorno acumulado bruto | `+423.22%` | Antes de la estimación final de costes de transacción |
| Retorno estimado después de costes | `+383.97%` | Utiliza `0.1%` por cambio de señal |
| Retorno de comprar y mantener | `+301.59%` | Misma ventana diaria del backtest |
| Drawdown máximo estimado después de costes | `-16.25%` | Celda final de estimación de costes con el modelo de stop diario recortado |
| Sharpe reportado | `1.7001` | Calculado con retornos de señal anteriores a los ajustes de stop y comisiones |
| Cambios de señal medios | Cerca de `21` al año | El notebook estima aproximadamente un `2.13%` de impacto anual por comisiones |

El Sharpe reportado y el retorno después de costes utilizan series de retornos diferentes. Aún falta recalcular correctamente un Sharpe después de costes.

### Comprobación walk-forward

| Comprobación | Resultado registrado | Lectura |
|--------------|---------------------:|---------|
| Flujo final de BTC, Sharpe medio de validación | `0.6224` | Inferior al resultado de toda la muestra; la estabilidad de parámetros es limitada |
| Walk-forward anterior solo con MACD, Sharpe medio de validación | `0.4348` | Media positiva con variación relevante entre particiones |

### Qué se mantuvo y qué falló

| Experimento | Resultado registrado | Estado |
|-------------|----------------------|--------|
| BTC MACD + sentimiento + stop del 3% | Resultado diario de referencia en toda la muestra | Solo como referencia de investigación; la sensibilidad al umbral del stop es alta |
| Atribución de acciones A solo con timing | `+65.28%`, Sharpe `1.1479` | Más sólida que la parte de selección de acciones |
| Selección de tres factores en acciones A | `+8.56%`, Sharpe `0.2423` | Débil |
| Confluencia multitemporal de BTC | `+199.01%`, Sharpe `1.4897` | Inferior a la estrategia más simple de posición completa |
| Variantes long-short de BTC | Sharpe de `0.9833` a `1.1150` | Inferiores al timing solo en largo |
| XGBoost diario con objetivo de retorno | Precisión cercana al `51%` | Cerca del azar |
| Clasificador horario de volatilidad | Precisión cercana al `67%` | Exploratorio; la construcción de etiquetas filtra información de toda la muestra |
| MACD horario + ML después de costes | `+48.42%`, Sharpe `1.1212` | Las comisiones reducen de forma importante el resultado anterior a costes |

---

## 🇨🇳 Investigación de factores de acciones A

### Instantánea del IC de factores

| Factor | Media del IC | ICIR | Lectura |
|--------|-------------:|-----:|---------|
| Momentum de 20 días | `-0.0023` | `-0.0112` | Sin señal útil en esta muestra |
| Reversión de 5 días | `0.0062` | `0.0323` | Sin señal útil en esta muestra |
| Rotación | `0.0290` | `0.1089` | Débil |
| Compuesto de tres factores | `0.0328` | `0.2237` | Débil |
| ROE | — | `0.0097` | Débil y limitado por los datos |

### Atribución de retornos

| Componente de la estrategia | Retorno acumulado | Sharpe | Drawdown máximo |
|-----------------------------|------------------:|-------:|----------------:|
| Selección de tres factores | `+8.56%` | `0.2423` | `-22.73%` |
| Timing y control de riesgo | `+65.28%` | `1.1479` | `-11.97%` |
| Selección + control de riesgo con posición del 20% | `+16.75%` | `0.4341` | `-15.06%` |

La atribución señala al timing como la principal fuente de rendimiento histórico en este experimento. La construcción del universo utiliza la lista actual del CSI 300, por lo que el estudio de acciones A puede contener sesgo de supervivencia.

---

## ₿ Investigación de timing de BTC

| Etapa | Retorno acumulado | Sharpe | Drawdown máximo |
|-------|------------------:|-------:|----------------:|
| MACD predeterminado `12,26,9` | `+135.44%` | `0.9987` | `-32.10%` |
| MACD optimizado `16,35,9` | `+338.95%` | `1.6079` | `-21.65%` |
| MACD + Fear & Greed + stop del 3% | `+423.22%` bruto | `1.7001` en la serie anterior a costes | `-15.66%` simulado |
| Estimación final de costes | `+383.97%` neto | Pendiente de recálculo | `-16.25%` |

Otros experimentos cubren filtros de tasas de funding, direcciones activas on-chain, volumen, confirmación multitemporal, venta en corto y dimensionamiento dinámico de posiciones. El notebook conserva estas ramas incluso cuando reducen el rendimiento.

---

## 🤖 Señales de aprendizaje automático

| Objetivo | Frecuencia | Muestras | Precisión | Lectura |
|----------|------------|---------:|----------:|---------|
| Retorno a 5 días superior al 1% | Diaria | `1,123` | `51%` | Cerca del azar |
| Retorno positivo a 10 días | Diaria | `1,123` | `45%` | Por debajo del azar |
| Dirección del precio a 24 horas | Horaria | `28,217` | `47%` | Cerca del azar |
| Nivel de volatilidad a 24 horas | Horaria | `28,217` | `67%` | Exploratorio; el umbral utiliza toda la muestra |

El clasificador de volatilidad también se probó como filtro de riesgo. Su mayor puntuación de clasificación no eliminó el problema de las comisiones en la estrategia de mayor frecuencia.

---

## ⚡ Instalación

La última ejecución de los notebooks guardados utilizó kernels de Python `3.13.5`.

```bash
git clone https://github.com/bycht/quant-research.git
cd quant-research

python -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab pandas numpy matplotlib akshare ccxt requests xgboost scikit-learn

jupyter lab
```

En Windows PowerShell, activa el entorno con:

```powershell
.\.venv\Scripts\Activate.ps1
```

El repositorio no tiene lockfile ni comprobación automatizada del entorno. El comportamiento de los paquetes puede variar entre versiones.

---

## 🚀 Reproducir la investigación

Orden sugerido de lectura y ejecución:

| Orden | Notebook | Propósito |
|------:|----------|-----------|
| 1 | [`01_data/01_data_cleaning.ipynb`](../../01_data/01_data_cleaning.ipynb) | Adquisición y limpieza de acciones A, y primeras comprobaciones de factores |
| 2 | [`02_factors/02_factor_ictest.ipynb`](../../02_factors/02_factor_ictest.ipynb) | Pruebas IC de momentum, reversión, rotación y factor compuesto |
| 3 | [`03_backtest/03_backtest.ipynb`](../../03_backtest/03_backtest.ipynb) | Backtest de acciones A, control de riesgo, tamaño de posiciones y atribución |
| 4 | [`03_backtest/03_roe_factor.ipynb`](../../03_backtest/03_roe_factor.ipynb) | Experimento con datos de ROE |
| 5 | [`04_crypto/01_crypto_data.ipynb`](../../04_crypto/01_crypto_data.ipynb) | Datos cripto, estrategias de timing, validación y comprobación de costes |
| 6 | [`02_factors/04_ml_factor.ipynb`](../../02_factors/04_ml_factor.ipynb) | Experimentos XGBoost con instantáneas de datos cripto |

Algunas celdas cargan instantáneas CSV incluidas en el repositorio; otras consultan endpoints públicos de datos de mercado. La actualización de la sección de tasas de funding de Binance presupone actualmente un proxy local en `127.0.0.1:7897`. Elimina o adapta esa configuración antes de volver a ejecutarla en otro entorno.

Los notebooks contienen celdas exploratorias secuenciales. Reinicia el kernel y ejecútalos con cuidado, comprobando qué variables y rangos de datos hereda cada celda posterior.

---

## 📐 Metodología y supuestos

| Tema | Implementación actual |
|------|-----------------------|
| Momento de la señal | Las señales de estrategia suelen desplazarse un periodo antes de aplicar el retorno |
| Coste de transacción de BTC | La estimación final resta `0.1%` cuando cambia la señal |
| Deslizamiento y spread | Omitidos |
| Stop loss | Simulado al limitar el retorno diario de la estrategia al umbral elegido |
| Búsqueda de parámetros | Se prueban varias cuadrículas de MACD; se conservan los resultados de toda la muestra y walk-forward |
| Universo de acciones A | Construido a partir de una consulta actual de componentes del CSI 300, con posible sesgo de supervivencia |
| Etiqueta de volatilidad de ML | Utiliza un umbral de mediana de toda la muestra, lo que filtra información del periodo de prueba |
| Reproducibilidad | Se incluyen instantáneas de datos y resultados; las versiones de dependencias no están fijadas |

Estos supuestos afectan materialmente a los resultados. Una evaluación con calidad de producción necesitaría universos point-in-time, límites limpios entre entrenamiento, validación y prueba, deslizamiento, restricciones de ejecución, métricas de riesgo después de costes y repeticiones independientes.

---

## 🗂 Instantáneas de datos

| Archivo | Filas | Cobertura o función |
|---------|------:|---------------------|
| `03_backtest/close_data.csv` | `781 × 296 activos` | Panel de precios de cierre de acciones A |
| `03_backtest/volume_data.csv` | `781 × 296 activos` | Panel de rotación de acciones A |
| `03_backtest/roe_data.csv` | `781 × 46 activos` | Panel parcial de ROE |
| `04_crypto/btc_daily.csv` | `1,183` | BTC/USDT diario, 2023-01-01 → 2026-03-28 |
| `04_crypto/btc_1h.csv` | `28,385` | BTC/USDT horario, 2023-01-01 → 2026-03-28 |
| `04_crypto/btc_funding_full.csv` | `7,174` | Tasa de funding perpetuo de BTC |
| `04_crypto/btc_fng.csv` | `2,000` | Índice Fear & Greed |
| `04_crypto/btc_active_addr.csv` | `2,000` | Instantánea de direcciones activas on-chain |
| `04_crypto/crypto_close.csv` | `1,183 × 10 activos` | Panel de precios de cierre de múltiples criptomonedas |

Los datos de mercado incluidos pueden tener consideraciones de licencia, redistribución, revisión y marcas temporales. Comprueba las condiciones de las fuentes antes de reutilizarlos en otro lugar.

---

## 📂 Estructura del proyecto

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

Actualmente no existe `02_live_trading.ipynb` ni un módulo de ejecución en vivo en el repositorio.

---

## 📌 Limitaciones

- Este repositorio es un archivo de investigación construido con datos históricos y notebooks exploratorios.
- Los resultados de toda la muestra incluyen riesgo de selección de modelos y parámetros.
- El retorno final de BTC después de costes y el Sharpe reportado proceden de series de retornos diferentes.
- El modelo de stop diario omite la trayectoria intradía, los gaps, la profundidad del libro de órdenes, el spread y el deslizamiento.
- Un recorte demasiado ajustado del retorno diario puede inflar mecánicamente los retornos simulados y no representa un stop loss ejecutable.
- El universo de acciones A puede contener sesgo de supervivencia.
- La etiqueta de volatilidad de ML utiliza información de todo el conjunto de datos.
- Los resultados guardados pueden cambiar cuando los proveedores revisen el historial o cambien las dependencias.
- No se incluyen integración con brokers, gestión de órdenes, servicio de riesgo, monitorización ni salvaguardas para trading en vivo.

Solo para investigación y educación. No se ofrece asesoramiento de inversión ni un sistema de trading de producción.

---

<div align="center">

**Un resultado de investigación es útil cuando sus supuestos y fallos siguen siendo inspeccionables.**

<br>

Mantenido por [bycht](https://github.com/bycht)

</div>
