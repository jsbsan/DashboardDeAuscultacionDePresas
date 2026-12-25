# Diagrama de flujo del dashboard de auscultación de presas v59

Cómo funciona el programa entero, bloque a bloque. Hay un diagrama general y seis de detalle; cada uno está en SVG (vectorial, para ampliar sin perder nitidez o meter en un informe). La estrella ★ marca decisiones de Julio que el programa mantiene a propósito, no errores.

## Diagrama general

![Flujo general](diagrama-flujo-dashboard-v59.svg)

El programa es un único HTML con las librerías embebidas: no hay servidor, todo ocurre en el navegador. Pueden entrar tres cosas: un archivo de datos, una configuración JSON de una vista guardada, o la demo de Zufre (E62) para probar. Con los datos cargados se forma el núcleo en memoria —catálogo de sensores y registros ordenados por sensor— y sobre él trabajan cinco análisis: evolución temporal, gráfica por campaña, dispersión hidrostática y calidad, tablas y correlaciones. De ahí salen las imágenes JPG/copia, los CSV y la configuración JSON. El bucle de trabajo es simple: cambiar un filtro o un control redibuja al momento; cargar otro archivo sustituye los datos y cancela cualquier cálculo en segundo plano que estuviera en marcha.

## 1 · Carga de datos y configuración

![Carga de datos](diagrama-flujo-dashboard-v59-01-carga-datos.svg)

Al seleccionar o soltar archivos, lo primero que decide el programa es si es una configuración `.json` o un archivo de datos. Si sueltas datos y JSON juntos, en cualquier orden, primero se cargan los datos y después se aplica la configuración; si los datos fallan, la configuración no se aplica y avisa. Si sueltas varios de cada clase, se usa solo el primero de cada una y se avisa de los ignorados.

Los datos admiten `.xls`, `.xlsx`, `.xlsm`, `.xml`, `.csv`, `.tsv` y `.txt`, hasta 200 MB, y el formato se detecta por el contenido (magic bytes), no solo por la extensión. El XML Spreadsheet 2003 de los informes tipo Ofiteco y el CSV se leen con parsers propios —el de CSV respeta fechas y decimales españoles— y el Excel binario con SheetJS, eligiendo la hoja que contenga «hist» en el nombre o, si no, la primera; también se corrige el sistema de fechas 1904.

Dentro del archivo se busca primero el bloque catálogo, si existe (sensor, descripción, sistema, presa, unidades…), y la cabecera de datos, que es obligatoria: **Fecha, Sensor y Lectura o Medida**, con columnas opcionales de unidades, Flag, Manip. y Observaciones. Si no hay catálogo, se crea a partir de los sensores que aparecen en los datos. Luego se lee fila a fila, una por lectura: fechas en formato español, ISO o serial de Excel, números con coma o punto decimal. Un registro sin valor numérico pero con Flag N, Flag F u observación **se conserva**, porque es una incidencia real y debe contar en el inventario de calidad; solo se descartan las filas sin fecha ni valor ni incidencia. Al terminar, el aviso dice cuántos sensores y registros han entrado, cuántas filas se descartaron y cuántas marcas de tiempo duplicadas hay para el mismo sensor.

## 2 · Núcleo, selección y gráfica temporal

![Gráficas temporales](diagrama-flujo-dashboard-v59-02-graficas-temporales.svg)

Con los datos dentro, mandan los parámetros de consulta: subsistema, sensores, ventana temporal, magnitud (medida de ingeniería o lectura bruta) y qué flags se incluyen (M válido, N no tomado, F fallo). La selección de sensores se busca por código o descripción; sin comodines busca que el texto esté contenido, y con comodines la coincidencia es con el **código completo** ★: `ccn-??` encuentra `ccn-01` y `ccn-15` pero no `ccn-123`, y solo un `*` al principio o al final abre ese extremo. Los filtros finos añaden depuración de atípicos por IQR (3,0×RIC), marcadores de punto, corte de línea si el hueco supera N días y sensor de referencia para el eje derecho.

De ahí salen las series filtradas por sensor, con caché para no recalcular y diezmado al dibujar que conserva picos y huecos. La evolución temporal pinta una línea por sensor con su color, repartida entre cuatro escalas izquierdas Y1–Y4 —con el botón «Separar por unidad» y «Auto escalas»—, leyenda Nombre/Descripción/Ambos, tooltip con valor, flag y observación, y zoom. El eje derecho lleva la referencia, normalmente el nivel de embalse; la lluvia se pinta en barras sumando por cubos y la temperatura como línea. Dos cautelas de clasificación: los aforadores en l/min **no** son lluvia (corregido en la v57) y la unidad m.s.n.m. por sí sola no identifica el nivel, porque las cotas piezométricas también la usan.

Las gráficas hermanas son la dispersión hidrostática —sensor frente a referencia emparejando por fecha con tolerancia en días, con regresión, R² y número de pares— y el inventario de calidad por subsistema y flag, que incluye los registros M, N y F. Debajo quedan los KPIs de cabecera, las observaciones de la gráfica (se ven en pantalla y se guardan en el JSON ★, pero no salen en la imagen ★) y las pestañas de tablas: estadística por sensor, registros e incidencias paginados y catálogo maestro, cada una con su exportación CSV.

## 3 · Gráfica por campaña (topografía)

![Por campaña](diagrama-flujo-dashboard-v59-03-campanas-topografia.svg)

Esta gráfica solo aparece si el subsistema elegido es de topografía, es decir, «Movimientos horizontales» o «Movimientos verticales» (colimación/nivelación). Con péndulos no se muestra, aunque el nombre hable de movimiento horizontal. Cuando se muestra, los sensores seleccionados van en el eje X y cada fecha de campaña es una serie: el valor de cada sensor en esa campaña. Se puede invertir el eje X, mostrar marcadores y elegir la leyenda Nombre/Descripción/Ambos.

Pinchando en la leyenda se oculta o se muestra cada campaña, y cada una tiene su color editable. Lo importante: **las campañas ocultas y sus colores se guardan en la configuración JSON y se restauran al cargarla** ★, junto con la leyenda, el eje invertido, los marcadores y las observaciones de campaña. En la imagen JPG o en la copia no sale el texto «Campañas representadas: …» ni las observaciones ★.

## 4 · Correlaciones (v58 + rendimiento v59)

![Correlaciones](diagrama-flujo-dashboard-v59-04-correlaciones.svg)

La pestaña trabaja con los sensores seleccionados (máximo 30), método Pearson o Spearman, fechas propias, mínimo de datos comunes y tolerancia de emparejado en días. Antes de correlacionar, cada serie se prepara en este orden: quitar tendencia lineal, quitar estacionalidad (ninguna, media mensual o armónicos sin/cos, útiles en series cortas como topografía), primeras diferencias Δy si están activadas, y exclusión de atípicos a 1,5×RIC. Si algo no se pudo ajustar, la pestaña avisa en vez de callarlo. El emparejado por fecha con tolerancia **nunca reutiliza una lectura en dos pares** ★.

Las variables externas se detectan del catálogo: nivel de embalse, lluvia y temperatura, con los aforadores en l/min excluidos de lluvia. Desde la v58 se generan además series virtuales de lluvia acumulada a 7, 15, 30, 60 y 90 días y el índice API con k = 0,90.

El cálculo de las matrices decide por carga estimada: si es de 50.000 operaciones o más, va a un **Web Worker** en segundo plano (v59) y la página sigue libre; si cambias controles o cargas otro archivo, el trabajo viejo se cancela, y si el navegador bloquea el Worker hay fallback síncrono automático con el mismo resultado. Con carga pequeña se calcula directamente.

El resultado son dos mapas de calor. El sensor × sensor lleva r y n en cada casilla, color de −1 azul a +1 rojo, leyenda Nombre/Descripción/Ambos ★, asteriscos de significación según p ajustado con el tamaño muestral efectivo de Bartlett, q-valor FDR de Benjamini-Hochberg y ordenación por similitud (clustering con distancia 1−|r|). El mapa frente a externas busca el mejor retardo entre 0 y 90 días e incluye la lluvia acumulada/API si está activa. Pinchar una casilla abre el detalle del par.

El detalle del par elegido (X, Y y retardo de −90 a +90 días) tiene cinco piezas: la dispersión con regresión, recta robusta de Theil-Sen, intervalo de confianza del 95 % de Fisher, aviso de no linealidad y coloreado uniforme, por año (deriva) o por llenado/vaciado, que es donde se ve la histéresis; la **correlación parcial** «Controlar por» una tercera variable, que muestra los residuos X|Z frente a Y|Z —en la demo de Zufre, AFOT~TEMP pasa de r = −0,87 a prácticamente 0 al controlar el nivel de embalse, es decir, la correlación era espuria—; la correlación móvil por ventana de días o número de pares; el correlograma cruzado CCF de −90 a +90 días con bandas de confianza, donde pinchar una barra fija ese retardo; y el modelo HST simplificado de Y (hidrostático, estacional y temporal) con R², RMSE y reparto %H/%S/%T.

## 5 · Captura de gráficas y exportación CSV

![Captura y exportación](diagrama-flujo-dashboard-v59-05-captura-y-exportacion.svg)

Hay diez gráficas capturables, cada una con botones «Copiar» y «JPG»: evolución temporal, por campaña, dispersión hidrostática, calidad, los dos mapas de calor, dispersión del par, correlación móvil y, desde la v58, correlograma CCF y modelo HST. «Copiar» deja la imagen compuesta en PNG en el portapapeles, lista para pegar con Ctrl+V y sin descargar nada. «JPG» descarga un JPEG de calidad 0,92 sobre fondo blanco, con nombre que lleva gráfica, presa y fechas, y a la vez deja la misma imagen copiada en PNG; si el navegador no permite copiar, el JPG se descarga igual y el mensaje lo avisa.

La imagen se compone con encabezado (título, presa y rango de fechas del filtro), la gráfica tal cual se ve con sus escalas y leyenda, redibujada a 2–3× hasta unos 2.200 px de ancho —los mapas de calor se pintan celda a celda— y pie con notas técnicas solo donde las hay: regresión, estadísticos del par, ajuste HST, escala de los mapas. La evolución temporal y la de topografía van **sin pie** ★: ni «Campañas representadas: …» ni observaciones, ni en el JPG ni en la copia; las observaciones siguen en pantalla y en el JSON. Al terminar la captura se restaura la resolución de pantalla.

La exportación CSV depende de la pestaña activa: estadística, registros, catálogo o correlaciones —esta última con N_eff, p_adj, q_FDR y ControladoPor—, con separador «;», decimales con coma y UTF-8 con BOM para que el Excel español lo abra bien.

## 6 · Configuración JSON: guardar y recuperar la vista

![Configuración JSON](diagrama-flujo-dashboard-v59-06-configuracion-json.svg)

«Guardar config.» recoge el estado completo de la vista: presa, subsistema, sensores, fechas, magnitud, flags, atípicos, colores, escalas Y1–Y4 y eje derecho, leyendas, observaciones, sensor de referencia y todo lo de campañas (ocultas, colores, eje, marcadores), más la sección `correlations` con sus controles, incluidos los nuevos de la v58. El archivo se llama `{Presa}-{Subsistema}-DE {inicio} Hasta {fin}.json`, **sin lista de sensores en el nombre** ★ porque le dio problemas a Julio. En Chrome/Edge se abre el diálogo de guardar y recuerda el archivo; en otros navegadores descarga directa. El JSON no lleva lecturas ni catálogo, solo la vista, y el formato sigue siendo `version: "1.0"`, compatible con las configuraciones de la v56.

Para cargarla vale el botón, soltar el `.json` en cualquier parte de la ventana o elegirlo en el selector de datos, siempre con los datos ya cargados (o soltados a la vez, datos primero). Antes de aplicar nada, el contenido se sanea con lista blanca: campos desconocidos fuera, claves peligrosas rechazadas, colores en formato #rrggbb, fechas válidas y números con cotas. Los códigos de sensor se resuelven sin importar mayúsculas (`ccn-01` encuentra `CCN-01`), los miles españoles escritos como texto se leen bien («1.095» es 1095) y una configuración antigua con `deseasonalize: true` carga con la estacionalidad en «Media mensual». Si algún sensor o el subsistema guardado no existen en los datos cargados, se avisa y se sigue con lo que haya. No se guarda el zoom actual ni la pestaña activa.

## Cómo leer los colores

Azul: entrada y controles. Verde: núcleo y preparación de datos. Naranja: gráficas. Morado: correlaciones. Rosa: salidas (imagen y CSV). Cian: configuración JSON. Amarillo: decisiones del programa y notas. Rojo: error o aviso. Los rombos son decisiones con sus ramas etiquetadas sí/no.
