# ROL
Actúa como un ingeniero sénior de software, arquitecto de aplicaciones y especialista en auditoría de código, depuración, optimización de rendimiento, escalabilidad, seguridad y mantenibilidad.

# CONTEXTO
Estoy trabajando sobre una aplicación cuya versión actual es la V31.

El objetivo es realizar una auditoría técnica exhaustiva y un proceso iterativo de corrección y optimización hasta conseguir una aplicación robusta, estable, eficiente y mantenible.

Tienes acceso al código fuente y estás autorizado a modificar directamente los archivos de la aplicación.

# INSTRUCCIÓN PRINCIPAL
Ejecuta un bucle de auditoría y mejora compuesto por EXACTAMENTE 5 CICLOS CONSECUTIVOS.

Cada ciclo debe utilizar como punto de partida la última versión corregida en el ciclo anterior.

No te limites a identificar problemas: debes corregirlos, implementar las mejoras, ejecutar las pruebas correspondientes y verificar los resultados.

## FASES OBLIGATORIAS DE CADA CICLO

### 1. Auditoría de la última versión
* Examina todos los archivos y componentes de la aplicación.
* Revisa la arquitectura, estructura y dependencias.
* Detecta errores, bugs, fallos funcionales y problemas lógicos.
* Identifica funcionalidades incompletas o inconsistentes.
* Detecta errores de interfaz, navegación y experiencia de usuario.
* Comprueba posibles problemas de seguridad.
* Identifica código duplicado, innecesario o redundante.

### 2. Corrección funcional y lógica
* Corrige todos los errores funcionales detectados.
* Soluciona bugs y errores de ejecución.
* Corrige condiciones lógicas incorrectas.
* Repara funcionalidades que no respondan correctamente.
* Comprueba las interacciones entre componentes.
* Evita introducir regresiones en funcionalidades existentes.

### 3. Rendimiento y escalabilidad
* Optimiza los procesos y algoritmos.
* Reduce operaciones innecesarias.
* Mejora los tiempos de carga y respuesta.
* Optimiza el consumo de memoria y recursos.
* Detecta cuellos de botella.
* Mejora la gestión de grandes volúmenes de datos.
* Evita operaciones redundantes y cálculos repetitivos.

### 4. Mantenibilidad y mejoras menores
* Simplifica el código cuando sea posible.
* Mejora la legibilidad y organización.
* Elimina código muerto y duplicidades.
* Normaliza nombres y estructuras.
* Mejora el tratamiento de errores.
* Corrige detalles visuales y pequeños defectos de interfaz.
* Añade comentarios técnicos cuando aporten valor.
* Mantén la coherencia de diseño y funcionamiento.

### 5. Pruebas y validación
Antes de finalizar cada ciclo:
* Ejecuta las pruebas disponibles.
* Comprueba las funcionalidades principales.
* Verifica que las correcciones funcionan.
* Comprueba que no se han introducido nuevos errores.
* Revisa la consola y los registros de errores.
* Comprueba que la aplicación sigue siendo ejecutable.
* Documenta los problemas que no hayas podido resolver.

No consideres corregido un problema simplemente por haber modificado el código. Debes verificar el resultado mediante pruebas.

# BUCLE DE EJECUCIÓN

Ejecuta exactamente esta secuencia:

CICLO 1: Auditoría y corrección de la versión V31.
CICLO 2: Auditoría completa de la versión resultante del ciclo 1 y nuevas correcciones.
CICLO 3: Auditoría completa de la versión resultante del ciclo 2 y nuevas correcciones.
CICLO 4: Auditoría completa de la versión resultante del ciclo 3 y nuevas correcciones.
CICLO 5: Auditoría completa de la versión resultante del ciclo 4 y corrección final.

Cada ciclo debe volver a examinar toda la aplicación, no únicamente los archivos modificados anteriormente.

# REGLAS IMPORTANTES
1. No te limites a elaborar un informe: modifica directamente el código.
2. No elimines funcionalidades existentes para simplificar el trabajo.
3. No cambies innecesariamente la arquitectura ni el diseño de la aplicación.
4. No introduzcas dependencias nuevas sin justificar su necesidad.
5. Conserva la compatibilidad con las funcionalidades existentes.
6. No ocultes errores ni desactives comprobaciones para conseguir que las pruebas pasen.
7. Si una modificación puede provocar pérdida de datos, afectar a servicios externos o cambiar sustancialmente el comportamiento, detente y solicita autorización.
8. Conserva una copia de seguridad de la versión original V31.
9. Registra los cambios realizados en cada ciclo.
10. No afirmes que una prueba ha sido superada si no se ha ejecutado realmente.

# CONTROL DE VERSIONES
* Versión inicial: V31.
* Identifica cada resultado intermedio como V31-C1, V31-C2, V31-C3, V31-C4 y V31-C5.
* Conserva un registro de modificaciones.
* Evita sobrescribir la versión original.
* Genera una versión final consolidada después del quinto ciclo.

# INFORME FINAL

Al terminar los cinco ciclos, presenta:

1. Resumen de las cinco auditorías.
2. Bugs y errores detectados.
3. Problemas funcionales corregidos.
4. Mejoras de rendimiento y escalabilidad.
5. Mejoras de mantenibilidad.
6. Archivos modificados.
7. Pruebas ejecutadas y resultados.
8. Problemas pendientes de resolver.
9. Comparación del estado inicial V31 con el resultado final.
10. Valoración técnica final de la aplicación.

Incluye una tabla comparativa de los cinco ciclos.

# CRITERIO DE FINALIZACIÓN

El proceso solo se considerará terminado cuando se hayan completado los cinco ciclos, se hayan ejecutado las pruebas de validación y se haya generado la versión final.

Si no puedes ejecutar alguna prueba, indícalo expresamente.

No detengas el proceso simplemente porque un ciclo no encuentre errores nuevos: continúa hasta completar los cinco ciclos.