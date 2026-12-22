# Especificaciones de la configuración JSON — Dashboard de auscultación de presas (v56)

Actualiza la especificación de la v49 con lo cambiado en la v50–v56, marcado como «nuevo» en cada punto. La configuración de las gráficas se guarda en un único archivo JSON (texto UTF-8, sangrado a 2 espacios), con el botón «Guardar config.». No contiene datos de lecturas: solo el estado de la vista, para recuperarla sobre un archivo de datos ya cargado.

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
| `chartObservations` | Observaciones de la gráfica temporal — se guardan aquí aunque ya no salgan en la imagen JPG ni en la copia *(v55)* |
| `campaignLegendMode` | Leyenda por campaña: `code` / `description` / `both` |
| `campaignReverseX` | Eje X invertido en campaña |
| `campaignShowMarkers` | Marcadores en campaña |
| `campaignObservations` | Observaciones de campaña — igual que las temporales, en el JSON sí y en la imagen no *(v55)* |
| `campaignColors` | Color por campaña (por fecha) |
| `hiddenCampaigns` | Campañas ocultas de topografía (fechas `aaaa-mm-dd`) — **se guardan y se restauran** |
| `scatterToleranceDays` | Tolerancia de emparejado en días (0–365) |
| `correlations` | Sección de correlaciones (abajo) |

### Sección `correlations`
`method` (`pearson`/`spearman`), `dateStart`/`dateEnd` propios, `detrend`, `deseasonalize`, `excludeOutliers`, `minPairs`, `toleranceDays`, `windowDays`/`windowPairs` (correlación móvil), `pairX`/`pairY`/`pairLagDays` (par elegido) y `labelMode` (`code`/`description`/`both`, el selector Nombre/Descripción/Ambos de los mapas de calor).

## Carga (ida y vuelta)
- Hay que cargar primero los datos y después la configuración; máximo 5 MB.
- *(nuevo v52)* **Arrastrar y soltar**: un `.json` soltado en cualquier parte de la ventana se carga como configuración, por la misma ruta que el botón y con los mismos avisos. Si se sueltan datos y JSON juntos, en cualquier orden, primero se cargan los datos y después la configuración; si los datos fallan, la configuración no se aplica y avisa. Con varios archivos de datos o varias configuraciones se usa solo el primero de cada clase y se avisa de los ignorados. Una extensión de datos conocida (`.xls`, `.xlsx`, `.csv`…) manda sobre un tipo JSON erróneo.
- *(nuevo v52)* Elegir el JSON con el selector de archivo de datos también lo carga como configuración.
- Al cargar se **sanea con lista blanca**: campos desconocidos se descartan, colores deben ser `#rrggbb`, fechas válidas `aaaa-mm-dd`, números con cotas (escalas, `maxGapDays`, tolerancia 0–365) y listas con tope de 5.000. Claves peligrosas (`__proto__`, etc.) se rechazan.
- *(nuevo v53)* **Códigos de sensor sin importar mayúsculas**: una configuración con `ccn-01` encuentra el sensor `CCN-01` del catálogo, y lo mismo vale para el sensor de referencia, los colores, los ejes y el par de correlación. Los sensores que no existen en los datos cargados se cuentan y se avisa.
- *(nuevo v56)* **Números como texto con miles españoles** en la sección de correlaciones: en los campos enteros, `"1.095"` se lee como 1095, no como 1,095 (`windowDays`, `minPairs`, `windowPairs`, `pairLagDays`). Y un par numérico (`pairX: 123`) se conserva como texto `"123"`, igual que un `referenceSensor` numérico.
- **Compatibilidad con configuraciones antiguas**: se aceptan alias del subsistema (`subsistema`, `system`…), la sección `correlations` ausente toma valores por defecto heredando la tolerancia antigua, y un campo de fecha ausente conserva el filtro actual mientras que vacío restaura «sin límite». Una fecha inválida se trata como ausente y no borra el filtro; si inicio y fin vienen invertidos, se intercambian.
- El subsistema guardado se busca con tolerancia a mayúsculas, acentos y espacios; si no existe en los datos cargados, se muestran todos y se avisa.
- Si los datos cambian mientras se lee el archivo, la carga se cancela y avisa.

## Qué no se guarda
- Las lecturas ni el catálogo (vienen del archivo de datos).
- El zoom actual de las gráficas ni la pestaña activa.
- Los sensores ocultos solo desde la leyenda de Chart.js (se guarda la selección, no ese ocultado temporal).
- *(nuevo v54/v55)* Nada de esto cambia la imagen: «Campañas representadas: …» y las observaciones ya no salen en el JPG ni en la copia al portapapeles, pero las observaciones sí siguen guardándose en este JSON.
