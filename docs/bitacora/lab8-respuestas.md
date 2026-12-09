# Laboratorio 8 · Respuestas · E047

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab8-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab8/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab8/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · La sesión bloqueadora

1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?

. En el diagnóstico, la raíz del bloqueo fue la sesión SID 207 (SERIAL# 9155), usuario U8, acción «pantalla-ana». Estaba INACTIVE desde hacía 13 s y su última operación era un UPDATE sobre la cuenta 1. Esperaban tres sesiones (SID 46, 162 y 176), todas con el evento «enq: TX - row lock contention». El saldo confirmado seguía siendo 1.000 €.
: docs/bitacora/lab8/evidencia/casos/20261209T173135Z_C01_diagnosticar.txt

2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?

Aumentar el aislamiento no libera la fila: el bloqueo existe porque una transacción quedó abierta sin COMMIT ni ROLLBACK. Reiniciar toda la base sería desproporcionado y afectaría al resto de usuarios. Se terminó únicamente al bloqueador mediante SID y SERIAL#; así su cambio sin confirmar se deshizo y las tres transferencias pudieron completarse. Configuré MAX_IDLE_BLOCKER_TIME = 5 minutos como prevención; al acabar el caso se devolvió a 0 para las pruebas siguientes.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T173139Z_C01_solucionar.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T173139Z_C01_validar.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T173140Z_C01_observar.txt

## Parte B · C02 · El interbloqueo (ORA-00060)

1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.

El grafo muestra el ciclo entre las sesiones 215 y 219:
• TX-000A0017-0000060E-CE1992F3-00000000: sesión 215 tiene X y sesión 219 espera X.
• TX-0001001C-0000032D-CE1992F3-00000000: sesión 219 tiene X y sesión 215 espera X.
Cada transferencia bloqueaba primero su cuenta de origen y después pedía la de destino, justo al revés que la otra.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T173307Z_C02_diagnosticar.txt

2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?

Oracle detectó ORA-00060 y eligió una víctima: deshizo la sentencia fallida, no automáticamente toda su transacción. En la prueba, la aplicación realizó ROLLBACK para cancelar la transferencia de L1; solo se confirmó L2 y los saldos quedaron en 1.020/980 €. La solución fue tomar ambas filas con FOR UPDATE en ORDER BY id_cuenta antes de modificarlas: así no se forma una espera circular. La validación terminó con ambas transferencias OK y saldos 1.010/990 €.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T173306Z_C02_entender.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T173312Z_C02_validar.txt

## Parte B · C03 · La clave ajena sin índice

1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?

El proceso «bajas» (SID 162) esperaba «enq: TX - row lock contention» con REQUEST = S(4) en un bloqueo TX. Su BLOCKING_SESSION era 176, la sesión «cafeteria» que había insertado un movimiento de la cuenta 55 sin confirmar. ROW_WAIT_OBJ# apuntaba a MOVIMIENTO, aunque el DELETE afectaba a CUENTA 10003, que tenía 0 movimientos. El diagnóstico localizó la FK MOVIMIENTO.ID_CUENTA sin índice.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T173547Z_C03_entender.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T173548Z_C03_diagnosticar.txt

2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?

Antes del índice, el DELETE seguía esperando cuando se observó el bloqueo (la simulación marcaba 5,4 s; no quedó registrado un tiempo final de ejecución). Con IX_MOV_CUENTA sobre MOVIMIENTO(ID_CUENTA), la repetición terminó en 0,00 s y no quedaron sesiones esperando. Crear el índice ONLINE permite que continúe el DML durante su construcción, aunque la operación aún puede esperar transacciones abiertas. Crear el índice tomó 0,61 s.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T173546Z_C03_provocar.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T173551Z_C03_solucionar.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T173558Z_C03_validar.tx

## Parte B · C04 · La actualización perdida

1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.

La cuenta 400 partía de 1.000 €. Tres ingresos de 100 € deberían dejar 1.300 €, pero el procedimiento defectuoso terminó en 1.100 €. Secuencia simplificada: I1 lee 1.000 → I2 lee 1.000 → I3 lee 1.000; después I1 escribe 1.100 → I2 escribe 1.100 → I3 escribe 1.100. Las últimas escrituras sustituyeron el saldo anterior sin sumar los otros ingresos. No se produjo un error SQL.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T173716Z_C04_entender.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T173716Z_C04_diagnosticar.tx

2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.

SELECT ... FOR UPDATE bloquea la fila desde la lectura: evita perder cambios, pero obliga a que los ingresos esperen (en la prueba, unos 3 s para los tres). UPDATE cuenta SET saldo = saldo + :importe hace la suma directamente en la base y evita una lectura previa; suele acortar el bloqueo. El control optimista con versión no bloquea al leer, pero exige detectar un UPDATE de 0 filas y reintentar. El método aplicado fue FOR UPDATE y el saldo final fue 1.300 €.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T173717Z_C04_solucionar.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T173721Z_C04_validar.txt

## Parte B · C09 · ORA-00054 y la cola de pagos

1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?

La tabla PAGO_PENDIENTE estaba retenida por la sesión SID 60, MODULE = L8-C09 y ACTION = cobros. El estado era INACTIVE, con bloqueo de tabla RX(3) (ROW EXCLUSIVE), propio de un DML sin confirmar. Cuando el otro proceso intentó ALTER TABLE, se produjo ORA-00054 porque DDL_LOCK_TIMEOUT valía 0: el DDL no esperó a que se liberara la tabla.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T173806Z_C09_diagnosticar.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T173806Z_C09_entender.txt

2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?

El segundo cobrador obtuvo con SKIP LOCKED los pagos 3, 4, 5 y 6; omitió los pagos 1 y 2, ya reservados. Con DDL_LOCK_TIMEOUT = 60 el ALTER TABLE esperó 5,12 s y pudo ampliar ESTADO a VARCHAR2(12). NOWAIT falla inmediatamente si la fila está ocupada; WAIT n espera hasta n segundos; SKIP LOCKED no espera, sino que devuelve únicamente las filas libres. La validación comprobó 0 sesiones bloqueadoras.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T173814Z_C09_solucionar.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T173814Z_C09_validar.txt

## Parte B · C13 · SAVEPOINT y LOCK TABLE

1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?

Antes de corregir L8_PAGAR, las cuentas 501, 502 y 503 estaban en 1.000, 1.000 y 0 €. La comisión de 2 € fallaba por CK_SALDO_NO_NEGATIVO y el ROLLBACK general anulaba también el pago, dejando los mismos saldos. Tras añadir SAVEPOINT antes_comision, el fallo solo deshizo esa comisión: quedaron 900, 1.100 y 0 €, con una comisión pendiente registrada. ROLLBACK TO deshace lo posterior al punto, conserva lo anterior y no finaliza la transacción: esta sigue abierta hasta COMMIT o ROLLBACK.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T172837Z_C13_entender.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T172851Z_C13_validar.txt

2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?

Después de ROLLBACK TO, S2, que ya esperaba la fila 502, permaneció esperando la finalización de la transacción de S1; una sesión nueva S3 pudo bloquear 502 inmediatamente con FOR UPDATE NOWAIT. El UPDATE de S1 mantenía un bloqueo de tabla TM RX(3). Este modo es incompatible con SHARE (S(4)), por lo que SHARE MODE NOWAIT dio ORA-00054, pero sí es compatible con ROW SHARE (RS(2)), que se concedió.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T172849Z_C13_diagnosticar.txt

## Parte B · C14 · Lectura consistente del cuadre

1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?

Con READ COMMITTED la diferencia entre las dos sumas fue 500 €, porque entre ellas otra sesión confirmó un ingreso de 500 € y cada SELECT tomó una foto distinta al comenzar. Con SERIALIZABLE la diferencia fue 0 € porque la transacción conservó su misma versión de lectura. Con SET TRANSACTION READ ONLY también fue 0 €, sin bloquear el ingreso concurrente. El saldo de la cuenta 1 acabó en 1.500 €.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T173923Z_C14_entender.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T173926Z_C14_diagnosticar.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T173929Z_C14_validar.txt

2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?

El UPDATE dentro de READ ONLY produjo ORA-01456, porque en esa transacción no están permitidas operaciones de escritura. Mantener una transacción de solo lectura durante mucho tiempo exige que Oracle conserve versiones antiguas de las filas mediante undo. Si otros procesos modifican muchos datos y ese undo se reutiliza antes de terminar el informe, puede aparecer ORA-01555. Por eso una foto consistente durante mucho tiempo tiene un coste de espacio y retención.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T173926Z_C14_diagnosticar.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T173930Z_C14_observar.txt

## Parte C · C05 · ORA-01555

1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?

El tablespace UNDO_L8 tenía 10 MB, AUTOEXTENSIBLE = NO y UNDO_RETENTION = 900 s. El informe falló tras 20,23 s de tiempo medido, con ORA-01555, al intentar reanudar la lectura desde una foto antigua. En la consulta de V$UNDOSTAT aparecieron MAXQUERYLEN = 0 y SSOLDERRCNT = 1: el contador confirma un snapshot too old en esa franja, aunque el MAXQUERYLEN mostrado no refleja la duración de este informe. Después se amplió a 200 MB, autoextensible, con retención de 1.800 s.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T174628Z_C05_provocar.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T174646Z_C05_entender.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T174646Z_C05_diagnosticar.txt

2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?

El ORA-01555 lo recibe el lector: el informe necesita reconstruir filas como estaban cuando abrió el cursor. Lo provocan indirectamente los lotes escritores, que modifican MOVIMIENTO y realizan numerosos COMMIT, permitiendo reutilizar versiones antiguas del undo. RETENTION GUARANTEE protegería esas versiones, pero no crea espacio adicional: si el undo se llena, los escritores pueden fallar con ORA-30036. Con el undo ampliado, el informe leyó correctamente 200.000 filas.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T174708Z_C05_validar.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T174709Z_C05_observar.txt

## Parte C · C06 · ORA-30036

1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.

La carga de 200.000 filas necesitó USED_UBLK = 5.651 bloques, equivalentes a 44,1 MB de undo en la validación. Inicialmente UNDO_L8 tenía solo 10 MB y AUTOEXTENSIBLE = NO, por eso la operación falló con ORA-30036 al intentar ampliar un segmento. En el diagnóstico había 8,4 MB UNEXPIRED y 0,6 MB EXPIRED. Tras crecer a 200 MB y permitir autoextensión, la sentencia completó las 200.000 actualizaciones.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T174755Z_C06_entender.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T174755Z_C06_diagnosticar.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T174758Z_C06_validar.txt

2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?

Si dividiera la carga en lotes con COMMIT, cada lote sería atómico por separado, pero perdería la atomicidad del proceso completo: un fallo dejaría confirmados los lotes anteriores. Además, confirmar frecuentemente podría aumentar el riesgo de ORA-01555 para lectores concurrentes. Solo lo aceptaría si el negocio permite procesar por tramos independientes, con control de progreso y un mecanismo de reanudación o compensación. Para una operación que debe ser indivisible, es mejor dimensionar correctamente el undo.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T174759Z_C06_observar.txt

## Parte C · C12 · Recuperación de la instancia

1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.

Tras SHUTDOWN ABORT, la cuenta 1 quedó en 1.111 €, porque el UPDATE tenía COMMIT; la cuenta 2 volvió a 1.000 €, porque su cambio a 2.222 € estaba pendiente. El alert log registró «Crash Recovery excluding pdb 2 which was cleanly closed», «Started redo application at», «Completed redo application of 54.39MB» y «Completed crash recovery at». Las pruebas confirmaron que FREEPDB1 abrió en READ WRITE y ambos saldos eran correctos.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T174900Z_C12_solucionar.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T174901Z_C12_validar.txt

2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?

El roll forward aplica el redo necesario para rehacer los cambios de los bloques, incluidos aquellos que aún no estaban confirmados. Después, el rollback utiliza undo para eliminar los efectos de las transacciones sin COMMIT. No hubo que restaurar una copia porque fue una caída de instancia, no una pérdida de ficheros: los datafiles y los redo logs en línea seguían disponibles. STARTUP activó automáticamente la recuperación.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T174901Z_C12_observar.txt

## Parte C · C15 · Flashback, undo temporal y cambio de undo

1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?

Se anotó el SCN 13691113 cuando la cuenta 77 tenía 20 movimientos. Después del DELETE confirmado quedó en 0, pero SELECT ... AS OF SCN 13691113 todavía mostró las 20 filas; el INSERT de recuperación devolvió el total a 20. La recuperación era posible mientras existieran en undo las versiones anteriores necesarias. UNDO_RETENTION se encontraba en 900 s como objetivo, pero sin garantía de conservar los datos exactamente 900 s si había presión de espacio.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T174933Z_C15_provocar.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T174935Z_C15_diagnosticar.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T174936Z_C15_validar.txt

2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?

Al insertar 20.000 filas en la tabla temporal, TEMP_UNDO_ENABLED = FALSE generó 124.708 bytes de redo y TRUE solo 280 bytes. Con TRUE, el undo de esa tabla temporal se gestionó en TEMP, reduciendo mucho el redo generado. Durante el cambio de UNDO_TABLESPACE, el diagnóstico mostró los 10 segmentos de UNDOTBS1 en OFFLINE y los 10 de UNDO_L8B en ONLINE. La práctica restauró UNDOTBS1 y eliminó el tablespace de prueba.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T174935Z_C15_diagnosticar.txt  ·  docs/bitacora/lab8/evidencia/casos/20261209T174936Z_C15_validar.txt

## Parte D · Incidente 1 · INC-801

- **Síntoma (con números):** Desde la mañana, tres transferencias de +5 € a la cuenta 147 no terminaban; el saldo seguía en 1.000 € en vez de 1.015 €. El verificador mostró 3 sesiones esperando «enq: TX - row lock contention», mientras el resto de cuentas funcionaba.
Evidencias: docs/bitacora/lab8/evidencia/incidentes/20261209T175118Z_INC-801_verificar.txt

- **Pasos del PB-8 seguidos (herramientas y vistas):** Seguí PB-8 comprobando primero el fallo con incidente8 INC-801 verificar y consultando el árbol con t8 bloqueos. La raíz era la sesión 176, SERIAL# 32795, MODULE INC-801, ACTION pantalla, STATUS INACTIVE; debajo aparecían tres sesiones de transferencia ACTIVE esperando la fila de CUENTA.
Evidencias: docs/bitacora/lab8/evidencia/incidentes/20261209T175118Z_INC-801_verificar.txt

- **Causa raíz:** La pantalla de ajustes había dejado una transacción abierta que retenía el bloqueo de la cuenta 147. Aunque la sesión estaba inactiva y no ejecutaba SQL en ese momento, las tres transferencias necesitaban el mismo recurso para actualizar el saldo.
Evidencias: docs/bitacora/lab8/evidencia/incidentes/20261209T175118Z_INC-801_verificar.txt

- **Arreglo aplicado (órdenes exactas) y por qué ese:** Se terminó la sesión concreta 176,32795 mediante PL/SQL dinámico equivalente a ALTER SYSTEM KILL SESSION '176,32795' IMMEDIATE; y se ejecutó ALTER SYSTEM SET max_idle_blocker_time = 5;. Era preferible matar solo al bloqueador abandonado antes que reiniciar Oracle, sabiendo que su trabajo sin confirmar se desharía.
Evidencias: docs/bitacora/lab8/evidencia/incidentes/20261209T175319Z_INC-801_verificar.txt

- **Verificación (archivo de evidencia con todo OK):** La verificación final indicó 0 sesiones en espera, 3 transferencias confirmadas y saldo 1.015 €, con MAX_IDLE_BLOCKER_TIME = 5 minutos. Después, t8 bloqueos no mostró ninguna sesión bloqueadora. Todas las condiciones del incidente quedaron en OK.
Evidencias: docs/bitacora/lab8/evidencia/incidentes/20261209T175319Z_INC-801_verificar.txt

- **Prevención (qué evitaría que se repita) y qué precio aceptas:** La prevención fue configurar MAX_IDLE_BLOCKER_TIME a 5 minutos para terminar sesiones inactivas que estén bloqueando a otras. El coste es que una sesión legítima, si permanece inactiva mientras retiene recursos, puede perder su transacción sin confirmar; la aplicación debe avisar y gestionar reintentos.
Evidencias: docs/bitacora/lab8/evidencia/incidentes/20261209T175319Z_INC-801_verificar.txt


## Parte D · Incidente 2 · INC-808

- **Síntoma (con números):** La vista U8.V_CAMPANA devolvía 0 clientes cuando Marketing esperaba 600. En SEGMENTO_VETADO había dos filas: ESTANDAR y NULL. De los 2.000 clientes, 1.200 eran ESTANDAR, 600 PREMIUM y 200 no tenían segmento.
Evidencias: docs/bitacora/lab8/evidencia/incidentes/20261209T175405Z_INC-808_verificar.txt

- **Pasos del PB-8 seguidos (herramientas y vistas):** Comprobé el fallo con incidente8 INC-808 verificar y revisé las agrupaciones por segmento en U8.SEGMENTO_VETADO y U8.CLIENTE. Consulté además la definición de U8.V_CAMPANA en DBA_VIEWS: usaba «segmento NOT IN (SELECT segmento FROM u8.segmento_vetado)». La pista del PB-8 era comprobar la presencia de NULL en esa subconsulta.
Evidencias: docs/bitacora/lab8/evidencia/incidentes/20261209T175405Z_INC-808_verificar.txt

- **Causa raíz:** La condición NOT IN devuelve UNKNOWN cuando su lista contiene NULL y no hay coincidencia explícita. Como un WHERE solo conserva filas cuya condición es TRUE, la vista quedó vacía aunque existieran 600 clientes PREMIUM permitidos. El NULL pertenecía a los datos de Marketing y no debía eliminarse.
Evidencias: docs/bitacora/lab8/evidencia/incidentes/20261209T175405Z_INC-808_verificar.txt

- **Arreglo aplicado (órdenes exactas) y por qué ese:** Reemplacé la vista por CREATE OR REPLACE VIEW u8.v_campana AS SELECT c.id_cliente, c.nombre FROM u8.cliente c WHERE c.segmento IS NOT NULL AND NOT EXISTS (SELECT 1 FROM u8.segmento_vetado v WHERE v.segmento = c.segmento);. NOT EXISTS comprueba coincidencias reales; el IS NOT NULL excluye expresamente a los clientes sin segmento.
Evidencias: docs/bitacora/lab8/evidencia/incidentes/20261209T175557Z_INC-808_verificar.txt

- **Verificación (archivo de evidencia con todo OK):** La vista pasó a devolver exactamente 600 clientes y la comprobación de SEGMENTO_VETADO confirmó que seguía existiendo 1 valor NULL. incidente8 INC-808 verificar mostró OK en las tres comprobaciones. No fue necesario borrar ni alterar datos de Marketing.
Evidencias: docs/bitacora/lab8/evidencia/incidentes/20261209T175557Z_INC-808_verificar.txt

- **Prevención (qué evitaría que se repita) y qué precio aceptas:** Mantendría la consulta con NOT EXISTS y la condición explícita de segmento, además de incorporar una prueba con segmentos vetados que incluyan NULL. El precio es un poco más de cuidado en SQL y en las pruebas; a cambio, un dato opcional de otra área no deja vacía toda la campaña.
Evidencias: docs/bitacora/lab8/evidencia/incidentes/20261209T175557Z_INC-808_verificar.txt


## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?

PROPUESTA PARA PERSONALIZAR: El caso C04 me parece especialmente cercano a una aplicación con operaciones simultáneas. Después de ver que tres ingresos dejaron 1.100 € en vez de 1.300 €, comprobaría si el código primero lee el saldo y luego escribe un valor absoluto. Preferiría una suma atómica en SQL o bloquearía la lectura con FOR UPDATE si hay validaciones intermedias. [Añade aquí una experiencia real tuya, si la has tenido; no afirmes haberla vivido si no es cierto.]
Evidencias: docs/bitacora/lab8/evidencia/casos/20261209T173721Z_C04_validar.txt
