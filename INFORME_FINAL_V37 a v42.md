# Informe final — Auditoría en 5 ciclos sobre la v37 (dashboard de auscultación de presas)

Fecha: 19 de diciembre de 2026. Versión inicial: `dashboard_de_auscultacion_de_presas_v37.html`
(SHA-256 `cdd27009278fef69b44153f88328262a3f91a7250f0ffc2052015a90a3fd4cf8`, copia de seguridad
en `dashboard_de_auscultacion_de_presas_v37_original.html` con hash idéntico comprobado; la v37
no se sobrescribió). Versión final consolidada: `dashboard_de_auscultacion_de_presas_v42.html`
(SHA-256 `d5c8de0267f9d1d58a6d723726c049736f7c28a049df8ce49854a0bb145b7fe3`, idéntica a
`dashboard_de_auscultacion_de_presas_v37-c5.html`).

Cada ciclo partió de la versión corregida anterior, reexaminó la aplicación completa
(4.613 líneas en la v37; 4.894 en la v42) y aplicó las cinco fases: auditoría, corrección
funcional/lógica, rendimiento/escalabilidad, mantenibilidad/mejoras menores y pruebas ejecutadas.
Los parches reproducibles son `patch_v37_cycle1.py` … `patch_v37_cycle5.py`.

## Tabla comparativa de los cinco ciclos

| Ciclo | Versión | Foco principal | Correcciones destacadas | Pruebas (sintaxis + existentes + correlaciones + nuevas acumulativas + humo) |
|---|---|---|---|---|
| 1 | V37-C1 (v38) | Seguridad de entrada y corrección base | Fechas sin fallback permisivo de `Date()` (mes con nombre ES/EN), serial Excel con acarreo, entidades sin caracteres de control, SpreadsheetML con `MergeAcross` y filas autocerradas, carreras de carga/demo, flag desconocido consistente, columna de código exacta | PASS + 13/13 + 14/14 + 5/5 + PASS |
| 2 | V37-C2 (v39) | Corrección funcional de Correlaciones | Falso positivo de nivel de embalse (cotas piezométricas m.s.n.m.), atípicos con IQR=0, estacionalidad sin ajuste parcial, p-valor estricto, emparejado defensivo, mejor retardo insuficiente con mayor n, diagonal constante sin coeficiente, ρ² etiquetado, fechas invertidas normalizadas, clic en casilla sin recalcular mapas, reutilización de gráficos tras reingesta | PASS + 13/13 + 14/14 + 12/12 + PASS |
| 3 | V37-C3 (v40) | Rendimiento y escalabilidad | Emparejado O(n) con lista enlazada (4.231→81 ms en el banco de pruebas), correlación móvil Pearson con sumas prefijas (2.341→49 ms), Spearman con muestreo acotado (3.194→1.244 ms), búsqueda binaria de ventanas, diezmado que conserva huecos y picos, precipitación agregada por suma, campañas sin Map por campaña, render acotado de checklist/catálogo (500 filas + aviso) | PASS + 13/13 + 14/14 + 17/17 + PASS |
| 4 | V37-C4 (v41) | Mantenibilidad, UX y accesibilidad | Versión en constante única, sin `onclick` inline, roles ARIA en pestañas y canvas etiquetados, helper único de flags, límites de fecha explícitos y fin de día completo, estadística que filtra no finitos, paginación que no se reinicia al cambiar colores, contador de incidencias siempre actualizado, exportación de correlaciones sin datos obsoletos y CSV por partes | PASS + 13/13 + 14/14 + 21/21 + PASS |
| 5 | V37-C5 (v42) | Robustez final y compatibilidad | Saneado de configuración con lista blanca y números estrictos (campos ausentes conservan el estado actual), nombre de archivo saneado, `abort()` si falla la escritura, carga de config protegida si los datos cambian durante la lectura, un gráfico que falla no tumba el dashboard, zoom reiniciado al cargar otro archivo | PASS + 13/13 + 14/14 + 24/24 + PASS |

## 1. Resumen de las cinco auditorías

- **Ciclo 1 (v38).** Auditoría de entrada de datos: el parser de fechas delegaba en
  `new Date(s)` como último recurso, que acepta fechas imposibles rodando de mes
  («Feb 31 2026» → 3 de marzo) y formatos dependientes del navegador; el serial de Excel
  podía generar una hora 24 al redondear; las entidades numéricas XML podían inyectar
  caracteres de control; SpreadsheetML ignoraba `ss:MergeAcross` (desplazaba columnas) y
  las filas autocerradas; una carga de archivo sustituida por otra podía ocultar el overlay
  o mostrar su error sobre la carga nueva, y la demo no participaba en esa secuencia ni
  tenía red de seguridad si fallaba; un flag desconocido se contaba como M en calidad pero
  se trataba distinto en otros sitios; la columna de código del catálogo podía confundirse
  con «Nombre presa». Todo corregido con pruebas.
- **Ciclo 2 (v39).** Auditoría de la pestaña Correlaciones: la detección de nivel de embalse
  por unidad m.s.n.m. marcaba como externa cualquier cota piezométrica (falso positivo
  serio en este dominio); con IQR=0 un pico en serie constante no se excluía como atípico;
  la desestacionalización ajustaba unos meses y otros no; la diagonal de la matriz daba
  r=1 incluso para series constantes; Spearman mostraba «R²» cuando es ρ²; pinchar una
  casilla recalculaba los dos mapas enteros. La prueba nueva de diagonal cazó además un
  fallo real al reingerir datos reutilizando gráficos (`options.scales.x` asumido).
- **Ciclo 3 (v40).** Auditoría de rendimiento con medición previa: el emparejado con
  tolerancia amplia era O(n×ventana) (4,2 s con 20.000 lecturas diarias y tolerancia de
  365 días) y la correlación móvil Pearson O(puntos×ventana) (2,3 s). Reescritos a O(n)
  con equivalencia verificada contra el algoritmo anterior y contra el cálculo directo.
  El diezmado por stride perdía los huecos de corte de línea y los picos, y la
  precipitación en barras no se diezmaba en absoluto. Checklist y catálogo renderizaban
  todas las filas sin límite.
- **Ciclo 4 (v41).** Auditoría de mantenibilidad/UX: lógica de flags duplicada, límites de
  fecha que ante un valor inválido producían `undefined` (comparaciones siempre falsas:
  todo dentro), fin de día sin milisegundos, estadística que admitía `null`/`NaN`
  (`isFinite(null)` es `true`, cazado por la prueba nueva), paginación reiniciada en cada
  refresco, contador de incidencias solo actualizado al abrir la pestaña, exportación CSV
  de correlaciones potencialmente obsoleta, `onclick` inline y pestañas/canvas sin ARIA.
- **Ciclo 5 (v42).** Auditoría de configuración y robustez final: `sanitizeConfigObject`
  arrastraba cualquier campo desconocido del JSON al estado (`...cfg`) y aceptaba números
  como string/array/booleano; el nombre de archivo cargado se reutilizaba sin sanear
  (rutas incluidas); una escritura fallida con File System Access podía dejar el archivo a
  medias sin `abort()`; aplicar una configuración leída mientras se cargaban otros datos
  no estaba protegido; un gráfico que lanzaba una excepción interrumpía el resto del
  refresco y las tablas; el zoom se arrastraba entre archivos.

## 2. Bugs y errores detectados

1. Fechas imposibles aceptadas por el fallback de `Date()` rodando de mes.
2. Hora 24 al convertir seriales Excel cercanos a medianoche.
3. Caracteres de control inyectables vía entidades numéricas XML.
4. Columnas desplazadas en SpreadsheetML con `ss:MergeAcross`; filas `<Row/>` ignoradas.
5. Carreras de carga: error/overlay de una carga obsoleta sobre la vigente; demo fuera de la secuencia y sin `try/catch`.
6. Flag desconocido inconsistente entre calidad, filtrado y correlaciones.
7. Columna de código del catálogo confundible con «Nombre presa».
8. Cotas piezométricas (m.s.n.m.) detectadas como nivel de embalse en Correlaciones.
9. Atípico extremo no excluido con IQR=0 (serie constante + pico), en correlaciones y en el filtro principal.
10. Desestacionalización parcial (meses ajustados y sin ajustar mezclados).
11. Diagonal de la matriz con r=1 para series constantes.
12. «R²» mostrado para Spearman (es ρ², varianza de rangos).
13. Mejor retardo insuficiente devolvía el retardo 0 aunque otro tuviera más pares.
14. Fechas de correlaciones invertidas sin normalizar hasta guardar/cargar.
15. Fallo al reingerir datos reutilizando gráficos de dispersión/campaña.
16. Diezmado que perdía huecos de corte y picos; conteo de «puntos renderizados» anterior al diezmado; barras de precipitación sin diezmar.
17. Límites de fecha inválidos → `undefined`; fin de día sin milisegundos (lecturas de las 23:59:59.500 fuera).
18. Estadística con `null`/`NaN`/`Infinity` en la entrada.
19. Paginación de registros reiniciada por cualquier refresco; contador de incidencias desactualizado fuera de su pestaña.
20. Exportación CSV de correlaciones obsoleta si los controles cambiaron sin recalcular.
21. Configuración JSON: campos desconocidos arrastrados al estado y números no estrictos.
22. Nombre de archivo de configuración sin sanear; escritura sin `abort()` ante fallo.
23. Configuración aplicable sobre datos distintos si estos cambiaban durante la lectura.
24. Una excepción en un gráfico interrumpía el resto del dashboard.
25. Zoom arrastrado al cargar un archivo nuevo.

## 3. Problemas funcionales corregidos

Todos los anteriores, manteniendo los comportamientos exigidos: nombre de configuración sin
lista de sensores; colores y campañas ocultas de topografía guardados y restaurados;
comodines anclados («ccn-??» coincide con el código completo salvo `*` inicial/final);
observaciones en la configuración; pestaña Correlaciones completa (mapas de calor, retardos
0–90 días, dispersión con significación, correlación móvil, controles en JSON, emparejado
con tolerancia sin reutilizar lecturas y `n` junto a cada resultado). Las configuraciones
JSON anteriores cargan: los campos ausentes conservan el estado actual y la sección
`correlations` ausente usa valores por defecto heredando la tolerancia antigua (probado).

## 4. Mejoras de rendimiento y escalabilidad

Medidas en Node con datos sintéticos (mismo banco antes/después):

- Emparejado con tolerancia, 20.000 lecturas diarias, tolerancia 365 días: **4.231 ms → 81 ms** (lista enlazada O(n), equivalencia con el algoritmo voraz anterior verificada en casos aleatorios con tolerancias 0–365).
- Correlación móvil Pearson, 20.000 pares, ventana 3.650: **2.341 ms → 49 ms** (sumas prefijas desplazadas, coincidencia con el cálculo directo a 1e-9).
- Correlación móvil Spearman, mismo caso: **3.194 ms → 1.244 ms** (muestreo de puntos dibujados acotado a 200).
- Ventanas temporales por búsqueda binaria en series, calidad, estadística, registros y correlaciones (antes recorridos completos).
- Diezmado min/max por cubo conservando huecos; precipitación agregada por suma (total conservado, probado).
- Campañas con arrays alineados en vez de un `Map` por campaña; clic en casilla de correlación sin recalcular mapas; checklist y catálogo con render acotado a 500 filas y aviso (la exportación CSV sigue incluyendo todo); CSV construido por partes de Blob.

## 5. Mejoras de mantenibilidad

- Versión en una constante única (`APP_VERSION`) que alimenta la insignia.
- Helper único `isFlagAllowed` (antes duplicado), límites de fecha explícitos, estadística y cuantil defensivos.
- Sin `onclick` inline; pestañas con `role="tablist"`/`aria-selected` y canvas con `role="img"` y etiqueta.
- Saneado de configuración con lista blanca y validación en un solo sitio; parches de cada ciclo reproducibles (`patch_v37_cycle1.py` … `patch_v37_cycle5.py`) y pruebas acumulativas por ciclo (`tests/run-tests-audit-v37.mjs`).

## 6. Archivos modificados

- Nuevos: `dashboard_de_auscultacion_de_presas_v37_original.html` (copia de seguridad),
  `dashboard_de_auscultacion_de_presas_v37-c1.html` … `-c5.html` (v38–v42),
  `dashboard_de_auscultacion_de_presas_v42.html` (final consolidada, idéntica a `-c5`),
  `patch_v37_cycle1.py` … `patch_v37_cycle5.py`, `tests/run-tests-audit-v37.mjs`,
  `INFORME_FINAL_V37.md` (este informe).
- Modificados: `README.md` (actualizado a v42), `tests/harness.mjs` (expone las funciones
  nuevas a las pruebas), `tests/run-tests-v37.mjs` (versión parametrizable para reutilizarla
  en cada ciclo).
- Sin tocar: la v37 original y todas las versiones anteriores (v31–v37).

## 7. Pruebas ejecutadas y resultados

Ejecutadas de verdad en cada ciclo sobre la versión del ciclo, y reejecutadas al final sobre
cada intermedia y sobre la v42 (Node v24.22.1):

- Sintaxis de los 2 bloques JS inline: **PASS** en las cinco versiones.
- Pruebas existentes `tests/run-tests.mjs`: **13/13 PASS** en cada ciclo.
- Pruebas de correlaciones `tests/run-tests-v37.mjs`: **14/14 PASS** en cada ciclo.
- Pruebas nuevas acumulativas `tests/run-tests-audit-v37.mjs`: **5 → 12 → 17 → 21 → 24 PASS**
  (fechas, serial Excel, entidades, SpreadsheetML, flags, externas, atípicos,
  estacionalidad, p-valor, emparejado defensivo y equivalencia aleatoria del O(n),
  correlación móvil contra cálculo directo, diezmado, agregación de barras, búsqueda
  binaria, estadística, límites de fecha, ARIA/HTML, saneado y round-trip de configuración).
- Humo de ingesta `tests/smoke-ingest.mjs`: **PASS** en cada ciclo.
- Bancos de rendimiento sintéticos del ciclo 3 (cifras en la sección 4).

**No ejecutable en este entorno:** prueba en navegador real (no hay navegador local ni
jsdom; comprobado). El render se verificó con stubs DOM y Chart.js simulado, igual que en
la v37. Tampoco se probó con datos reales de una presa.

## 8. Problemas pendientes de resolver

- **Prueba manual en navegador real con datos reales** (la principal): render, zoom,
  File System Access, detección de variables externas con la nomenclatura de cada presa.
- **CDN sin SRI y Lucide en `@latest`** (Tailwind, SheetJS, Chart.js y plugins fijados por
  versión pero sin integridad). Fijar Lucide a una versión concreta y añadir SRI exige
  verificar los hashes contra los CDN y probar en navegador; no se hizo a ciegas.
- **Parser SpreadsheetML por regex**: sigue sin ser un parser XML completo (p. ej. celdas
  con contenido anidado exótico). Sustituirlo por `DOMParser` cambiaría el comportamiento
  con archivos grandes y merece su propia versión con pruebas en navegador.
- **Límites de escalabilidad conocidos**: matriz de correlaciones acotada a 30 sensores;
  gráfica por campaña con una serie por fecha (muchas campañas diarias siguen siendo
  pesadas en Chart.js); Spearman móvil con ventana muy grande sigue costando ~1,2 s en el
  banco sintético; archivos de datos de hasta 200 MB se procesan en el hilo principal.
- **Decisiones que requieren autorización** (no aplicadas): limitar el número de campañas
  dibujadas, cambiar el método de emparejado voraz por uno óptimo global, y cualquier
  cambio de arquitectura (módulos, worker para el cálculo, dependencias nuevas).

## 9. Comparación del estado inicial v37 con el resultado final

| Aspecto | v37 inicial | v42 final |
|---|---|---|
| Tamaño | 228.956 bytes, 4.613 líneas | 244.685 bytes, 4.894 líneas |
| Fechas | Fallback permisivo de `Date()`; hora 24 posible | Formatos explícitos validados; acarreo correcto |
| Variables externas | Cotas piezométricas como nivel de embalse | Solo descripción «embalse» o código MNE |
| Atípicos IQR=0 | Pico en serie constante retenido | Excluido |
| Emparejado tol. 365, 20k lecturas | 4.231 ms | 81 ms |
| Correlación móvil Pearson 20k/3.650 | 2.341 ms | 49 ms |
| Diezmado | Stride: perdía huecos y picos | Min/max por cubo, huecos conservados |
| Precipitación en barras | Sin diezmar | Agregada por suma |
| Configuración JSON | Arrastraba campos desconocidos; números laxos | Lista blanca, números estrictos, compatibilidad con configs antiguas |
| Accesibilidad | Pestañas/canvas sin ARIA, `onclick` inline | Roles ARIA, canvas etiquetados, sin handlers inline |
| Pruebas | 13 + 14 + humo | 13 + 14 + 24 nuevas acumulativas + humo, en cada ciclo |
| Funcionalidad | Completa (con Correlaciones) | La misma, sin eliminar nada; comportamientos exigidos intactos |

## 10. Valoración técnica final de la aplicación

La v42 conserva intacta la funcionalidad de la v37 —incluida la pestaña Correlaciones y
todos los comportamientos pedidos por Julio— y corrige 25 problemas reales encontrados
reexaminando la aplicación completa en cada ciclo, dos de ellos cazados por las propias
pruebas nuevas durante el proceso (reutilización de gráficos tras reingesta y
`isFinite(null)` en estadística). Los dos cuellos de botella medidos (emparejado y
correlación móvil) bajaron dos órdenes de magnitud con equivalencia verificada, y la
configuración JSON quedó con lista blanca sin romper las configuraciones anteriores.
El riesgo residual principal no es de lógica sino de entorno: falta la prueba en navegador
real con datos de una presa y el endurecimiento de los CDN (SRI y Lucide fijado), que
deben hacerse con esa prueba delante. Como aplicación de un solo archivo sin dependencias
nuevas, queda robusta, estable y mantenible para su uso previsto.
