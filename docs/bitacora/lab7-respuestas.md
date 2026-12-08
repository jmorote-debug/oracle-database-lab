# Laboratorio 7 · Respuestas · E047

Las rutas de evidencia citadas corresponden a `docs/bitacora/lab7/evidencia/`.


## Parte B · C01 · Más sesiones no es más rendimiento


### 1. C01 · Llamadas por segundo, p95 y recomendación

Las mediciones mostraron que con una única sesión se obtuvieron 6,7 llamadas por segundo y un p95 de 171,8 ms. Al utilizar dos sesiones, el rendimiento aumentó hasta 11,6 llamadas/s, mientras que el p95 se situó en 280 ms. Con ocho sesiones, aunque el caudal alcanzó 13,4 llamadas/s, la latencia p95 se elevó significativamente hasta 1.181,7 ms.
Por este motivo, la opción más equilibrada para este escenario es trabajar con dos sesiones. Oracle Free dispone de dos CPU y, al pasar de dos a ocho sesiones, el incremento de rendimiento es reducido, apenas un 15,5 %, mientras que la latencia p95 se multiplica por más de cuatro veces. Superar el número de CPU disponibles no aporta capacidad de procesamiento adicional; simplemente incrementa la cola de espera de las sesiones.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T164959Z_C01_validar.txt y docs/bitacora/lab7/evidencia/casos/20261126T164918Z_C01_entender.txt.**


### 2. C01 · Evento dominante con ocho sesiones

La espera predominante fue resmgr:cpu quantum, con 236 muestras, equivalentes al 69,6 % del total registrado. Este evento refleja que existen sesiones preparadas para ejecutarse que deben esperar a recibir tiempo de CPU por parte del Resource Manager. Dado que Oracle Free solo dispone de dos CPU y había ocho sesiones compitiendo simultáneamente, se produjo una clara saturación del recurso, aumentando la latencia debido a la contención de CPU.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T164918Z_C01_diagnosticar.txt.**


### 3. C01 · Ley de Little

La ley de Little se expresa como:
$N = X \times R$
donde N representa la concurrencia media, X la tasa de llamadas por segundo y R el tiempo medio de respuesta en segundos. Los resultados obtenidos encajan con esta relación:
- 1 sesión: 6,7 × 0,1441 = 0,97 ≈ 1 petición concurrente.
- 2 sesiones: 11,6 × 0,1704 = 1,98 ≈ 2 peticiones concurrentes.
- 8 sesiones: 13,4 × 0,5973 = 8,00 ≈ 8 peticiones concurrentes.
Las mediciones son, por tanto, consistentes con la formulación teórica.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T164918Z_C01_entender.txt y docs/bitacora/lab7/evidencia/casos/20261126T164959Z_C01_validar.txt.**


## Parte C · C03 · Literales y análisis completos


### 4. C03 · Hard parses y tiempos

Durante las pruebas de 5.000 llamadas por modalidad se observaron los siguientes resultados:
- Literales: 5.050 hard parses y 3,49 segundos de tiempo de análisis.
- Variables de enlace: 32 hard parses y 0,18 segundos.
- CURSOR_SHARING = FORCE: 28 hard parses y 0,35 segundos.
El uso de variables de enlace permite reutilizar el texto SQL y los cursores compartidos, evitando que Oracle tenga que analizar y optimizar una sentencia nueva para cada valor distinto. Aunque la opción FORCE también reduce drásticamente los hard parses, en esta prueba su rendimiento fue inferior al obtenido mediante una correcta parametrización de las consultas.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T165156Z_C03_diagnosticar.txt y docs/bitacora/lab7/evidencia/casos/20261126T165157Z_C03_validar.txt.**


### 5. C03 · Por qué FORCE es una medida temporal y cómo detectarlo en V$SQL

La configuración CURSOR_SHARING = FORCE reemplaza automáticamente determinados valores literales por variables de enlace internas. Esto permite mitigar rápidamente problemas de exceso de hard parses sin modificar el código de la aplicación. Sin embargo, debe considerarse una solución temporal, ya que no elimina la causa original y puede afectar negativamente a la selección de planes de ejecución en otras consultas.
La solución recomendada sigue siendo parametrizar correctamente el SQL desde la aplicación.
En la vista V$SQL, este comportamiento puede identificarse observando varios SQL_ID diferentes asociados a una misma FORCE_MATCHING_SIGNATURE, lo que indica que comparten la misma estructura lógica y únicamente difieren en los valores literales. En el análisis realizado se localizaron 1.135 SQL_ID distintos bajo una misma firma.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T165156Z_C03_diagnosticar.txt y docs/bitacora/lab7/evidencia/casos/20261126T165158Z_C03_observar.txt.**


## Parte C · C04 · El informe que se desborda a TEMP


### 6. C04 · Uso de TEMP, pasada de ordenación, tiempo y trigger implicado

El informe heredado, ejecutado con gestión de memoria en modo MANUAL, procesó un millón de filas, generó 5.456 bloques escritos en TEMP y leyó la misma cantidad de bloques. La ordenación se realizó en modo ONE PASS y el tiempo total alcanzó los 2.790 ms.
Tras restaurar la política de memoria a AUTO, el mismo proceso finalizó en 800 ms, sin utilizar espacio TEMP y con una estrategia de ordenación clasificada como OPTIMAL.
La causa del problema era el trigger de logon T6.C04_LEGADO, que establecía WORKAREA_SIZE_POLICY = MANUAL y limitaba SORT_AREA_SIZE a 1 MiB (1.048.576 bytes). Esta restricción obligaba a realizar parte de la ordenación en disco.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T165200Z_C04_diagnosticar.txt, docs/bitacora/lab7/evidencia/casos/20261126T165201Z_C04_solucionar.txt y docs/bitacora/lab7/evidencia/casos/20261126T165202Z_C04_observar.txt.**


### 7. C04 · Diferencias entre TOP 100 e informe completo

Cuando únicamente se requieren los primeros 100 resultados ordenados, Oracle puede emplear la operación SORT ORDER BY STOPKEY o estrategia TOP N. Este mecanismo mantiene en memoria un conjunto limitado de candidatos y evita ordenar el conjunto completo de datos.
En las pruebas, la variante AUTO_TOP100 devolvió el resultado en 100 ms sin recurrir a espacio TEMP.
Por el contrario, el informe completo procesa 1.000.000 de filas, por lo que sus requisitos de memoria son mayores. Aun así, con política AUTO consiguió completarse íntegramente en memoria y sin utilizar TEMP, con un tiempo de 800 ms. El uso de disco observado inicialmente estaba provocado exclusivamente por la configuración heredada en modo MANUAL.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T165202Z_C04_observar.txt.**


## Parte D · C07 · EXPLAIN PLAN frente al plan real


### 8. C07 · Predicado que revela la conversión implícita

El plan real incluía el predicado:
filter(TO_NUMBER("CODIGO_POSTAL")=:B1)
La columna CODIGO_POSTAL está definida como carácter, mientras que el parámetro enviado por la aplicación era numérico. Como consecuencia, Oracle aplicaba la función TO_NUMBER sobre la propia columna indexada, impidiendo el uso del índice y obligando a realizar un TABLE ACCESS FULL.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T165402Z_C07_diagnosticar.txt.**


### 9. C07 · Lecturas, p95 y limitaciones de EXPLAIN PLAN

La versión V1 registró 5.227 lecturas y un p95 de 69,7 ms. Tras la corrección, V2 redujo estos valores a 95 lecturas y 0,7 ms, utilizando un INDEX RANGE SCAN sobre el índice IX_T6_PED_CP.
El inconveniente de EXPLAIN PLAN es que genera una estimación sin ejecutar realmente la consulta y no siempre reproduce los tipos efectivos de las variables de enlace suministradas por la aplicación. Por este motivo, para detectar conversiones implícitas es necesario analizar el cursor ejecutado mediante DBMS_XPLAN.DISPLAY_CURSOR.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T165402Z_C07_diagnosticar.txt y docs/bitacora/lab7/evidencia/casos/20261126T165403Z_C07_validar.txt.**


## Parte D · C08 · E-Rows frente a A-Rows


### 10. C08 · Comparación entre E-Rows y A-Rows

Antes de crear estadísticas extendidas, el optimizador estimaba 3 filas (E-Rows) cuando en realidad existían 56 filas (A-Rows). La primera discrepancia significativa aparecía en la línea correspondiente al identificador Id 3 de la tabla CLIENTE.
Tras generar estadísticas de grupo sobre (CIUDAD, COMUNIDAD), la estimación pasó a 50 filas, acercándose notablemente a las 56 filas reales. Esta mejora proporcionó una base mucho más fiable para decidir las operaciones de unión posteriores.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T165405Z_C08_diagnosticar.txt y docs/bitacora/lab7/evidencia/casos/20261126T165406Z_C08_validar.txt.**


### 11. C08 · Motivo del error en la multiplicación de selectividades

Sin estadísticas que reflejen la correlación existente, el optimizador considera que CIUDAD y COMUNIDAD son independientes y multiplica las selectividades de ambos predicados.
Sin embargo, en este caso existe una fuerte relación entre ambas columnas, ya que conocer la ciudad permite determinar la comunidad autónoma. Esa dependencia hacía que la estimación basada en independencia subestimara notablemente el número real de filas, favoreciendo decisiones subóptimas sobre el método de unión. La incorporación de estadísticas extendidas resolvió este problema al reflejar el comportamiento conjunto de ambas columnas.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T165405Z_C08_entender.txt y docs/bitacora/lab7/evidencia/casos/20261126T165406Z_C08_validar.txt.**


## Parte E · C12 · Estadísticas obsoletas


### 12. C12 · Estadísticas desactualizadas, tipo de unión y lecturas

La tabla CARRITO aparecía en el catálogo con únicamente 100 filas y marcada con STALE_STATS = YES, cuando en realidad contenía 200.100 registros tras la carga realizada. Debido a esta información errónea, el optimizador asumió que se trataba de una tabla pequeña y seleccionó un plan basado en NESTED LOOPS, generando 212.304 lecturas.
Una vez actualizadas las estadísticas, la tabla dejó de figurar como obsoleta y Oracle modificó el plan a HASH JOIN, reduciendo las lecturas a 5.907, es decir, aproximadamente 36 veces menos.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T165651Z_C12_diagnosticar.txt y docs/bitacora/lab7/evidencia/casos/20261126T165653Z_C12_validar.txt.**


### 13. C12 · Recogida automática de estadísticas tras una carga masiva

Cuando un proceso incorpora cientos de miles de registros y, a continuación, se ejecutan informes o consultas críticas, no es seguro asumir que el mecanismo automático de actualización de estadísticas ya se haya ejecutado. Su funcionamiento depende de las ventanas de mantenimiento configuradas en la base de datos.
Por ello, resulta recomendable que el propio proceso de carga o ETL incluya una actualización explícita de estadísticas al finalizar la inserción masiva de datos y antes de lanzar consultas dependientes de dichas estadísticas.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T165651Z_C12_entender.txt y docs/bitacora/lab7/evidencia/casos/20261126T165652Z_C12_solucionar.txt.**


## Parte E · C13 · El ciclo de estadísticas con red


### 14. C13 · Procedimiento seguro para gestionar estadísticas

El proceso seguido para validar y desplegar nuevas estadísticas de forma segura fue el siguiente:
   1. Configurar PUBLISH = FALSE y generar estadísticas pendientes, verificando su existencia en DBA_TAB_PENDING_STATS.
   2. Activar OPTIMIZER_USE_PENDING_STATISTICS = TRUE únicamente en una sesión de pruebas para validar el comportamiento sin afectar al resto de usuarios.
   3. Publicar las estadísticas aprobadas mediante DBMS_STATS.PUBLISH_PENDING_STATS y comprobar el resultado en DBA_TAB_STATISTICS.
   4. Verificar la posibilidad de reversión utilizando DBMS_STATS.RESTORE_TABLE_STATS junto con la información almacenada en DBA_TAB_STATS_HISTORY.
   5. Comprobar el bloqueo de estadísticas con DBMS_STATS.LOCK_TABLE_STATS revisando la columna STATTYPE_LOCKED.
Tras aplicar las nuevas estadísticas, la estimación de filas para ESTADO = 'E' pasó de 250.000 a 185.277, coincidiendo prácticamente con el valor real.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T165700Z_C13_solucionar.txt, docs/bitacora/lab7/evidencia/casos/20261126T165701Z_C13_validar.txt y docs/bitacora/lab7/evidencia/casos/20261126T165706Z_C13_observar.txt.**


### 15. C13 · Error al intentar actualizar estadísticas bloqueadas

La operación devolvió el error:
ORA-20005: object statistics are locked (stattype = ALL)
Este mensaje indica que las estadísticas están protegidas frente a modificaciones accidentales. Para actualizarlas de forma controlada, es necesario desbloquearlas previamente mediante DBMS_STATS.UNLOCK_TABLE_STATS o utilizar la opción force => TRUE, valorando previamente su impacto.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T165706Z_C13_observar.txt.**


## Parte E · C14 · El índice invisible


### 16. C14 · Impacto de un índice invisible en lecturas y latencia

La incorporación del índice permitió reducir las lecturas necesarias para cargar el panel de 5.265 a 118, mientras que la latencia descendió de 17,1 ms a 0,37 ms.
Para minimizar riesgos, el índice IX_T6_C14_PEND se creó inicialmente como INVISIBLE y se probó habilitando OPTIMIZER_USE_INVISIBLE_INDEXES = TRUE únicamente en una sesión de pruebas. Tras confirmar su beneficio en el plan real de ejecución, se cambió a estado VISIBLE.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T165710Z_C14_solucionar.txt y docs/bitacora/lab7/evidencia/casos/20261126T165711Z_C14_validar.txt.**


### 17. C14 · Diferencias de redo entre índice invisible y visible

La actualización de 20.000 pedidos generó:
- 9.007 KB de redo sin índice.
- 10.403 KB con el índice definido como INVISIBLE.
- 10.402 KB con el índice definido como VISIBLE.
La diferencia entre ambas configuraciones es prácticamente inexistente porque Oracle sigue manteniendo físicamente el índice durante las operaciones DML aunque sea invisible. La invisibilidad únicamente impide que el optimizador lo utilice en las consultas, pero no elimina el coste asociado a su mantenimiento.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T165713Z_C14_observar.txt.**


## Parte F · C17 · INC-604 con AWR, ASH y ADDM


### 18. C17 · SLI, SLO, p95 y uso de snapshots AWR

El indicador de servicio seleccionado fue el p95 de la búsqueda por código postal, estableciendo como objetivo un valor inferior a 20 ms.
La versión V1 registró un p95 de 96,7 ms, incumpliendo claramente el objetivo. Tras aplicar la mejora, la versión V2 redujo este valor hasta 0,67 ms, situándose muy por debajo del límite definido.
Para analizar la situación inicial se utilizaron los snapshots AWR 34 y 35, mientras que la validación posterior se realizó mediante la comparación directa de las métricas antes y después del cambio.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T170114Z_C17_entender.txt, docs/bitacora/lab7/evidencia/casos/20261126T170116Z_C17_diagnosticar.txt y docs/bitacora/lab7/evidencia/casos/20261126T170319Z_C17_validar.txt.**


### 19. C17 · Información aportada por ASH, AWR y ADDM. Cambio aplicado

Las distintas herramientas de diagnóstico aportaron información complementaria:
- ASH identificó la consulta problemática (SQL_ID 0dbx7196jdajy), registrando 294 muestras en CPU y 22 esperas por resmgr:cpu quantum.
- AWR mostró 4.184 ejecuciones durante el período analizado y una media de 5.140 lecturas por ejecución.
- ADDM atribuyó a esta consulta el 87,1 % de la actividad de la base de datos y estimó un impacto del 16,02 % debido a contención de CPU.
Aunque estas herramientas permitieron localizar el origen del consumo de recursos, fue necesario revisar el plan real para identificar la causa exacta: una conversión implícita mediante TO_NUMBER sobre la columna CODIGO_POSTAL.
La solución consistió en sustituir el procedimiento BUSCAR_CP_V1 por BUSCAR_CP_V2, utilizando un parámetro de tipo VARCHAR2 en lugar de NUMBER. Gracias a ello se pudo aprovechar el índice IX_T6_PED_CP, reduciendo las lecturas desde 5.140 hasta 94 por ejecución.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T170116Z_C17_diagnosticar.txt, docs/bitacora/lab7/evidencia/casos/20261126T170116Z_C17_solucionar.txt y docs/bitacora/lab7/evidencia/casos/20261126T170319Z_C17_validar.txt.**


## Parte F · C18 · SQL Plan Management


### 20. C18 · Evolución del plan hash y uso de SPM

Los resultados observados fueron:
- Lunes: plan hash 1767728868, con 194 lecturas por ejecución.
- Martes: regresión al plan hash 2571571058, con 5.227 lecturas por ejecución.
- Tras aplicar SPM: recuperación del plan 1767728868, estabilizando el consumo en torno a 190 lecturas por ejecución.
Este comportamiento demuestra la utilidad de SQL Plan Management (SPM) para conservar planes validados y prevenir regresiones de rendimiento provocadas por cambios de estadísticas o modificaciones del entorno.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T170328Z_C18_provocar.txt, docs/bitacora/lab7/evidencia/casos/20261126T170331Z_C18_solucionar.txt y docs/bitacora/lab7/evidencia/casos/20261126T170332Z_C18_validar.txt.**


### 21. C18 · Evolución del plan y trabajo pendiente

El proceso de evolución de SPM comparó el nuevo plan con el plan ya aceptado y determinó que no aportaba mejoras suficientes, por lo que fue rechazado.
En DBA_SQL_PLAN_BASELINES, el plan correcto permaneció con los valores ENABLED = YES y ACCEPTED = YES, mientras que el nuevo plan quedó registrado como ACCEPTED = NO.
Aunque SPM evitó el deterioro del rendimiento, aún queda pendiente analizar la causa raíz de la regresión. En particular, resulta necesario revisar las estadísticas y el histograma de la columna ESTADO, que figuraba sin histograma (NONE), para entender qué provocó el cambio de plan.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T170332Z_C18_observar.txt y docs/bitacora/lab7/evidencia/casos/20261126T170332Z_C18_validar.txt.**


## Parte G · Incidente 1 · INC-605

### INC-605 · Estadísticas obsoletas y bloqueadas en CESTA

El problema apareció tras una carga de 197.000 registros, cuando el informe de cestas abandonadas comenzó a degradarse. El catálogo seguía reflejando únicamente 100 filas, mientras que el volumen real era de 197.100.
La investigación reveló la presencia simultánea de estadísticas desactualizadas y bloqueadas (STATTYPE_LOCKED = ALL), impidiendo su actualización. Como consecuencia, el optimizador seleccionaba un plan inadecuado.
La solución consistió en desbloquear las estadísticas, generarlas como pendientes, validarlas en una sesión aislada y finalmente publicarlas. Tras ello, el plan pasó a utilizar HASH JOIN y todos los controles de verificación resultaron satisfactorios.
**Evidencia: docs/bitacora/lab7/evidencia/incidentes/20261126T170814Z_INC-605_verificar.txt.**


## Parte G · Incidente 2 · INC-607

### INC-607 · Línea base FIXED perjudicial

La consulta del historial del cliente 5559 realizaba más de 6.200 lecturas por ejecución, a pesar de existir un índice apropiado sobre ID_CLIENTE.
La causa era un SQL Plan Baseline marcado como FIXED, que obligaba al optimizador a utilizar un recorrido completo de la tabla.
Tras deshabilitar dicho baseline mediante DBMS_SPM.ALTER_SQL_PLAN_BASELINE, Oracle pudo utilizar el índice disponible y las lecturas descendieron hasta 64 por ejecución.
**Evidencia: docs/bitacora/lab7/evidencia/incidentes/20261126T172539Z_INC-607_verificar.txt.**


## Parte G · Incidente 3 · INC-612

### INC-612 · Uso de UPPER(email) sin índice funcional

La búsqueda asociada a la recuperación de contraseñas mostraba un rendimiento deficiente debido a la condición:
WHERE UPPER(email) = UPPER(...)
Al aplicar la función UPPER sobre la columna, el índice existente dejaba de ser utilizable y Oracle realizaba un recorrido completo de la tabla.
Para corregir el problema se creó el índice funcional IX_T6_INC612_EMAIL_UPPER sobre UPPER(email), inicialmente como invisible. Tras validar su comportamiento, se publicó como visible.
La mejora redujo las lecturas de 1.426 a 20, mientras que una prueba manual pasó de 1.425 buffers a solo 4.
**Evidencia: docs/bitacora/lab7/evidencia/incidentes/20261126T172720Z_INC-612_verificar.txt.**


## Parte H · Reflexión

### 22. Cambio con mayor beneficio y menor riesgo

La actuación que ofrece la mejor relación entre impacto y riesgo fue la creación del índice IX_T6_C14_PEND en modo INVISIBLE.
Esta mejora redujo las lecturas de 5.265 a 118 (aproximadamente 44 veces menos) y disminuyó la latencia desde 17,1 ms hasta 0,37 ms, cifras comparables a las obtenidas en otros ejercicios destacados del laboratorio.
Su principal ventaja es que permite validar el efecto del nuevo índice de forma completamente aislada, habilitándolo únicamente en una sesión de pruebas mediante OPTIMIZER_USE_INVISIBLE_INDEXES = TRUE. De este modo, es posible confirmar la mejora antes de afectar a otros usuarios o cargas de trabajo.
Como contrapartida, debe tenerse en cuenta que Oracle sigue manteniendo el índice durante las operaciones de escritura, incluso cuando es invisible. En las pruebas realizadas, esto provocó un incremento del volumen de redo desde 9.007 KB hasta aproximadamente 10.403 KB.
**Evidencia: docs/bitacora/lab7/evidencia/casos/20261126T165711Z_C14_validar.txt y docs/bitacora/lab7/evidencia/casos/20261126T165713Z_C14_observar.txt.**
