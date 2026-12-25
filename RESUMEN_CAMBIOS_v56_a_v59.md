# Resumen de cambios — Dashboard de Auscultación de Presas (`v56 → v59`)

- **Archivo actualizado:** [dashboard_de_auscultacion_de_presas.html](file:///c:/Users/jsbsan/OneDrive/Documentos/Analisis%20sistema%20de%20auscultacion/dashboard_de_auscultacion_de_presas.html)
- **Rango de versiones:** `v56` (original) → `v57` (auditoría y correcciones) → `v58` (mejoras analíticas de correlaciones) → `v59` (Web Worker inline y duplicados en triples)
- **Fecha:** 25/12/2026

---

## 1. Visión general de versiones

| Versión | Enfoque | Resumen |
|---|---|---|
| **`v57`** | Auditoría y corrección de errores | Corrige 3 errores críticos, 3 altos y 6 medios/bajos detectados en ingesta de datos, clasificación de variables externas, correlaciones, exportación CSV y capturas. |
| **`v58`** | Mejoras analíticas en **Correlaciones** | Añade correlación parcial, ajuste por autocorrelación ($N_{\text{eff}}$), FDR (Benjamini-Hochberg), lluvia acumulada/API, desestacionalización armónica, primeras diferencias ($\Delta y$), Theil-Sen, IC 95 % Fisher, alerta de no linealidad, *clustering*, histéresis llenado/vaciado, correlograma cruzado (`−90…+90 d`) y modelo HST simplificado. |
| **`v59`** | Rendimiento y robustez | Mueve el cálculo de matrices de correlación a un **Web Worker inline** con cancelación automática y *fallback* síncrono, y corrige el manejo de marcas de tiempo duplicadas en correlación parcial. |

---

## 2. `v57` — Correcciones de auditoría

### Críticos
1. **Aforadores (`l/min`) mal clasificados como `lluvia`:** `unit.includes('l/m')` hacía que sensores de filtraciones (`E062AFO01`, `E062AFO02`, `E062AFO03`, `E062AFOT` en la demo) aparecieran como columnas de *Lluvia* en la matriz externa y como barras en el eje derecho de la serie temporal.
   - *Cambio:* nuevas funciones compartidas `isFlowUnit()`, `isPrecipitationSensor()` y `isTemperatureSensor()` que excluyen caudales (`l/min`, `l/s`, `m3/s`, etc.) y se reutilizan tanto en `detectExternalVariables()` como en `renderTimeSeriesChart()`.
2. **Pérdida silenciosa de registros `Flag N` y `Flag F` sin valor numérico:** `ingestMatrixData()` descartaba toda fila con `lectura === null && medida === null` (en la demo se perdían 10 de las 11 incidencias: `N: 8 → 0`, `F: 3 → 1`).
   - *Cambio:* se conservan las filas sin valor numérico si tienen `Flag N`, `Flag F` u observaciones. Las gráficas y cálculos numéricos siguen ignorando valores `null`, mientras que KPIs, inventario de calidad, `% Flag F/N` y tabla de incidencias pasan a reflejar los datos reales.
3. **Detección incompleta de temperatura (`ºC`) y precipitación (`mm/día`):**
   - *Cambio:* normalización de `º` (U+00BA) a `°` (U+00B0) y expresiones regulares precisas para `l/m²`, `l/m2`, `mm/d`, `mm/dia` y `mm/h`.

### Altos
4. **Auto-emparejamiento en `X === Y` con `lag > 0`:** se excluyen auto-pares *dentro* de `pairSortedSeriesByTolerance()` (parámetro `excludeSelfShiftMs` con bucle `while` seguro ante duplicados) para no consumir lecturas vecinas válidas.
5. **Reemplazo directo de `chart.options` en `corrScatter` y `corrRolling`:** ambas gráficas pasan a destruirse y recrearse mediante `destroyOrphanChart()`, evitando fallos internos de Chart.js v4.
6. **Omisión silenciosa de la desestacionalización:** `transformCorrelationSeries()` devuelve metadatos (`deseasonApplied`, `deseasonSkipped`, `deseasonReason`, `outliersRemoved`) y `corr-warnings` informa qué series no pudieron ajustarse, si hay mezcla y cuántos puntos excluyó `1,5×RIC`.

### Medios y bajos
7. **Cancelación numérica en correlación móvil Pearson (`computeRollingCorrelation`):** si un pico antiguo (p. ej. `1e9`) contamina las sumas prefijas, la ventana afectada se recalcula exactamente centrada con `computeLinearRegression()` (error `0.00e+0`).
8. **Corrupción de la unidad `%` en CSV (`csvCellValue`):** eliminados `%` y `|` del prefijo de neutralización de fórmulas (se mantienen `=`, `+`, `-`, `@`, `\t`, `\r`).
9. **XML Spreadsheet 2003 multi-hoja (`parseSpreadsheetML`):** `selectTargetSpreadsheetMLContent()` selecciona la hoja con `hist` en el nombre o la primera con cabecera `Fecha`/`Sensor`/`Medida`/`Lectura`, igual que SheetJS.
10. **Detección binaria OLE2/ZIP (`handleFileUpload`):** comprobación explícita de *magic bytes* (`D0 CF 11 E0` y `50 4B`) antes de intentar decodificar como CSV.
11. **Aviso de duplicados:** `ingestMatrixData()` contabiliza e informa marcas de tiempo repetidas para el mismo sensor (`appState._duplicateRows`).
12. **Consistencia de interfaz:**
    - Etiqueta aclarada a `Excluir atípicos (1,5×RIC)` (con *tooltip* respecto al filtro lateral `3,0×RIC`).
    - Selectores `corr-pair-x` / `corr-pair-y` y título del detalle alineados con el modo de leyenda propio (`cfg.labelMode`).
    - Matriz externa muestra `0 d` explícitamente cuando el mejor retardo es `0`.
    - La cota de rendimiento (`avgLen`) evalúa solo la ventana de fechas efectiva.
    - *Tooltip* de serie temporal muestra **Flag y Observaciones** a la vez cuando existen ambos.
    - `captureChartAsJpeg()` restaura el `devicePixelRatio` previo.
    - `btn-reset-filters` limpia también las fechas propias de la pestaña Correlaciones.

---

## 3. `v58` — Mejoras en el análisis de correlaciones entre sensores

### Rigor estadístico
- **Correlación parcial (`Controlar por (parcial)`):** selector con variables externas, sensores seleccionados y series virtuales (`pairTripleSeries` + `computePartialCorrelationFromTriples`). Calcula $r_{XY \cdot Z}$ en Pearson y Spearman (en rangos) y muestra en el diagrama de dispersión los **residuos `X|Z` vs `Y|Z`**.
  - *Ejemplo medido en la demo de Zufre:* `AFOT ~ TEMP` pasa de **`r = −0,8673` (`p = 3,18×10⁻⁷²`)** a **`r_parcial = −0,0015` (`p = 0,9823`)** al controlar el nivel de embalse (`MNE`).
- **Tamaño muestral efectivo ($N_{\text{eff}}$ de Bartlett) y FDR (Benjamini-Hochberg):** cálculo de `lag1Autocorr()`, `computeEffectiveSampleSize()`, `p_adj` y `q_FDR` (en la matriz externa multiplicando por los `10` retardos evaluados). El interruptor **`Ajustar p (N_eff)`** (activo por defecto) gobierna los asteriscos `*`/`**`.
- **Series virtuales de lluvia acumulada y API:** el interruptor **`Lluvia acumulada / API`** (activo por defecto) genera automáticamente `Acc 7 d`, `Acc 15 d`, `Acc 30 d`, `Acc 60 d`, `Acc 90 d` y `API (k=0,90)` por cada pluviómetro detectado.

### Diagnóstico de presas
- **Correlograma cruzado bidireccional (CCF `−90…+90 d`):** nueva gráfica `chart-corr-ccf` con bandas de confianza $\pm 1{,}96 / \sqrt{N_{\text{ref}}}$. Hacer clic en cualquier barra fija ese retardo; el input numérico ahora admite valores de `-90` a `90`.
- **Coloreado de dispersión (`Uniforme` / `Por año` / `Llenado / vaciado`):** permite detectar deriva irreversible y lazos de histéresis según $\Delta H / \Delta t$ del embalse.
- **Estacionalidad armónica y primeras diferencias:** selector `Estacionalidad` (`Ninguna` / `Media mensual` / `Armónicos (sin/cos)`, útil en series cortas o irregulares como topografía) y casilla `Primeras diferencias (Δy)`.
- **Intervalo de confianza 95 % (Fisher), aviso de no linealidad y Theil-Sen:** muestra el IC 95 % para `r`, alerta automáticamente si `|ρ − r| > 0,10` y ofrece la recta robusta de **Theil-Sen** en la dispersión.

### Agrupación, HST y exportaciones
- **Ordenación por similitud (`Ordenar por similitud`):** *clustering* jerárquico aglomerativo por distancia $d = 1 - |r|$ (*average linkage*) en la matriz `sensor × sensor`.
- **Modelo HST simplificado de Y (`chart-corr-hst`):** ajuste OLS (eliminación gaussiana con pivoteo parcial y regularización *ridge*) con componentes Hidrostática ($H$), Estacional ($S$) y Temporal ($T$). Muestra $R^2$, RMSE, reparto aproximado por $\Delta R^2$ (`%H / %S / %T`) y grafica *Observado vs. Modelo HST vs. Residuo*.
- **Compatibilidad JSON:** `sanitizeCorrelationsConfig()` mantiene compatibilidad total con configuraciones previas (`deseasonalize: true` → `deseasonMode: 'monthly'`).
- **CSV y capturas:** la exportación CSV de Correlaciones añade `N_eff`, `p_adj`, `q_FDR` y `ControladoPor`. Las nuevas gráficas `corrCcf` y `corrHst` disponen de botones **JPG** y **Copiar**.

---

## 4. `v59` — Web Worker inline y robustez en duplicados

- **Núcleo puro compartido (`computeCorrelationMatricesCore`):** encapsula el cálculo de ambas matrices, `N_eff`, `p_adj`, `q_FDR` y *clustering*.
- **Web Worker inline (`buildCorrWorkerSource` + `runCorrMatricesInWorker`):**
  - Se genera dinámicamente desde `.toString()` de las funciones puras (sin duplicar lógica).
  - Se activa automáticamente para cargas estimadas `≥ 50 000` operaciones y muestra el estado en vivo (`Calculando matrices en segundo plano…` → `· Web Worker`).
  - Cancela trabajos obsoletos (`_corrJobSeq`, `worker.terminate()`, `URL.revokeObjectURL()`), incluido al cargar otro archivo.
  - Aplica *fallback* síncrono automático si la política CSP o el navegador bloquean `Blob` Workers.
  - Eleva el límite de recorte de variables externas de `4×10⁶` a `4×10⁷` cuando el *worker* está disponible.
- **Duplicados en `pairTripleSeries()`:** reemplaza el mapa único por una cola (`Map` de arrays por `yTs`) para no perder lecturas con la misma marca de tiempo en `Y`.

---

## 5. Verificación realizada

Todas las comprobaciones automatizadas ejecutadas sobre el código real de [dashboard_de_auscultacion_de_presas.html](file:///c:/Users/jsbsan/OneDrive/Documentos/Analisis%20sistema%20de%20auscultacion/dashboard_de_auscultacion_de_presas.html) pasaron al 100 %:

- **Sintaxis JS:** válida (`6 170` líneas de código de aplicación).
- **Suite `v57` (10/10):** preservación de `Flag N/F` sin valor, exclusión de `l/min` como lluvia, detección `ºC`/`°C` y `mm/día`, metadatos de desestacionalización, emparejado con retardo del mismo sensor, exactitud tras pico `1e9` (`diff = 0.00e+0`), `csvCellValue` con `%`, XML multi-hoja, ciclo destruir/recrear y duplicados.
- **Suite `v58` (12/12):** correlación parcial en Zufre (`AFOT~TEMP|MNE`), monotonicidad `q_FDR`, lluvia acumulada/API, armónicos en topografía (`n = 27`), `Δy` sobre paseo aleatorio (`0,980 → 0,089`), Theil-Sen vs OLS ante *outlier*, IC 95 % Fisher, HST (`R² = 0,9975` en `SUB001CP` y `0,9999` en `AFOT`), *clustering*, compatibilidad JSON y renderizado/destrucción de las 4 gráficas.
- **Suite `v59` (4/4):** código del *worker* (`19 212` bytes) ejecutado en VM aislada con paridad exacta bit a bit frente al cálculo síncrono, cola de duplicados en `pairTripleSeries`, cancelación de *worker* obsoleto y *fallback* síncrono por CSP.
- **Integridad DOM:** `138` IDs únicos, `0` duplicados, `30` referencias de correlación verificadas (`0` faltantes), `4` canvas y `8` botones de captura/copia enlazados correctamente.

---

## 6. Nota de compatibilidad

- Los archivos de configuración `.json` creados en `v56` o anteriores siguen cargándose sin errores; los nuevos parámetros toman valores por defecto seguros (`adjustAutocorr: true`, `includePrecipDerived: true`, `controlBy: '__NONE__'`, `deseasonMode: 'none'` o `'monthly'` si venía `deseasonalize: true`).
- Todas las librerías siguen embebidas localmente en el HTML; no se añadieron dependencias externas.
