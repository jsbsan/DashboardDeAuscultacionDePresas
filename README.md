# Sistema de Auscultación de Presas — Dashboard Analítico

Aplicación web en un único archivo HTML (`dashboard_de_auscultacion_de_presas_final.html`, v36) para analizar datos de auscultación de presas: carga de series de sensores, gráficos interactivos, campañas de topografía, estadística, correlación entre variables y configuración guardable en JSON.

No requiere instalación ni servidor: se abre el archivo en el navegador. Las librerías se cargan desde CDN, por lo que la primera apertura necesita conexión a internet.

## Funcionalidades

- **Carga de datos** en formatos `.xls`, `.xlsx`, `.xlsm`, `.xml` (SpreadsheetML), `.csv` y `.txt`, con límites de tamaño y validación de fechas y valores numéricos.
- **Selección de sensores con comodines**: `*` para cualquier texto y `?` para un carácter, con coincidencia sobre el código completo salvo que se ponga `*` al principio o al final. Ejemplo: `ccn-??` encuentra `ccn-01`, `ccn-02`, `ccn-15`…
- **Gráfico principal** con zoom y desplazamiento (Chart.js), diezmado de renderizado a 4000 puntos por serie para mantener la fluidez; las estadísticas se calculan siempre con todos los datos.
- **Gráfica por campaña (topografía)**: movimientos verticales y horizontales por campaña, con color editable por campaña y posibilidad de ocultar campañas. Los colores y las campañas ocultas se guardan en el archivo de configuración y se restauran al cargarlo.
- **Correlación entre variables**: gráfico de dispersión con recta de regresión, r, R² y número de pares `n`. El emparejado de lecturas entre series usa una tolerancia de fechas configurable (1 día por defecto) y nunca reutiliza una lectura en dos pares.
- **Pestañas de estadística, registros y catálogo** de sensores, con renderizado solo de la pestaña visible.
- **Observaciones** asociadas a la configuración del gráfico, guardadas junto a ella.
- **Configuración en JSON**: guardar y cargar la configuración completa (presa, sistema de auscultación, fechas, sensores seleccionados, campañas, colores, tolerancia de emparejado y observaciones). El nombre de archivo sugerido es «Presa-Sistema-DE fecha Hasta fecha.json».

## Uso

1. Abre `dashboard_de_auscultacion_de_presas_final.html` en un navegador moderno.
2. Carga el archivo de datos de la presa (Excel, XML, CSV o TXT).
3. Selecciona los sensores, a mano o con comodines, y ajusta el rango de fechas.
4. Explora el gráfico principal, la gráfica por campaña y la dispersión de correlación.
5. Guarda la configuración en JSON para recuperarla en otra sesión con **Cargar configuración**.

## Tecnología

- HTML, CSS y JavaScript en un solo archivo, sin paso de compilación.
- [Chart.js](https://www.chartjs.org/) 4.4.3 con adaptador de fechas y plugin de zoom.
- [SheetJS](https://sheetjs.com/) 0.20.2 para la lectura de hojas de cálculo.
- [Tailwind CSS](https://tailwindcss.com/) e iconos [Lucide](https://lucide.dev/) vía CDN.

## Autores:
Julio Sanchez Berro, Gemini Helio, Muse, y Chatgpt para creación de prompt copletos.
