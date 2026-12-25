# Especificaciones de la configuración JSON — Dashboard de auscultación de presas (v59)

La configuración de las gráficas se guarda en un único archivo JSON (texto UTF-8, sangrado a 2 espacios), con el botón «Guardar config.» (disponible en la gráfica temporal y en la de campañas). No contiene datos de lecturas: solo el estado de la vista, para recuperarla sobre un archivo de datos ya cargado.

## Nombre del archivo
- Si la configuración se cargó desde un archivo, se propone el mismo nombre (saneado, asegurando extensión `.json`, máx. 180 caracteres).
- Si es nueva: `{Presa}-{Subsistema}-DE {fecha-inicio} Hasta {fecha-fin}.json` (máx. 175 caracteres antes de `.json`, reemplazando caracteres inválidos en Windows por `-`; sin fechas: `aaaa-mm-dd`; subsistema «Todos los subsistemas» si están todos).
- **Sin lista de sensores en el nombre** (decisión de Julio: le dio problemas).
- En Chrome/Edge se abre el diálogo de guardar (`showSaveFilePicker`) y recuerda el archivo (`startIn`); si no se puede escribir (salvo cancelación del usuario), avisa y descarga una copia. En otros navegadores, descarga directa. La carga también usa `showOpenFilePicker` cuando está disponible.

## Contenido (campos)
| Campo | Qué guarda |
|---|---|
| `version` | Versión del formato (`"1.0"`) |
| `savedAt` | Fecha y hora de guardado (ISO) |
| `presa` | Nombre de la presa (máx. 200 caracteres) |
| `selectedSystem` / `subsistemaAuscultacion` | Subsistema de auscultación elegido (`__ALL__` = todos; máx. 200 caracteres) |
| `selectedSensors` | Códigos de los sensores seleccionados (acepta string o número; máx. 5.000, cada uno ≤ 200 caracteres) |
| `referenceSensor` | Sensor de referencia (dispersión hidrostática; `'__NONE__'` si no hay) |
| `dateStart` / `dateEnd` | Rango de fechas en vista (`aaaa-mm-dd`; vacío = sin límite) |
| `magnitude` | `medida` o `lectura` |
| `flags` | Flags incluidos: `{M, N, F}` en verdadero/falso |
| `filterOutliers` | Filtro de atípicos activado |
| `showPointMarkers` | Marcadores de punto en la gráfica temporal |
| `legendMode` | Leyenda temporal: `code` / `description` / `both` |
| `customColors` | Color por sensor (`#rrggbb`, máx. 5.000 entradas) |
| `sensorLeftAxis` | Eje izquierdo asignado a cada sensor (`y`, `y_left_2`, `y_left_3`, `y_left_4`; máx. 5.000) |
| `leftScalesBounds` | Límites mín/máx de cada escala izquierda (`|n| ≤ 1e12` o `null`) |
| `yRightMin` / `yRightMax` | Límites del eje derecho (nivel de embalse; `|n| ≤ 1e12` o `null`) |
| `maxGapDays` | Hueco máximo en días para unir la línea (`> 0` y `≤ 365000`, o `null`) |
| `chartObservations` | Observaciones de la gráfica temporal (máx. 20.000 caracteres) |
| `campaignLegendMode` | Leyenda por campaña: `code` / `description` / `both` |
| `campaignReverseX` | Eje X invertido en campaña |
| `campaignShowMarkers` | Marcadores en campaña |
| `campaignObservations` | Observaciones de campaña (máx. 20.000 caracteres) |
| `campaignColors` | Color por campaña (por fecha, `#rrggbb`, máx. 5.000) |
| `hiddenCampaigns` | Campañas ocultas de topografía (fechas `aaaa-mm-dd`, máx. 5.000) — **se guardan y se restauran** |
| `scatterToleranceDays` | Tolerancia de emparejado en días (`0–365`; por defecto `1`) |
| `correlations` | Sección de correlaciones (abajo) |

### Sección `correlations`
| Campo | Valores / cota | Por defecto |
|---|---|---|
| `method` | `pearson` / `spearman` | `pearson` |
| `dateStart` / `dateEnd` | `aaaa-mm-dd` estricto (si están invertidas se intercambian) | `""` |
| `detrend` | booleano | `false` |
| `deseasonMode` | `none` / `monthly` / `harmonic` (v58+) | `none` (o `monthly` si venía `deseasonalize: true`) |
| `deseasonalize` | booleano (sincronizado con `deseasonMode !== 'none'` por compatibilidad) | `false` |
| `diffSeries` | booleano — primeras diferencias Δy (v58+) | `false` |
| `excludeOutliers` | booleano (`1,5×RIC`) | `false` |
| `adjustAutocorr` | booleano — ajuste por autocorrelación $N_{\text{eff}}$ (v58+) | `true` |
| `includePrecipDerived` | booleano — lluvia acumulada 7/15/30/60/90 d y API (v58+) | `true` |
| `clusterOrder` | booleano — ordenación jerárquica por similitud (v58+) | `false` |
| `controlBy` | código de variable/sensor o `'__NONE__'` — correlación parcial (v58+) | `'__NONE__'` |
| `scatterColorMode` | `uniform` / `year` / `phase` — coloreado / histéresis (v58+) | `uniform` |
| `showTheilSen` | booleano — recta robusta de Theil-Sen (v58+) | `false` |
| `minPairs` | entero `3–10000` | `10` |
| `toleranceDays` | `0–365` (al guardar se sincroniza con `scatterToleranceDays`; al cargar tiene prioridad sobre este) | `scatterToleranceDays` o `1` |
| `windowDays` | entero `1–36500` (correlación móvil) | `365` |
| `windowPairs` | entero `0–100000` (correlación móvil) | `0` |
| `pairX` / `pairY` | código de sensor/variable (máx. 200 caracteres) | `""` |
| `pairLagDays` | entero `-90` a `90` días (bidireccional desde v58) | `0` |
| `labelMode` | `code` / `description` / `both` (mapas de calor) | `code` |

## Carga (ida y vuelta)
- Hay que cargar primero los datos y después la configuración; máximo 5 MB. Elimina BOM UTF-8 (`\uFEFF`) antes de parsear.
- Al cargar se **sanea con lista blanca**: campos desconocidos se descartan, colores deben ser `#rrggbb`, fechas válidas (en `dateStart`/`dateEnd` globales se acepta cualquier formato válido de `parseFlexibleDate` y se normaliza a ISO; en `hiddenCampaigns` y `correlations.dateStart`/`dateEnd` se exige `aaaa-mm-dd` estricto), números con cotas (escalas `±1e12`, `maxGapDays` `> 0` y `≤ 365000`, tolerancia `0–365`, y separador de miles español aceptado en enteros de `correlations` como `"1.095"` → `1095`), y listas/mapas con tope de 5.000. Claves peligrosas (`__proto__`, `constructor`, `prototype`) se rechazan en `customColors`, `sensorLeftAxis` y `campaignColors` (además de usar `Object.create(null)`).
- Si `dateStart > dateEnd` (global o en `correlations`), se intercambian automáticamente.
- **Compatibilidad con configuraciones antiguas**: se aceptan alias del subsistema (`selectedSystem`, `subsistemaAuscultacion`, `subsistema`, `system`), la sección `correlations` ausente toma valores por defecto heredando la tolerancia antigua, `deseasonalize: true` sin `deseasonMode` se mapea a `monthly`, y un campo de fecha ausente o inválido conserva el filtro actual mientras que vacío (`""`) restaura «sin límite».
- El subsistema guardado se busca con tolerancia a mayúsculas, acentos y espacios; los códigos de sensores (`selectedSensors`, `referenceSensor`, `customColors`, `sensorLeftAxis`, `pairX`, `pairY`, `controlBy`) se emparejan sin distinguir mayúsculas. Si el subsistema o algún sensor no existen en los datos cargados, se muestra un aviso.
- Si los datos cambian mientras se lee el archivo, la carga se cancela y avisa.

## Qué no se guarda
- Las lecturas ni el catálogo (vienen del archivo de datos).
- El zoom actual de las gráficas ni la pestaña activa.
- Los sensores ocultos solo desde la leyenda de Chart.js (se guarda la selección, no ese ocultado temporal).
