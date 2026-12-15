# Laboratorio 8 · Respuestas · E059

## Parte B · C01 · La sesión bloqueadora
1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?
El que bloqueaba era el SID 216, SERIAL#61272, acción pantalla-ana. Estaba en STATUS:INACTIVE y llevaba 61 segundos inactivo. Habían 3 sesiones esperando: transferencia-1 (SID 47), transferencia-2 (SID 70), transferencia-3 (SID 58), el evento era enq: TX - row lock contention.

2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?
Porque el nivel de aislamiento controla los datos que ven las lecturas, aquí hay un conflicto de escrituras entonces no sirve de nada, y reiniciar la base no solo acabaría la sesión de Ana, sino que todas las demás también.
Es un parámetro de 26ai en minutos que termina automáticamente una sesión inactiva que está bloqueando a otras cuando supera ese tiempo. Puse ALTER SYSTEM SET max_idle_blocker_time = 5, por lo tanto son 5 minutos.

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.
Resource Name                             process session holds waits serial  process session holds waits serial
TX-0009001F-00000357-CE1992F3-00000000        106      69     X         6839     107     227           X  53268
TX-00060007-0000030B-CE1992F3-00000000        107     227     X        53268     106      69           X   6839
En la fila 1, sesión 69 tiene holds X, es la transacción que ya ha modificado una fila y sesión 227 pide waits X, quiere actualizar la fila que tiene la 69.
En la fila 2, pasa al revés, la sesión 277 tiene ese otro recurso, la sesión 69 pide ese recurso.

2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?
Oracle deshizo exactamente la sentencia de la víctima, ósea el segundo UPDATE. Lo dice observar, "deshace solo su SENTENCIA".
El orden fijo lo evita porque un interbloqueo exige que dos sesiones bloqueen los mismos recursos en orden contrario. Las sesiones piden siempre primero la 201 y luego la 202, la que llegue segunda se queda esperando la 201 sin tener nada que la primera necesite, así que no hay ciclo, simplemente espera a que la primera haga COMMIT.

## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?
Tenia de evento: enq: TX - row lock contention. Es la sesión bajas, bloqueada por la sesión cafetería, y tenía de petición S(4) sobre un TX.
ROW_WAIT_OBJ# apuntaba a su tabla hija MOVIMIENTO.

2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?
Antes del índice llevaba 13 segundos esperando y seguía bloquedo, después del índice el DELETE terminó al instante, Elapsed: 00:00:00.00
Se crea el índice ONLINE porque así no impide el DML sobre la tabla mientras se construye, sin ONLINE la creación del índice bloquearía las modificaciones de MOVIMIENTO mientras este se construye.

## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.
Esperado: 1300, obtenido: 1200, faltan 100 y no da ningún error.
tiempo  I1                    I2                    I3                   saldo en BD
0,8 s   LEE 1000                                                         1000
1,5 s                         LEE 1000  (I1 aún                          1000
                              no ha confirmado)
1,9 s   ESCRIBE 1000+100                                                 1100
        COMMIT
2,2 s                                               LEE 1100             1100
2,6 s                         ESCRIBE 1000+100                           1100  <-
                              COMMIT                                           (se pierde 1 ingreso)
3,2 s                                               ESCRIBE 1100+100     1200
                                                    COMMIT

2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.
SELECT ... FOR UPDATE es pesimista, permite hacer comprobaciones con el valor leido pero tarda 4s en vez de más o menos 1s.
UPDATE atómico es la más simple y rápida, no hay lectura previa y el bloqueo dura lo que una sentencia, aunque no sirve si necesitas decidir con el valor leído antes de escribir
El control optimista no bloquea mientras el usuario o el proceso piensa aunque hace falta una columna version y cambiar el código, el UPDATE lleva WHERE version = :v_leida. Si afecta a 0 filas, alguien cambió la fila y hay que reintentarlo.

## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?
Cuando falló el ALTER TABLE, la tabla tenía la sesión 235, MODULE/ACTION: L8-C09 / cobros y modo RX(3).
DDL_LOCK_TIMEOUT valía 0, que es el valor por defecto, eso significa que el DDL no espera.

2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?
El segundo cobrador cogió 4 filas, los pagos 3, 4, 5 y 6, se saltó el 1 y el 2. Esperó 00:00:05.22, no espera 60 segundos porque es el máximo que va a esperar y no la cifra exacta. NOWAIT no espera, falla al instante con ORA-00054, WAIT n espera n segundos, si no se libera falla, y SKIP LOCKED no espera ni falla, se salta las filas bloqueadas.

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?
501 -> Inicial: 1000, tras l8_pagar original: 1000, tras l8_pagar con savepoint: 900
502 -> Inicial: 1000, tras l8_pagar original: 1000, tras l8_pagar con savepoint: 1100
503 -> Inicial: 0, tras l8_pagar original: 0, tras l8_pagar con savepoint: 0
Deshace los cambios hechos hasta el SAVEPOINT, deja intactos los cambios anteriores al SAVEPOINT. La transacción sigue abierta porque es un ROLLBACK parcial, si fuese un ROLLBACK completo si la cerraría.

2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?
S2 siguió esperando porque S1 hizo un UPDATE sobre la fila 502 y S2 intentó hacer lo mismo en la misma fila, así que quedó en espera.
S3 sí la obtuvo debido a que se hizo un ROLLBACK TO, entonces ya no había bloqueo sobre esa fila.
Tiene un modo RX (Row Exclusive, 3), SHARE es incompatible con RX, impediría que otros modifiquen filas mientras se mantiene, y viceversa. ROW SHARE es compatible con RX, solo declara intención de bloquear filas con SELECT FOR UPDATE y no impide a otros modificarlas.


## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?
READ COMMITED: 500
SERIALIZABLE: 0
READ ONLY: 0
Cambia porque con READ COMMITED es por sentencia, cada SELECT es consistente consigo mismo, pero la segunda suma empieza después del COMMIT de 500 y lo incluye, con SERIALIZABLE O READ ONLY es por transacción, todas las consultas ven los datos como estaban al empezar y Oracle lee del undo los valores antiguos de lo que cambió después.

2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?
El UPDATE dio el error ORA-01456: may not perform insert, delete, update operation inside a READ ONLY transaction. Cuanto más dura la transacción de solo lectura, más cambios se acumulan en la tabla desde que empezó, y más undo hay que leer para reconstruir los valores antiguos.

## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?
Tamaño: 10MB, AUTOEXTENSIBLE: NO, UNDO_RETENTION: 900 segundos, en mi log no pone que falle.
SSOLDERRCNT es 0, no registró ningún ORA-01555 y MAXQUERYLEN es 0, no aparece registrada ninguna consulta larga.

2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?
El que sufre el error es el lector y el que lo provoca son los escritores. 
RETENTION GUARANTEE no es gratis porque UNDO_RETENTION es solo un objetivo y Oracle puede sobrescribir undo sin caducar si necesita espacio, y eso sacrifica al lector.

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.
La carga necesitaba 5651 bloques de undo y 44,1 MB, cuando falló el undo tenía 10 MB sin AUTOEXTEND

2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?
Si partes la carga en lotes con COMMIT, cada lote es una transacción independiente. Si el lote 120 falla, los 119 anteriores ya están confirmados y no se pueden deshacer.

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.
Cuenta 1 = 1111 y Cuenta 2 = 1000, Cuenta 1 sobrevive al hacer commit, se guarda el redo en el redo log por eso consigue sobrevivir. Cuenta 2 no sobrevive porque su cambio estaba en la caché pero sin commit.
Crash Recovery excluding pdb 2 which was cleanly closed.
Started redo application at
Completed redo application of 2.14MB
Completed crash recovery at

2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?
El roll forward reaplica el redo en línea desde el ultimo checkpoint, rehace todo. El rollback deshace las transacciones que quedaron sin confirmar mediante undo.
No hubo que restaurar nada porque no se perdió ningún fichero, el redo estaba en línea y lo único que murió fue la instancia.

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?
SCN anotado: 17548626, 20 filas antes del borrado, después del borrado hay 0, después de recuperarlas con AS OF SCN hay 20.
Mientras el undo siguiera disponible, con UNDO_RETENTION = 900, se podría recuperar antes de unos 15 minutos desde el borrado.

2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?
Redo generado con TEMP_UNDO_ENABLED = FALSE -> 124748 bytes
Redo generado con TEMP_UNDO_ENABLED = TRUE -> 280 bytes
Los 10 segmentos del undo antiguo tenían estado OFFLINE, y los 10 del nuevo tenían estado ONLINE.

## Parte D · Incidente 1 · INC-801
- **Síntoma (con números):**
3 transferencias de +5 € esperando sobre la cuenta 109, sin error.
t8 bloqueos: 3 sesiones (SID 177, 208, 210)

- **Pasos del PB-8 seguidos (herramientas y vistas):**
Bloque A. t8 bloqueos: raíz = SID 62, serial 25501, módulo INC-801,
acción pantalla, STATUS INACTIVE, SEG_ESTADO 1012 s, evento SQL*Net message from client.
Decisión: abandonada (inactiva 17 min, esperando al cliente, bloqueando a 3 sesiones).

- **Causa raíz:**
Una transacción abierta y abandonada (pantalla de ajustes de la cuenta 109 sin COMMIT)
retiene el bloqueo de fila de la cuenta 109

- **Arreglo aplicado (órdenes exactas) y por qué ese:**
t8 matar 62
ALTER SYSTEM SET max_idle_blocker_time = 5; (Para la prevención)

Es para matar el proceso que bloquea la fila de la cuenta 109

- **Verificación (archivo de evidencia con todo OK):**
docs/bitacora/lab8/evidencia/incidentes/20261215T171251Z_INC-801_verificar.txt

- **Prevención (qué evitaría que se repita) y qué precio aceptas:**
5 minutos como límite para terminar solo a una sesión inactiva que esté bloqueando a otras. El precio es que se deshace el trabajo sin
confirmar de esa sesión en ese tiempo.

## Parte D · Incidente 2 · INC-804
- **Síntoma (con números):**
El informe de cierre falla tras 1 fila a los 23,6 s con ORA-01555: snapshot too old. Los informes duran hasta 39 min o 2340 s, pero UNDO_RETENTION es 300 s y el tablespace UNDO_L8 tiene solo 10 MB

- **Pasos del PB-8 seguidos (herramientas y vistas):**
Ejecución de t8 undo y t8 parametros para inspeccionar V$PARAMETER

- **Causa raíz:**
Se redujo UNDO_RETENTION a 300 s y dejó el tablespace UNDO_L8 fijado a 10 MB sin AUTOEXTEND. Al ejecutarse lotes de escritura de 5961 bloques, los 10 MB se saturan y Oracle sobrescribe extents UNEXPIRED  antes de que el informe de 39 minutos pueda reconstruir su lectura consistente.

- **Arreglo aplicado (órdenes exactas) y por qué ese:**
t8 undo
t8 parametros
SELECT tablespace_name, file_name, autoextensible
FROM dba_data_files
WHERE tablespace_name = 'UNDO_L8'; #Esto es para ver la ruta del datafile UNDO_L8 = /opt/oracle/product/26ai/dbhomeFree/dbs/undo_l8_01.dbf
ALTER DATABASE DATAFILE '/opt/oracle/product/26ai/dbhomeFree/dbs/undo_l8_01.dbf' AUTOEXTEND ON NEXT 50M MAXSIZE 2G
ALTER SYSTEM SET UNDO_RETENTION = 2700 SCOPE=BOTH;
UNDO_RETENTION = 2700 cubre con margen los 2340 s (39 min) del informe y activar AUTOEXTEND en UNDO_L8 evita que la retención sea orientativa por falta de espacio, permitiendo crecer bajo carga de escritura sin pisar el undo de los lectores.

- **Verificación (archivo de evidencia con todo OK):**
docs/bitacora/lab8/evidencia/incidentes/20261215T173902Z_INC-804_verificar.txt

- **Prevención (qué evitaría que se repita) y qué precio aceptas:**
Mantener AUTOEXTEND ON con un MAXSIZE controlado y auditar cambios de parámetros, el precio que acepto es que habrá un mayor consumo de espacio en disco para el datafile de UNDO_L8, porque conserva más tiempo imágenes anteriores.

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?
No he llegado a ver ningún caso en la vida real porque no he hecho prácticas ni he manejado ninguna base de datos de ninguna aplicación.
