# Clustering de Facturas Médicas — Tiers de Atención

Proyecto de análisis no supervisado para clasificación de cartera hospitalaria.

## Objetivo
Identificar grupos naturales en la cartera de facturas pendientes de cobro a EPS,
clasificando cada factura en un **Tier de atención** (Bajo / Medio / Alto)
para priorizar la gestión del área de cartera.

## Dataset
Corte estático al 16-04-2026 — 69,570 facturas pendientes.
Los datos corresponden a servicios médicos prestados y pendientes de cobro a EPS.

## Estructura
- `clustering_tiers_facturas.ipynb` — Notebook principal con preprocesamiento y modelo
- `PENDIENTE_POR_RADICAR_CON_CORTE_AL_16-04-2026.xlsx` — Dataset fuente

## Metodología
- **Algoritmo:** KMeans (k=3)
- **Silhouette Score:** 0.2486
- **Features:** 16 variables (temporales, del proceso, económicas y de la EPS)

## Resultados
| Tier | Facturas | % Cartera | Días mediana |
|------|----------|-----------|--------------|
| BAJO | 23,002 | 33.1% | 22 días |
| MEDIO | 27,059 | 38.9% | 51 días |
| ALTO | 19,509 | 28.0% | 80 días |

## Tecnologías
Python · scikit-learn · pandas · matplotlib · seaborn