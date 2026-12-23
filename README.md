# Sistema de Auscultación de Presas — Dashboard Analítico

Aplicación web en un único archivo HTML (`dashboard_de_auscultacion_de_presas_v43.html`, v43) para analizar datos de auscultación de presas: carga de series de sensores, gráficos interactivos, campañas de topografía, estadística, correlación entre variables y configuración guardable en JSON.

No requiere instalación ni servidor: se abre el archivo en el navegador. Las librerías se cargan desde CDN, por lo que la primera apertura necesita conexión a internet.

## Flujo de Trabajo: Dashboard de Auscultación de Presas

![Flujo de Trabajo: Dashboard de Auscultación de Presas](flujo-trabajo.svg)

## Funcionalidades

- **Carga de datos** en formatos `.xls`, `.xlsx`, `.xlsm`, `.xml` (SpreadsheetML 2003), `.csv` y `.txt`, hasta 200 MB, con validación de fechas y valores numéricos. En Excel se usa la hoja cuyo nombre contenga «hist» y, si no hay, la primera. La estructura esperada es una **tabla larga: una fila por lectura** (no una columna por sensor), con una fila de cabecera —sin importar mayúsculas ni acentos— con las columnas `Fecha`, `Sensor` y `Lectura` o `Medida`, y opcionalmente `Unidades de lectura`, `Unidades de medida`, `Flag` (M válido, N, F; otro valor se trata como M), una columna con «manip» en el nombre y otra con «observ» en el nombre:

  ```text
  Fecha       Sensor   Lectura  Unidades de lectura  Medida  Unidades de medida  Flag  Observaciones
  15/01/2026  CCN-01   1234,5   dígitos              12,34   mm                  M
  15/01/2026  MNE01                     402,15   m.s.n.m.            M
  16/01/2026  CCN-01   1235,1   dígitos              12,41   mm                  M
  ```

  Antes del bloque de datos puede ir un **bloque de catálogo** opcional, con cabecera `Nombre sensor`/`Sensor`/`Código` junto a `Sistema` o `Descripción` y una fila por sensor (columnas reconocidas: descripción, cuenca, río, presa, sistema, fecha mínima/inicio y fecha máxima/fin); si no hay catálogo, se crea a partir de los sensores de los datos. También se lee «Fecha del informe» si aparece en las primeras filas. Fechas admitidas: `15/01/2026`, `15-01-2026 08:30`, `2026-01-15`, `15 ene 2026` y serial numérico de Excel; las fechas imposibles se descartan. Números con coma o punto decimal y separador de miles (`1.234,5` o `1,234.5`); las celdas vacías o no numéricas quedan como sin dato.
- **Selección de sensores con comodines**: `*` para cualquier texto y `?` para un carácter, con coincidencia sobre el código completo salvo que se ponga `*` al principio o al final. Ejemplo: `ccn-??` encuentra `ccn-01`, `ccn-02`, `ccn-15`…
- **Gráfico principal** con zoom y desplazamiento (Chart.js), diezmado de renderizado a 4000 puntos por serie que conserva huecos y picos (mínimo/máximo por cubo); la precipitación se agrega sumando por cubos; las estadísticas se calculan siempre con todos los datos.
- **Gráfica por campaña (topografía)**: movimientos verticales y horizontales por campaña, con color editable por campaña y posibilidad de ocultar campañas. Los colores y las campañas ocultas se guardan en el archivo de configuración y se restauran al cargarlo.
- **Correlación hidrostática**: gráfico de dispersión con recta de regresión, r, R² y número de pares `n`. El emparejado de lecturas entre series usa una tolerancia de fechas configurable (1 día por defecto) y nunca reutiliza una lectura en dos pares.
- **Pestaña «Correlaciones»** (v37): mapa de calor sensor × sensor con Pearson o Spearman (escala −1 a +1, valor, `n` y significación en cada casilla); mapa de calor de cada sensor frente a las variables externas detectadas (nivel de embalse, lluvia, temperatura) probando retardos de 0 a 90 días y marcando el mejor; al pinchar una casilla, dispersión del par con recta de regresión, r/ρ, R², `n` y p-valor; y correlación móvil del par con ventana configurable en días o en nº de pares. Controles de rango de fechas propio, quitar tendencia lineal, quitar estacionalidad (media mensual), excluir atípicos (IQR) y mínimo de datos comunes. Las etiquetas de filas y columnas de ambos mapas se pueden mostrar como nombre, descripción o ambos (control «Leyenda», guardado en la configuración; por defecto, nombre). Toda la configuración de la pestaña se guarda en el JSON.
- **Pestañas de estadística, registros, catálogo y correlaciones**, con renderizado solo de la pestaña visible.
- **Observaciones** asociadas a la configuración del gráfico, guardadas junto a ella.
- **Configuración en JSON**: guardar y cargar la configuración completa (presa, sistema de auscultación, fechas, sensores seleccionados, campañas, colores, tolerancia de emparejado y observaciones). El nombre de archivo sugerido es «Presa-Sistema-DE fecha Hasta fecha.json».

## Uso

1. Abre `dashboard_de_auscultacion_de_presas_v43.html` en un navegador moderno.
2. Carga el archivo de datos de la presa (Excel, XML, CSV o TXT).
3. Selecciona los sensores, a mano o con comodines, y ajusta el rango de fechas.
4. Explora el gráfico principal, la gráfica por campaña, la dispersión hidrostática y la pestaña «Correlaciones» (pincha una casilla de los mapas de calor para ver el detalle del par).
5. Guarda la configuración en JSON para recuperarla en otra sesión con **Cargar configuración**.

## Tecnología

- HTML, CSS y JavaScript en un solo archivo, sin paso de compilación.
- [Chart.js](https://www.chartjs.org/) 4.4.3 con adaptador de fechas y plugin de zoom.
- [SheetJS](https://sheetjs.com/) 0.20.2 para la lectura de hojas de cálculo.
- [Tailwind CSS](https://tailwindcss.com/) e iconos [Lucide](https://lucide.dev/) vía CDN.

## Historial

La v36 es el resultado de una auditoría en cinco ciclos sobre la v31 (seguridad de entrada, campañas de topografía, correlación, rendimiento y robustez), con pruebas funcionales de la lógica principal. El detalle está en `INFORME_FINAL.md`. La v37 añade la pestaña «Correlaciones» con mapas de calor; decisiones y pruebas en `CORRELACIONES_V37.md`. La v42 es el resultado de una segunda auditoría en cinco ciclos sobre la v37 (seguridad de entrada, corrección de correlaciones, rendimiento —emparejado y correlación móvil en O(n)—, mantenibilidad/accesibilidad y robustez de la configuración), con 24 pruebas nuevas acumulativas además de las existentes. El detalle está en `INFORME_FINAL_V37.md`. La v43 añade el control «Leyenda: Nombre / Descripción / Ambos» a los mapas de calor de Correlaciones (ver `LEYENDA_MAPAS_V43.md`); la exportación CSV de correlaciones añade las columnas `DescripcionX` y `DescripcionY` al final, sin mover las existentes.

## Utilidad del Skill: generar-graficas-auscultacion

Dado un archivo de sensores, y una descripción de los sensores que llevan la gráfica, generar un archivo json según especificaciones y que se lo pueda descargar el usuario.

![Flujo de Trabajo: Generación e inserción de Gráficas de Presa](flujo-graficas-presa.svg)

## Autores

Julio Sanchez Berro, Gemini Helio, Muse, y Chatgpt para creación de prompt completos.

## Proyectos Relacionados

- [ModificadorFigurasDocx](https://github.com/jsbsan/ModificadorFigurasDocx)
