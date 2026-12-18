# CreditMetrics: riesgo de crédito de un portafolio de bonos

Proyecto académico colaborativo de Administración Integral de Riesgos (2026). El modelo original se desarrolló en Excel para medir el riesgo de cambios de calificación en un portafolio hipotético de tres bonos. Esta documentación reproduce su diseño y las métricas guardadas, sin redistribuir las matrices de transición ni las curvas de fuentes externas.

## Instrumentos del ejemplo

| Bono | Rating inicial | Nominal (USD) | Cupón anual | Vencimiento |
|---|---|---:|---:|---:|
| 1 | AA | 100 | 7.5% | 3 años |
| 2 | BB− | 100 | 9.0% | 3 años |
| 3 | C | 100 | 11.0% | 3 años |

## Flujo del modelo original

1. Construir la matriz de transición a un año de 18 estados, con default.
2. Estimar curvas de rendimiento por calificación a partir de una curva base y diferenciales crediticios; aplicar recuperación en default.
3. Valorar cada bono en cada estado crediticio y calcular su valor esperado y varianza ponderados por las probabilidades de transición.
4. Enumerar las 18³ = 5,832 combinaciones de estados de los tres bonos bajo el supuesto académico de independencia.
5. Calcular el valor de cada escenario como la suma de los valores individuales y su probabilidad como el producto de probabilidades marginales.
6. Calcular los momentos del portafolio y el VaR paramétrico centrado (cuantil normal por desviación estándar). Compararlo con la suma de los VaR individuales.

Si los estados son independientes, la esperanza y la varianza del valor del portafolio son la suma de las esperanzas y varianzas individuales. En el modelo original ambas identidades se usan como controles de consistencia, junto con la suma de probabilidades conjuntas.

## Resultados guardados en el Excel del equipo

| Métrica | Resultado |
|---|---:|
| Suma de probabilidades conjuntas | 100% |
| Valor esperado del portafolio | USD 308.76 |
| Varianza del valor | 1,543.51 USD² |
| Desviación estándar | USD 39.29 |
| VaR paramétrico centrado al 99.9%, un año | USD 121.41 |
| Suma de VaR individuales al 99.9% | USD 147.97 |
| Diferencia respecto de la suma (diversificación) | USD 26.56 (17.95%) |

Los resultados provienen de los valores calculados guardados en el archivo original del proyecto. No se ha realizado recálculo integral. El VaR presentado depende de la aproximación normal centrada y no es el cuantil exacto de la distribución discreta de pérdidas por migración. La independencia es un supuesto del ejercicio, no una estimación de dependencia crediticia real. Las cifras no representan asesoría financiera ni riesgo de una cartera comercial.

## Fuentes y reproducibilidad

El trabajo original utilizó una matriz histórica de transición de S&P Global Ratings, tasas del Tesoro de EE. UU. y diferenciales crediticios por calificación. Para reproducir el cálculo exacto deben obtenerse legalmente las versiones originales de estas fuentes y las hipótesis de recuperación utilizadas por el equipo. Los datos y la hoja de cálculo que los incorpora no se publican hasta confirmar licencias y permisos de redistribución.

Este documento describe un trabajo grupal; no atribuye la realización del modelo completo a una sola persona.
