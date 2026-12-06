# Morosidad de la banca peruana

**¿Cómo cambió la morosidad de los bancos en el Perú desde 2018, y se debió a lo que pasó dentro de cada banco o a que unos ganaron peso sobre otros?**

Análisis en Python y SQL con datos mensuales de enero de 2018 a septiembre de 2026.

## Resultado final

- La morosidad neta del conjunto de bancos subió desde la pandemia, llegó a su máximo del período en **mayo de 2024 (4,57 %)** y bajó a **2,76 %** en septiembre de 2026.
- Los cambios se explican casi por completo por lo que pasó **dentro de los bancos**. El cambio de peso entre bancos aportó como máximo 0,02 puntos porcentuales (pp) en cada período.

**Qué se mide:** cartera atrasada neta sobre colocaciones netas, es decir, los créditos atrasados **descontando las provisiones** (dinero reservado para cubrir pérdidas). No es la morosidad bruta.

## La investigación en tres gráficos

### 1. Evolución del total

![Morosidad neta de las empresas bancarias](reports/figures/01_morosidad_total.png)

En enero de 2018 la serie salta de −0,24 % a 3,15 %. La causa está sin confirmar, por lo que el análisis empieza en esa fecha.

### 2. Los cuatro bancos con más créditos

![Morosidad neta de los cuatro bancos mayores frente al total](reports/figures/02_bancos_principales.png)

| Banco (nombre en la serie) | Morosidad neta, septiembre 2026 |
| --- | --- |
| Scotiabank | 3,44 % |
| Crédito (BCP) | 2,64 % |
| Continental (BBVA) | 2,63 % |
| Interbank | 2,12 % |

### 3. Qué explica los cambios

![Efecto interno y efecto composición por período](reports/figures/03_descomposicion.png)

| Período | Cambio del total | Dentro de los bancos | Peso entre bancos |
| --- | --- | --- | --- |
| 2018-01 a 2019-12 | −0,12 pp | −0,09 pp | −0,02 pp |
| 2019-12 a 2021-12 | 0,76 pp | 0,76 pp | 0,00 pp |
| 2021-12 a 2023-12 | 0,54 pp | 0,57 pp | −0,02 pp |
| 2023-12 a 2026-09 | −1,57 pp | −1,55 pp | −0,01 pp |

Las cifras están redondeadas; la descomposición es una aproximación (difiere de la serie oficial en 0,064 pp como máximo, comparando niveles mensuales).

## Datos y método

Fuente: [BCRPData, indicadores de las empresas bancarias](https://estadisticas.bcrp.gob.pe/estadisticas/series/mensuales/indicadores-de-las-empresas-bancarias), consultada el 5 de diciembre de 2026.

Descarga por API, limpieza y controles con `pandas`, consulta con SQL (SQLite), gráficos con `matplotlib` y separación del cambio total en efecto interno y efecto composición.

## Límites

- El indicador puede bajar porque hay menos atraso o porque se provisionó más.
- La composición es entre bancos. La comparación por tipo de crédito, prevista en el [plan inicial](PLAN_DE_INVESTIGACION.md), queda fuera de esta versión.
- Las participaciones publicadas no suman exactamente 100 % en algunos meses de 2023 y 2024.
- Que los cambios coincidan con la pandemia no demuestra que ella los causara.

## Para profundizar

[Notebook completo](notebooks/01_morosidad_bancaria.ipynb) · [Datos limpios](data/processed/) · [Datos originales](data/raw/) · [Librerías](requirements.txt)

## Autores

- **Daniel Romero** ([@Bot-tesla369](https://github.com/Bot-tesla369)): autor. Dirigió el proyecto y revisó el resultado.
- **Claude** (Anthropic, mediante Claude Code): coautor, asistente de inteligencia artificial. Propuso el método, escribió el código y la documentación y verificó los controles.
