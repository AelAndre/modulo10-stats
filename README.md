# Módulo 10 · Estadística avanzada para la ciencia de datos

**Evan André Santana Pacheco · A01769493**

Notebooks del Bloque 2 de *Stats for AI* (TI3006C, Tecnológico de Monterrey, prof. Alberto Dorantes). Son la evidencia del **E1. Portafolio de Análisis (módulos avanzados)**, subcompetencia **SMA0104 Análisis de información**.

## Contenido

| Notebook | Qué hay ahí |
|---|---|
| `Proyecto2_Bloque2_Evan_Santana.ipynb` | Proyecto 2: regresión múltiple del apalancamiento financiero de empresas públicas de EE. UU. (2024). Preparación de datos, hipótesis, estimación de modelos anidados, diagnóstico, corrección y robustez, desempeño con validación cruzada, interpretación de coeficientes, predicciones y conclusiones. |
| `WS4_B2_Evan_Santana_A01769493.ipynb` | Workshop 4: estacionariedad (ADF y KPSS), regresión espuria, cointegración (Engle-Granger y ECM) y modelos ARIMA, SARIMA y ARIMAX para el IGAE, con benchmark *seasonal naive*. |
| `WS3_B2_EvanSantana.ipynb` | Workshop 3: descomposición STL y modelo *random walk* con simulación Monte Carlo para el S&P 500 y el IPC. |
| `W2_B2_Evan_Santana_Pacheco.ipynb` | Workshop 2: puntos influyentes con álgebra matricial (matriz hat, leverage, residuales studentizados, DFFITS y Cook) y correcciones (winsorización, recorte y regresión robusta de Huber). |
| `W1_B2_Evan.ipynb` | Workshop 1: regresión múltiple de la productividad (ROA) de empresas de EE. UU. (2023) con errores HC3, dummies de tamaño, interacciones y efecto cuadrático. |

## Dónde está cada indicador del E1

| Indicador | Dónde |
|---|---|
| Realiza los pasos adecuados para calibrar un modelo estadístico | Proyecto 2, Partes 1 a 5 (In [2] a In [41]) · WS4, Parte D SARIMA y Challenges 3.1 y 3.3 · W2, In [8] a In [22] |
| Mide correctamente el desempeño del modelo y sus métricas son correctas | Proyecto 2, sección 6.1 (In [42]) · WS4, Paso 4 (benchmark) y Challenges 3.1 c) y 3.2 · W2, In [11] e In [24] a In [26] · WS3, In [19], In [28] e In [29] |
| Interpreta los coeficientes del modelo y los resultados de las predicciones en el contexto del problema | Proyecto 2, secciones 6.2 a 6.5 y Parte 7 (In [43] a In [48]) · WS4, Interpretación del Modelo 3, Pronóstico final y Challenge 3.2 · W1, Challenges 1 a 4 · WS3, In [24], In [25] y Reflexión |

WS4 y W1 se guardaron sin numeración de celdas, así que en ellos la evidencia se ubica por el título de la sección.

## Cómo abrirlos

Los notebooks se hicieron en Google Colab. GitHub los muestra con sus salidas ya ejecutadas; para volver a correrlos, súbelos a Colab (Archivo → Subir notebook).

Los workshops descargan sus datos dentro del notebook desde fuentes públicas: los archivos del curso en apradie.com, Yahoo Finance (`yfinance`), la API del Banco Mundial y la API del INEGI. La API del INEGI pide un token personal y gratuito: ponlo en la variable `TOKEN` del WS4.

El Proyecto 2 lee los archivos del curso `usfindata.csv` y `usfirms.csv` desde Google Drive (no se incluyen en el repositorio). Para correrlo, cambia las rutas de la Parte 1.1 a donde tengas esos archivos.
