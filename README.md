# Análisis de Series Temporales — Píldora para principiantes

![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![Licencia](https://img.shields.io/badge/licencia-MIT-green)

Introducción práctica y para principiantes al **análisis de series temporales** con Python, creada para el *Bootcamp de Data e IA* de **Factoría F5** (Barcelona).

**Autoras:** [Nayeli](https://github.com/nagicome03) · [Elena Almansa](https://github.com/[usuario-de-elena])

## Qué vas a aprender

- Qué es una serie temporal y por qué **el orden importa**.
- Sus cuatro componentes: **tendencia, estacionalidad, ciclos y ruido**.
- **Descomposición**, **autocorrelación (ACF)** y **estacionariedad** (test ADF).
- Cómo separar **train y test** sin fuga de datos (*data leakage*).
- Cómo comparar un **modelo de referencia (baseline)** con un modelo usando **MAE** y **MAPE**.
- Dos aplicaciones reales: **predicción de demanda** y **detección de anomalías** (mantenimiento predictivo).

## Estructura del repositorio

```
time-series-analysis-pill/
├── notebooks/
│   └── time_series_analysis.ipynb   # Notebook paso a paso con ejercicios y soluciones
├── slides/
│   └── time_series_analysis_slides.pdf   # Presentación de la píldora
├── requirements.txt                 # Librerías de Python necesarias
├── LICENSE
└── README.md
```

## Cómo empezar

Requisitos: **Python 3.10 o superior** y **Jupyter Notebook**.

1. Clona el repositorio y entra en la carpeta:

   ```bash
   git clone https://github.com/IA-P1-BCN/time-series-analysis-pill.git
   cd time-series-analysis-pill
   ```

2. Crea y activa un entorno virtual:

   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   ```

3. Instala las librerías:

   ```bash
   pip install -r requirements.txt
   ```

4. Abre el notebook:

   ```bash
   jupyter notebook notebooks/time_series_analysis.ipynb
   ```

5. Ejecuta las celdas en orden con **Shift + Enter**, o todas a la vez desde *Kernel › Restart & Run All*.

El dataset `flights` lo descarga `seaborn` automáticamente, así que la primera vez necesitas conexión a internet.

## Contenido del notebook

| Parte | Caso de uso | Técnicas |
| --- | --- | --- |
| 1 · Predicción de demanda | Pasajeros de avión por mes (1949–1960) | Descomposición, ACF, test ADF, train/test, naive estacional vs Holt-Winters |
| 2 · Detección de anomalías | Temperatura de un motor cada hora | Perfil diario (estacionalidad), residuos, regla de las 3 desviaciones |
| Ejercicios | Práctica con soluciones | Aditiva vs multiplicativa, horizonte de predicción, SARIMA |

## Resultados

| Modelo | MAE (pasajeros) | MAPE |
| --- | --- | --- |
| Naive estacional (baseline) | 71.2 | 15.5 % |
| Holt-Winters | **29.0** | **6.4 %** |

Test: los últimos 24 meses del dataset `flights` (1959–1960). Holt-Winters reduce el error a menos de la mitad que el baseline.

## Glosario rápido

| Término | Significado |
| --- | --- |
| **Tendencia** | Dirección de la serie a largo plazo (sube, baja o se mantiene). |
| **Estacionalidad** | Patrón que se repite con un periodo fijo (cada día, semana o año). |
| **Ciclo** | Subidas y bajadas largas sin periodo fijo. |
| **Ruido / residuo** | Variación irregular que no sigue ningún patrón. |
| **Estacionaria** | Serie con media y varianza estables en el tiempo. |
| **Lag** | Desplazamiento en el tiempo: lag 1 = el paso anterior. |
| **Baseline** | Modelo simple de referencia que cualquier modelo debe superar. |
| **MAE / MAPE** | Error medio en las unidades de los datos / en porcentaje. |

## Tecnologías

Python · pandas · NumPy · matplotlib · seaborn · statsmodels · scikit-learn · Jupyter

## Recursos

- [MathWorks · Análisis de series temporales](https://la.mathworks.com/discovery/time-series-analysis.html)
- [statsmodels · Time series analysis](https://www.statsmodels.org/stable/tsa.html)
- Artículo en Medium: *próximamente*

## Licencia

Este proyecto se publica bajo la [licencia MIT](LICENSE).
