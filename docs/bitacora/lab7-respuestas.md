# Laboratorio 6 · Respuestas · E059 

## Parte B · C01 · Más sesiones no es más rendimiento
1. (C01) ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones
recomiendas y por qué?
LLAMADAS= 1 sesión: 7.6 llamadas/seg, 2 sesiones: 13.8 llamadas/seg, 8 sesiones: 11.9 llamadas/seg
P95= 1 sesión: 143 ms, 2 sesiones: 164 ms, 8 sesiones: 1096 ms
Recomendaría 2 sesiones, debido a que tiene el mayor número de llamadas por segundo y tiene la segunda mejor latencia con 164 ms, subir el número de sesiones bajaría el número de llamadas por segundo y además subiría los milisegundos de latencia, y tener solo 1 sesión supondría tener muchas llamadas por segundo. 

2. (C01) ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?
Domina resmgr:cpu quantum, con un 71.9 % de las muestras, solo el 28.1 % del tiempo muestreado estuvo realmente en la CPU.

3. (C01) Comprueba la ley de Little (N = X · R) con tus tres medidas.
1 Sesión: 7.6 * 0.1288 = 0.978
2 Sesión: 13.8 * 0.1435 = 1.98
8 Sesión: 11.9 * 0.6605 = 7.86
La ley se cumple, el número calculado (N) coincide con el número de sesiones lanzadas (Son números muy próximos).

## Parte C · C03 · Literales y análisis completos
4. (C03) Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus
cifras).
Literales -> Hard parses: 5051, tiempo total: 2990 ms, ms por ficha: 0.598
Variables de enlace -> Hard parses: 28, tiempo total: 190 ms, ms por ficha: 0.038
CURSOR_SHARING = FORCE -> Hard parses: 28, tiempo total: 120 ms, ms por ficha: 0.024
Con literales, la aplicación provocó 5051 hard parses en 5000 fichas y tardó 2990 ms (0,598 ms/ficha), de los cuales 2560 ms fueron análisis. Con variables de enlace bajó a 28 hard parses y 120 ms (0,024 ms/ficha), unas 25 veces más rápido. Con CURSOR_SHARING = FORCE también quedó en 28 hard parses y 190 ms (0,038 ms/ficha), unas 16 veces más rápido que con literales y algo más lento que con bind, pero sin cambiar el código.

5. (C03) ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata
(FORCE_MATCHING_SIGNATURE)?
Force no es la solución porque no corrige el código, es un parche que se aplica a todo, pero aun así, sigue siendo vulnerable a ataques por inyección SQL, está pensado para cuando no se puede tocar el código.
El DBA ve que en los literales cada valor genera un SQL_ID distinto, pero todos comparten la misma FORCE_MATCHING_SIGNATURE, que se calcula ignorando los literales, esto es lo que lo delata.

## Parte C · C04 · El informe que se desborda a TEMP
6. (C04) Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?
LEGADO -> Filas: 1000000, ms: 3160, TEMP_ESCRITOS: 5456, TEMP_LEIDOS: 5456, POLITICA: manual
AUTO_COMPLETO -> Filas: 1000000, ms: 550, TEMP_ESCRITOS: 0, TEMP_LEIDOS: 0, POLITICA: auto
AUTO_TOP100 -> Filas: 100, ms: 80, TEMP_ESCRITOS: 0, TEMP_LEIDOS: 0, POLITICA: auto
Pasa de manual a auto (De 3160 ms a 550), luego pasa al informe de 100 filas y pasa a 80ms. Con política manual escribe y lee 5456 temps.
El disparador de logon lo que hacía era desactivar la gestión automática de la PGA para esa sesión y limitaba cada ordenación a 1 MB aunque la instancia tuviera PGA de sobra, la herramienta de informes lo heredaba sin que nadie lo viera.

7. (C04) ¿Por qué el TOP 100 cabe en memoria y el informe completo no?
El top 100 cabe en memoria porque no pasa de 1MB (Son 100 filas, las 100 mejores), mientras que el informe completo son 1000000, las cuales no caben dentro de ese MB.

## Parte D · C07 · EXPLAIN PLAN frente al plan real
8. (C07) Copia el predicado que delata el problema en el plan real y explica de dónde sale.
El predicado que delata el problema es: 2 - filter(TO_NUMBER("CODIGO_POSTAL")=:B1)
Sale de que código postal es una columna VARCHAR2 y la aplicación envía B1 como número, esto hace que se cree una conversión implícita, que convierte el texto en número con TO_NUMBER y al aplicar una función a la columna ya no se puede usar el índice IX_T6_PED_CP como clave de búsqueda.

9. (C07) Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?
V1 tiene 5255 lecturas por búsqueda y 53,9ms de p95, V2 tiene 95 lecturas por búsqueda y 0.8ms de p95.
EXPLAIN PLAN no lo vio porque no ejecuta la sentencia y no conoce el valor ni el tipo con el que llega la variable, simplemente se limita a comparar texto con texto.

## Parte D · C08 · E-Rows frente a A-Rows
10. (C08) Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por
primera vez?
Línea 4 -> INDEX RANGE SCAN IX_T6_CLI_CIUDAD, E-Rows antes: 50, E-Rows después: 50, A-Rows: 56
Línea 3 -> TABLE ACCESS BY INDEX ROWID BATCHED CLIENTE, E-Rows antes: 3, E-Rows después: 50, A-Rows: 56
Línea 2 -> NESTED LOOPS de cliente a índice de pedidos, E-Rows antes: 30, E-Rows después: 500, A-Rows: 599
Línea 1 -> NESTED LOOPS a pedidos, E-Rows antes: 28, E-Rows después: 496, A-Rows: 599
Se separan por primera vez en la línea 3 porque las E-Rows pasan de 3 a 50.

11. (C08) ¿Por qué el optimizador multiplicaba mal las dos selectividades?
Por la falta de información que se le da, si no tiene ninguna información el optimizador supone que los predicados son independientes y multiplica sus selectividades. Pero estas columnas NO son independientes, como están correlacionadas entonces el resultado da mal.

## Parte E · C12 · Estadísticas obsoletas
12. (C12) Filas según las estadísticas y reales; método de unión y lecturas antes y después.
Según las estadísticas, CARRITO tenía 100 filas y en la realidad tenía 200 100. Antes, el optimizador eligió NESTED LOOPS con 200000 visitas al índice de PEDIDO, 212 222 lecturas lógicas y 154 ms. Después de GATHER_TABLE_STATS, usa HASH JOIN con 5 941 lecturas y unos 90 ms, unas 36 veces menos lecturas

13. (C12) ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?
Porque actúa en una ventana horaria, no por la carga. Su ventana horaria es a las 22:00, 4h. Debe recoger el proceso que carga los datos, justo después del commit y antes de los informes.

## Parte E · C13 · El ciclo de estadísticas con red
14. (C13) Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que
comprueba cada paso.
El ciclo fue: pendientes, PUBLISH = FALSE y recogida con histograma en ESTADO, comprobado con DBA_TAB_STATISTICS frente a DBA_TAB_PENDING_STATS, probar: optimizer_use_pending_statistics = TRUE solo en la sesión y EXPLAIN PLAN en PLAN_TABLE, con 185 277 estimadas frente a 250 000 antes, publicar, PUBLISH_PENDING_STATS y PUBLISH = TRUE, con STALE_STATS = NO en DBA_TAB_STATISTICS,  restaurar, RESTORE_TABLE_STATS a hace 60 s, con el historial en DBA_TAB_STATS_HISTORY y ESTADO de nuevo sin histograma en DBA_TAB_COL_STATISTICS, bloquear, LOCK_TABLE_STATS, con STATTYPE_LOCKED = ALL en DBA_TAB_STATISTICS

15. (C13) ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?
Obtuve el error ORA-20005: object statistics are locked. Es un error cometido a propósito con el fin de proteger la tabla. Si de verdad hace falta se ejecutaría LOCK_TABLE_STATS, se recoge y luego se volvería a bloquear.

## Parte E · C14 · El índice invisible
16. (C14) Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?
Antes: 5261 lecturas lógicas por apertura, después: 118 lecturas lógicas por apertura.
Para usar el índice sin que nadie mas lo viera, lo cree con la clausula INVISIBLE, luego se activo su uso para la sesión de pruebas mediante ALTER SESSION SET optimizer_use_invisible_indexes = TRUE, después lo volví a poner en VISIBLE.

17. (C14) Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?
Sin mantener el índice: 9008KB, índice invisible: 10403KB, índice visible: 10402KB.
Esto demuestra que un índice invisible no es gratuito en escritura, aunque sea invisible Oracle sigue manteniendo su estructura actualizada en tiempo real.

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
18. (C17) SLI y SLO; p95 antes y después; instantáneas AWR que usaste.
El SLI es lo que se mide, la latencia p95 de la búsqueda, y SLO es el objetivo (p95 < 20ms)
Antes -> 398.8 ms, incumple el SLO
Después -> 1 ms, cumple el SLO
Instantáneas AWR de la V1: V1_INI = 20 (18:45:37)
Instantáneas AWR de la V2: V2_FIN = 21 (18:47:39)

19. (C17) ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?
ASH dijo que 0dbx7196jdajy acumula 296 de 341 muestras, 246 ON CPU y 50 resmgr:cpu quantum. Las 44 restantes son de 4hyvggxmf6usw y un log file sync. AWR dijo que 0dbx7196jdajy hizo 2584 ejecuciones, 293.2 s y 5228 lecturas por ejecución y ADDM dijo que el DB time es 337 segundos, 2.74 sesiones activas, y los 2 hallazgos, hallazgo 1: Top SQL statements (90.32%), hallazgo 2: Resource Manager CPU Throttling (26.87%).
Ninguna puede decirte la causa de por qué ese SQL es caro.
El único cambio fue que la web pasó de llamar a app.buscar_cp_v1 de tipo number a app.buscar_cp_v2 de tipo VARCHAR2 para que coincida con la columna.

## Parte F · C18 · SQL Plan Management
20. (C18) PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.
Lunes con histograma -> PLAN_HASH_VALUE: 1767728868, lecturas por ejecución: 210
Martes sin histograma -> PLAN_HASH_VALUE: 2571571058, lecturas por ejecución: 5227
Martes con SPM -> PLAN_HASH_VALUE: 1767728868, lecturas por ejecución: 191, línea base: SQL_PLAN_0a27u7nan424ba00b9863

21. (C18) ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?
Con las estadísticas del martes el optimizador siguió proponiendo el recorrido completo, ese plan quedó en el historial como AUTO-CAPTURE pero no aceptado, así que no se usa mientras no pase la evolución. La tarea de evolución ejecutó los dos planes y los comparó. Tardó 0,264 s y concluyó que el rendimiento del plan nuevo es 0,14462 veces el del plan base, ósea que es mucho peor. Oracle solo acepta un plan nuevo si demuestra ser mejor por lo tanto no es aceptado.
la causa es que la preferencia METHOD_OPT de PEDIDO es FOR ALL COLUMNS SIZE 1, y la recogida nocturna elimina el histograma de ESTADO, habría que corregir la preferencia para conservarlo porque si no se vuelve a quitar automáticamente.

## Parte G · Incidente 1 · INC-605

# «El informe de cestas abandonadas tarda desde la carga de anoche»

**Ticket (Marketing, 08:10):** «El informe de cestas abandonadas tardaba un segundo; hoy tarda bastante más. No hemos cambiado nada.»

**El informe:** `SELECT COUNT(*), SUM(p.importe) FROM t6.cesta k JOIN t6.pedido p ON p.id_pedido = k.id_pedido`
(la herramienta de informes abre su sesión con `optimizer_adaptive_plans = FALSE`).

**Por dónde empezar:** playbook **PB-3 · El plan cambió** y runbook **RB-2 · Estadísticas con red**.
Herramientas: `t6 estad CESTA`, `t6 plan SQL_ID`. Caso que lo prepara: **C12** (y **C13** para lo que encontrarás).

Primero hay que comprobar la razón de por qué tarda más, mi primera sospecha es que hay un número mayor de filas de las que se piensa el optimizador.
Ejecutamos:
SELECT num_rows, last_analyzed, stale_stats, stattype_locked
FROM   dba_tab_statistics
WHERE  owner = 'T6' AND table_name = 'CESTA';
y
SELECT COUNT(*) FROM t6.cesta;
Mi hipótesis es cierta, el optimizador cree que CESTA tiene 100 filas, así que elige NESTED LOOPS por la PK de PEDIDO. Con 209100 filas eso son más de 200 000 visitas al índice y a la tabla por eso ahora tarda mucho más. La tarea auto optimizer stats collection omite las tablas con estadísticas bloqueadas, aunque estén marcadas como obsoletas.
Para arreglar esto primero vamos a desbloquear y recogerlas como pendientes:
EXEC DBMS_STATS.UNLOCK_TABLE_STATS('T6', 'CESTA');
EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'CESTA', 'PUBLISH', 'FALSE');
EXEC DBMS_STATS.GATHER_TABLE_STATS('T6', 'CESTA');
Luego probamos en la sesión:
ALTER SESSION SET optimizer_adaptive_plans = FALSE;
ALTER SESSION SET optimizer_use_pending_statistics = TRUE;
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);
ALTER SESSION SET optimizer_use_pending_statistics = FALSE;
Comprobamos con la sentencia select que sale HASH JOIN y una estimación de CESTA de 209000 filas
Después de comprobarlo publicamos:
EXEC DBMS_STATS.PUBLISH_PENDING_STATS('T6', 'CESTA', no_invalidate => FALSE);
EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'CESTA', 'PUBLISH', 'TRUE');
Comprobamos que esta arreglado con la herramienta incidente INC-605 verificar y sale todo ok.
Para que no vuelva a pasar hay que ver por que estaba la tabla bloqueada, si no hace falta bloquearla se deja como esta, si si hace falta simplemente ponemos force => TRUE

## Parte G · Incidente 2 · INC-606
# «La búsqueda por código postal va lenta y nadie ha desplegado nada»

**Ticket (Atención al cliente, 11:30):** «La pantalla de pedidos por código postal vuelve a ir lenta, como en el INC-604.
Desarrollo jura que sigue en producción la V2.»

**La búsqueda:** `t6.app.buscar_cp_v2(:cp)` (marca `t6_cp_v2` en el SQL). Pruébala con la aplicación:
`ESTUDIANTE` no importa aquí; basta con `caso C17 solucionar` o llamar a `buscar_cp_v2` desde T6_APP.

**Por dónde empezar:** playbook **PB-2 · Una consulta va lenta** y runbook **RB-3 · Índices con red**.
Herramientas: `t6 top 5 gets t6_cp`, `t6 plan SQL_ID`, `t6 indices PEDIDO`. Casos: **C07**, **C14**, **C17**

La primera hipótesis que se me viene a la cabeza es que el índice usado esta invisible, por lo tanto hace el recorrido completo por eso tarda tanto, para comprobar si es verdad usamos:
$ t6 indices PEDIDO
Al ejecutar esto, se confirma mi hipótesis. El índice IX_T6_PED_CP esta invisible, así que vamos a arreglarlo.
ALTER INDEX t6.ix_t6_ped_cp VISIBLE;
Hacemos que el índice sea visible y comprobamos el estatus y la visibilidad.
SELECT index_name, status, visibility
FROM   dba_indexes
WHERE  owner = 'T6' AND index_name = 'IX_T6_PED_CP';
Sale valid y visible, por lo tanto la V2 ya puede usar el índice
Utilizamos la herramienta incidente INC-606 verificar y sale todo ok.
Para prevenir que vuelva a suceder el error simplemente dejamos el índice visible para que V2 pueda seguir utilizándolo, así va más rápido.

## Parte G · Incidente 3 · INC-609
# «Los informes de la aplicación escriben en TEMP y tardan el doble»

**Ticket (Finanzas, 09:20):** «El informe de ventas por cliente tarda el doble. El DBA de noche dice que la PGA está
de sobra (pga_aggregate_target tiene margen) y que no es cosa de la base.»

**El informe (como T6_APP):** `SELECT id_cliente, COUNT(*), SUM(importe) FROM t6.pedido GROUP BY id_cliente ORDER BY 3 DESC`

**Por dónde empezar:** playbook **PB-4 · TEMP y memoria de trabajo**. Herramientas: `t6 memoria`, `t6 sesiones`,
y las vistas de las áreas de trabajo (V$SQL_WORKAREA). Casos: **C04** (el más parecido), **C19**, **C22**.

**Lo que se comprueba al verificar:** que una sesión NUEVA de la aplicación trabaja con la memoria automática y que
el informe ya no se desborda. Escribe en la bitácora por qué subir pga_aggregate_target no lo habría arreglado.

Este incidente dice que el informe tarda el doble, la PGA está de sobra, por lo tanto no falta memoria entonces el problema tiene que estar en otro lado. Lo primero que se me vino a la cabeza fue pensar en la política de la sesión, hay que comprobar si está en manual:
SELECT s.username, e.name, e.value
FROM   v$session s JOIN v$ses_optimizer_env e ON e.sid = s.sid
WHERE  s.username = 'T6_APP'
AND    e.name IN ('workarea_size_policy', 'sort_area_size');
Con esto comprobamos que mi sospecha era cierta, workarea_size_policy esta en manual y además tiene un sort_area_size de 112KB, el cual es bastante pequeño.
Que esté así puede darse porque alguien lo ha puesto así manualmente, o que haya algo que lo ponga al conectarse (Un trigger), vamos a probar a buscar si hay algún trigger que lo ponga:
SELECT owner, trigger_name, status
FROM   dba_triggers
WHERE  triggering_event LIKE '%LOGON%';
Esta consulta confirma mi segunda hipótesis, es un trigger (trg_sesion_aplicacion) el responsable de que esté en manual, por lo tanto vamos a desactivarlo:
ALTER TRIGGER t6.trg_sesion_aplicacion DISABLE;
Una vez hecho esto comprobamos que todo este bien con incidente INC-609 verificar y sale todo en ok.
Para impedir que vuelva a suceder dejamos el trigger desactivado y nos aseguramos de que nadie lo vuelva a activar o que nadie vuelva a poner la política en manual.

## Parte H · Reflexión
22. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.
La que dio más mejora por menos riesgo fue la corrección del tipo de dato en la búsqueda por código postal, cuando la web pasó de llamar a buscar_cp_v1 a buscar_cp_v2
Pasó de p95, de 398.8ms a 1 ms. Lecturas por ejecución, de 5228 a 94. Capacidad con la misma carga, de 2585 a 32 125 búsquedas. Todo esto con un riesgo muy bajo, porque es un único cambio en la forma de llamar al procedimiento y no toca parámetros de la instancia.

PREGUNTAS DE EXAMEN
Pregunta S1, A, se encuentra en la parte B
Pregunta S2, B, se encuentra en la parte F
Pregunta S3, B, se encuentra en la parte C
Pregunta S4, A, se encuentra en la parte D
Pregunta S5, B, se encuentra en la parte D
Pregunta S6, A y B, se encuentra en la parte D
Pregunta S7, B, se encuentra en la parte E
Pregunta S8, B, se encuentra en la parte D
Pregunta S9, A, se encuentra en la parte E
Pregunta S10, A, se encuentra en la parte E
Pregunta S11, A, se encuentra en la parte E
Pregunta S12, A y B, se encuentra en la parte F
Pregunta S13, A, se encuentra en la parte B
Pregunta S14, A, se encuentra en la parte F
Pregunta S15, A, se encuentra en la parte F
Pregunta S16, A, se encuentra en la parte F
Pregunta S17, A, se encuentra en la parte F
Pregunta S18, A, se encuentra en la parte F
Pregunta S19, A y B, se encuentra en la parte E
Pregunta S20, A, se encuentra en la parte F

