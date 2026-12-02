# Laboratorio 6 · Respuestas · E059 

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

6. (C04) Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?
LEGADO -> Filas: 1000000, ms: 3160, TEMP_ESCRITOS: 5456, TEMP_LEIDOS: 5456, POLITICA: manual
AUTO_COMPLETO -> Filas: 1000000, ms: 550, TEMP_ESCRITOS: 0, TEMP_LEIDOS: 0, POLITICA: auto
AUTO_TOP100 -> Filas: 100, ms: 80, TEMP_ESCRITOS: 0, TEMP_LEIDOS: 0, POLITICA: auto
Pasa de manual a auto (De 3160 ms a 550), luego pasa al informe de 100 filas y pasa a 80ms. Con política manual escribe y lee 5456 temps.
El disparador de logon lo que hacía era desactivar la gestión automática de la PGA para esa sesión y limitaba cada ordenación a 1 MB aunque la instancia tuviera PGA de sobra, la herramienta de informes lo heredaba sin que nadie lo viera.

7. (C04) ¿Por qué el TOP 100 cabe en memoria y el informe completo no?
El top 100 cabe en memoria porque no pasa de 1MB (Son 100 filas, las 100 mejores), mientras que el informe completo son 1000000, las cuales no caben dentro de ese MB.

8. (C07) Copia el predicado que delata el problema en el plan real y explica de dónde sale.
El predicado que delata el problema es: 2 - filter(TO_NUMBER("CODIGO_POSTAL")=:B1)
Sale de que código postal es una columna VARCHAR2 y la aplicación envía B1 como número, esto hace que se cree una conversión implícita, que convierte el texto en número con TO_NUMBER y al aplicar una función a la columna ya no se puede usar el índice IX_T6_PED_CP como clave de búsqueda.

9. (C07) Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?
V1 tiene 5255 lecturas por búsqueda y 53,9ms de p95, V2 tiene 95 lecturas por búsqueda y 0.8ms de p95.
EXPLAIN PLAN no lo vio porque no ejecuta la sentencia y no conoce el valor ni el tipo con el que llega la variable, simplemente se limita a comparar texto con texto.

10. (C08) Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por
primera vez?
Línea 4 -> INDEX RANGE SCAN IX_T6_CLI_CIUDAD, E-Rows antes: 50, E-Rows después: 50, A-Rows: 56
Línea 3 -> TABLE ACCESS BY INDEX ROWID BATCHED CLIENTE, E-Rows antes: 3, E-Rows después: 50, A-Rows: 56
Línea 2 -> NESTED LOOPS de cliente a índice de pedidos, E-Rows antes: 30, E-Rows después: 500, A-Rows: 599
Línea 1 -> NESTED LOOPS a pedidos, E-Rows antes: 28, E-Rows después: 496, A-Rows: 599
Se separan por primera vez en la línea 3 porque las E-Rows pasan de 3 a 50.

11. (C08) ¿Por qué el optimizador multiplicaba mal las dos selectividades?
Por la falta de información que se le da, si no tiene ninguna información el optimizador supone que los predicados son independientes y multiplica sus selectividades. Pero estas columnas NO son independientes, como están correlacionadas entonces el resultado da mal.

12. (C12) Filas según las estadísticas y reales; método de unión y lecturas antes y después.
Según las estadísticas, CARRITO tenía 100 filas y en la realidad tenía 200 100. Antes, el optimizador eligió NESTED LOOPS con 200000 visitas al índice de PEDIDO, 212 222 lecturas lógicas y 154 ms. Después de GATHER_TABLE_STATS, usa HASH JOIN con 5 941 lecturas y unos 90 ms, unas 36 veces menos lecturas

13. (C12) ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?
Porque actúa en una ventana horaria, no por la carga. Su ventana horaria es a las 22:00, 4h. Debe recoger el proceso que carga los datos, justo después del commit y antes de los informes.

14. (C13) Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que
comprueba cada paso.
El ciclo fue: pendientes, PUBLISH = FALSE y recogida con histograma en ESTADO, comprobado con DBA_TAB_STATISTICS frente a DBA_TAB_PENDING_STATS, probar: optimizer_use_pending_statistics = TRUE solo en la sesión y EXPLAIN PLAN en PLAN_TABLE, con 185 277 estimadas frente a 250 000 antes, publicar, PUBLISH_PENDING_STATS y PUBLISH = TRUE, con STALE_STATS = NO en DBA_TAB_STATISTICS,  restaurar, RESTORE_TABLE_STATS a hace 60 s, con el historial en DBA_TAB_STATS_HISTORY y ESTADO de nuevo sin histograma en DBA_TAB_COL_STATISTICS, bloquear, LOCK_TABLE_STATS, con STATTYPE_LOCKED = ALL en DBA_TAB_STATISTICS

15. (C13) ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?
Obtuve el error ORA-20005: object statistics are locked. Es un error cometido a propósito con el fin de proteger la tabla. Si de verdad hace falta se ejecutaría LOCK_TABLE_STATS, se recoge y luego se volvería a bloquear.

16. (C14) Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?
Antes: 5261 lecturas lógicas por apertura, después: 118 lecturas lógicas por apertura.
Para usar el índice sin que nadie mas lo viera, lo cree con la clausula INVISIBLE, luego se activo su uso para la sesión de pruebas mediante ALTER SESSION SET optimizer_use_invisible_indexes = TRUE, después lo volví a poner en VISIBLE.

17. (C14) Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?
Sin mantener el índice: 9008KB, índice invisible: 10403KB, índice visible: 10402KB.
Esto demuestra que un índice invisible no es gratuito en escritura, aunque sea invisible Oracle sigue manteniendo su estructura actualizada en tiempo real.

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

20. (C18) PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.
Lunes con histograma -> PLAN_HASH_VALUE: 1767728868, lecturas por ejecución: 210
Martes sin histograma -> PLAN_HASH_VALUE: 2571571058, lecturas por ejecución: 5227
Martes con SPM -> PLAN_HASH_VALUE: 1767728868, lecturas por ejecución: 191, línea base: SQL_PLAN_0a27u7nan424ba00b9863

21. (C18) ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?
Con las estadísticas del martes el optimizador siguió proponiendo el recorrido completo, ese plan quedó en el historial como AUTO-CAPTURE pero no aceptado, así que no se usa mientras no pase la evolución. La tarea de evolución ejecutó los dos planes y los comparó. Tardó 0,264 s y concluyó que el rendimiento del plan nuevo es 0,14462 veces el del plan base, ósea que es mucho peor. Oracle solo acepta un plan nuevo si demuestra ser mejor por lo tanto no es aceptado.
la causa es que la preferencia METHOD_OPT de PEDIDO es FOR ALL COLUMNS SIZE 1, y la recogida nocturna elimina el histograma de ESTADO, habría que corregir la preferencia para conservarlo porque si no se vuelve a quitar automáticamente.


