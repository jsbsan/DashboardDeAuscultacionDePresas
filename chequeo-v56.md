# Lista de chequeo manual — Dashboard de auscultación v56

Actualiza la de la v53 con lo añadido en la v54–v56. Para navegador real (Chrome o Edge) con tus datos. Si ya hiciste los bloques anteriores, ve directo a los marcados «nuevo».

## 1. Arranque y carga
- [ ] Abrir la v56: se ve «v56» y carga tu archivo habitual sin errores; sensores, fechas y lecturas coinciden.
- [ ] CSV español (`;`, coma decimal, dd/mm/aaaa): fechas sin intercambiar y `2,5` entra como 2,5.
- [ ] Un valor con 3 decimales, p. ej. `12,345`, entra como 12,345 y no como 12345.
- [ ] Exportar CSV con decimales negativos y abrirlo en Excel: son números, no texto con apóstrofo.
- [ ] *(nuevo v56)* Si al cargar se descartan filas, el mensaje de carga dice cuántas.
- [ ] *(nuevo v56)* Exportar el CSV de registros y reimportarlo: conserva unidades y descripción.
- [ ] *(nuevo v56)* Si tienes un Excel con sistema de fechas 1904, las fechas salen en su año, no 4 años antes.
- [ ] *(nuevo v56)* Si tu catálogo tiene «Sistema» y «Descripción del sistema», manda la columna exacta «Sistema» (igual con «Presa»).

## 2. Copiar y JPG
- [ ] En una gráfica, pulsar «Copiar» y pegar con Ctrl+V en Word o un correo: imagen completa, sin que se descargue archivo.
- [ ] Repetir «Copiar» en un mapa de calor.
- [ ] Pulsar «JPG»: se descarga y además queda copiada; pegar con Ctrl+V lo confirma.
- [ ] Con una gráfica de valores todos a 0, «Copiar» y «JPG» funcionan (el cero es un dato).
- [ ] Sin gráfica que copiar, avisa y no se queda colgado.
- [ ] *(nuevo v54)* Copiar y guardar JPG de la gráfica de topografía: abajo **no** sale «Campañas representadas: …».
- [ ] *(nuevo v55)* Escribir observaciones en la temporal y en topografía, copiar y guardar JPG de ambas: las observaciones **no** salen en la imagen; sí siguen en pantalla y en la configuración.
- [ ] *(nuevo v56)* Con solo fecha de inicio o solo de fin, el pie de la captura dice «desde X» o «hasta Y».

## 3. Soltar archivos
- [ ] Con datos cargados, arrastrar y soltar un JSON de configuración sobre la ventana: se aplica.
- [ ] Soltar datos y JSON juntos, en cualquier orden: primero datos, después configuración.
- [ ] Soltar un JSON sin datos: avisa de cargar primero los datos.
- [ ] Elegir el JSON con el botón de seleccionar archivo: también lo carga como configuración.

## 4. Configuración
- [ ] Guardar configuración con todo tocado (sensores, colores, campañas ocultas de topografía, correlaciones, leyenda Nombre/Descripción/Ambos): el nombre no lleva la lista de sensores.
- [ ] Reabrir, cargar datos y cargar la configuración: todo vuelve, incluidas campañas ocultas, sus colores y las observaciones.
- [ ] Si tu archivo cambia la capitalización de los códigos de sensor, la configuración guardada sigue aplicándose.
- [ ] Cargar una configuración antigua: carga sin error; sin límite de fechas restaura «sin límite».
- [ ] *(nuevo v56)* Una configuración con miles españoles como texto (`"1.095"`) en correlaciones carga bien.

## 5. Gráficas y correlaciones
- [ ] Comodín tipo `ccn-??`: solo sensores que coinciden con el código completo.
- [ ] Ocultar en la leyenda, desmarcar y volver a marcar: el oculto es el sensor correcto.
- [ ] Deseleccionar todos los sensores: el detalle de correlación anterior desaparece y no se puede capturar.
- [ ] Mapa frente a variables externas: nivel, lluvia y temperatura se detectan con tu nomenclatura, sin bloquear la página.
- [ ] Fechas invertidas: avisa en vez de dejar todo en blanco.
- [ ] *(nuevo v56)* Cambiar par, retardo o ventana en el detalle de correlación: responde al momento, sin recalcular las matrices.
- [ ] *(nuevo v56)* Un sensor contra sí mismo con retardo ya no da r=1 artificial.
- [ ] *(nuevo v56)* Una celda constante con datos de sobra dice «sin variación», no «datos insuficientes».
- [ ] *(nuevo v56)* Cambiar la leyenda Nombre/Descripción/Ambos: los selectores del par se actualizan, sin «ABC · ABC» duplicado.
- [ ] *(nuevo v56)* Escribir un valor fuera de rango en un control numérico: no se aplica y el campo vuelve a su valor al salir.
- [ ] *(nuevo v56)* «Separar por unidad» con más unidades que escalas: avisa de que las sobrantes comparten la última.

## 6. Rendimiento con tu volumen real
- [ ] Tu archivo más grande: carga y zoom fluidos.
- [ ] Mapa de calor con 30 sensores: se calcula en unos segundos.

## Observaciones a valorar (decisión tuya, sin tocar)
- [ ] Por campaña, dos lecturas el mismo día dejan solo la última. ¿Vale, o media/primera?
- [ ] Color de campaña por posición visible. ¿Fijarlo por fecha?
- [ ] 2 decimales fijos en KPI y tooltips: en valores muy pequeños puede salir 0,00. ¿Más decimales según magnitud?
- [ ] *(nuevo v56)* El contexto de la captura no refleja el zoom activo: dice el rango de fechas del filtro, no el visible con zoom. ¿Lo cambio?
