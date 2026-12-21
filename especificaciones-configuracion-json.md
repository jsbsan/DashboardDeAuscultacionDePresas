# Especificaciones de la configuración JSON — Dashboard de auscultación de presas (v49)

La configuración de las gráficas se guarda en un único archivo JSON (texto UTF-8, sangrado a 2 espacios), con el botón «Guardar config.». No contiene datos de lecturas: solo el estado de la vista, para recuperarla sobre un archivo de datos ya cargado.

## Nombre del archivo
- Si la configuración se cargó desde un archivo, se propone el mismo nombre.
- Si es nueva: `{Presa}-{Subsistema}-DE {fecha-inicio} Hasta {fecha-fin}.json`
  (sin fechas: `aaaa-mm-dd`; subsistema «Todos los subsistemas» si están todos).
- **Sin lista de sensores en el nombre** (decisión de Julio: le dio problemas).
- En Chrome/Edge se abre el diálogo de guardar (File System Access) y recuerda el archivo; si no se puede escribir, avisa y descarga una copia. En otros navegadores, descarga directa.

## Contenido (campos)
| Campo | Qué guarda |
|---|---|
| `version` | Versión del formato (`"1.0"`) |
| `savedAt` | Fecha y hora de guardado (ISO) |
| `presa` | Nombre de la presa |
| `selectedSystem` / `subsistemaAuscultacion` | Subsistema de auscultación elegido (`__ALL__` = todos) |
| `selectedSensors` | Códigos de los sensores seleccionados |
| `referenceSensor` | Sensor de referencia (dispersión hidrostática) |
| `dateStart` / `dateEnd` | Rango de fechas en vista (`aaaa-mm-dd`; vacío = sin límite) |
| `magnitude` | `medida` o `lectura` |
| `flags` | Flags incluidos: `{M, N, F}` en verdadero/falso |
| `filterOutliers` | Filtro de atípicos activado |
| `showPointMarkers` | Marcadores de punto en la gráfica temporal |
| `legendMode` | Leyenda temporal: `code` / `description` / `both` |
| `customColors` | Color por sensor (`#rrggbb`) |
| `sensorLeftAxis` | Eje izquierdo asignado a cada sensor |
| `leftScalesBounds` | Límites mín/máx de cada escala izquierda |
| `yRightMin` / `yRightMax` | Límites del eje derecho (nivel de embalse) |
| `maxGapDays` | Hueco máximo en días para unir la línea |
| `chartObservations` | Observaciones de la gráfica temporal |
| `campaignLegendMode` | Leyenda por campaña: `code` / `description` / `both` |
| `campaignReverseX` | Eje X invertido en campaña |
| `campaignShowMarkers` | Marcadores en campaña |
| `campaignObservations` | Observaciones de campaña |
| `campaignColors` | Color por campaña (por fecha) |
| `hiddenCampaigns` | Campañas ocultas de topografía (fechas `aaaa-mm-dd`) — **se guardan y se restauran** |
| `scatterToleranceDays` | Tolerancia de emparejado en días (0–365) |
| `correlations` | Sección de correlaciones (abajo) |

### Sección `correlations`
`method` (`pearson`/`spearman`), `dateStart`/`dateEnd` propios, `detrend`, `deseasonalize`, `excludeOutliers`, `minPairs`, `toleranceDays`, `windowDays`/`windowPairs` (correlación móvil), `pairX`/`pairY`/`pairLagDays` (par elegido) y `labelMode` (`code`/`description`/`both`, el selector Nombre/Descripción/Ambos de los mapas de calor).

## Carga (ida y vuelta)
- Hay que cargar primero los datos y después la configuración; máximo 5 MB.
- Al cargar se **sanea con lista blanca**: campos desconocidos se descartan, colores deben ser `#rrggbb`, fechas válidas `aaaa-mm-dd`, números con cotas (escalas, `maxGapDays`, tolerancia 0–365) y listas con tope de 5.000. Claves peligrosas (`__proto__`, etc.) se rechazan.
- **Compatibilidad con configuraciones antiguas**: se aceptan alias del subsistema (`subsistema`, `system`…), la sección `correlations` ausente toma valores por defecto heredando la tolerancia antigua, y un campo de fecha ausente conserva el filtro actual mientras que vacío restaura «sin límite».
- El subsistema guardado se busca con tolerancia a mayúsculas, acentos y espacios.
- Si los datos cambian mientras se lee el archivo, la carga se cancela y avisa.

## Qué no se guarda
- Las lecturas ni el catálogo (vienen del archivo de datos).
- El zoom actual de las gráficas ni la pestaña activa.
- Los sensores ocultos solo desde la leyenda de Chart.js (se guarda la selección, no ese ocultado temporal).
