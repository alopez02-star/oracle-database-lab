# Laboratorio 8 · Respuestas · E041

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

   Bloqueaba la sesión 228 (SERIAL# 14552, ACTION `pantalla-ana`), en estado INACTIVE desde hacía 16 s (LAST_CALL_ET), y su última sentencia era el UPDATE de la cuenta 1 con saldo - 10. Esperaban tres sesiones (59, 214 y 227, las transferencias 3, 2 y 1) en `enq: TX - row lock contention`, con BLOCKING_SESSION = 228. En V$LOCK la 228 tenía el TX en X(6) con BLOCK = 1 y las otras tres lo pedían con REQUEST = X(6); la fila era la cuenta 1 (Ana). El árbol de `t8 bloqueos` que lancé justo después mostraba lo mismo: la raíz 228,14552 y debajo las tres. Evidencia: `docs/bitacora/lab8/evidencia/casos/20261207T150719Z_C01_diagnosticar.txt`.

2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?

   El aislamiento solo cambia qué foto ven las lecturas; para escribir una fila que otra transacción tiene en X hay que esperar con cualquier nivel. Reiniciar haría lo mismo que el KILL (deshacer la transacción de Ana) pero tirando a todos los usuarios, y la causa seguiría ahí: una transacción abierta mientras el usuario está fuera. Corté solo la 228 con `ALTER SYSTEM KILL SESSION '228,14552' IMMEDIATE`; las transferencias confirmaron y el saldo quedó en 1015, sin el -10 de Ana. Después puse MAX_IDLE_BLOCKER_TIME = 5: en 26ai una sesión INACTIVE que bloquea a otras más de 5 minutos se termina sola. Evidencias: `docs/bitacora/lab8/evidencia/casos/20261207T150732Z_C01_solucionar.txt` y `20261207T150733Z_C01_validar.txt`.

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.

   ```
   TX-00020015-000002A2-C5DD02C4-00000000   81  223  X   7294   85  213     X  4755
   TX-00090014-0000028A-C5DD02C4-00000000   85  213  X   4755   81  223     X  7294
   ```
   La sesión 223 tenía en X la transacción 00020015 (la fila que había actualizado primero) y esperaba en X la 00090014; la 213 tenía la 00090014 y esperaba la 00020015. Cada una tenía lo que pedía la otra: L1 había bloqueado la 201 y pedía la 202, y L2 al revés. Es un ciclo y Oracle lo rompió con ORA-00060 en L1. Evidencia: `docs/bitacora/lab8/evidencia/casos/20261207T150752Z_C02_diagnosticar.txt` (traza `FREE_ora_3197.trc`).

2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?

   Oracle deshizo solo la sentencia de L1 que estaba esperando (el segundo UPDATE, línea 5 de L8_TRANSFERIR); su transacción siguió abierta y fue el manejador del lote el que hizo ROLLBACK. Por eso quedaron 1020 / 980, con la suma en 2000 pero sin la transferencia de L1. Con el procedimiento corregido las dos sesiones bloquean primero las dos filas con `ORDER BY id_cuenta FOR UPDATE`: las dos empiezan por la 201, así que la segunda espera sin tener nada y no se forma el ciclo. En validar hubo 0 ORA-00060 y los saldos quedaron 1010 / 990 (L1 a las 15:08:00 y L2 a las 15:08:02, esperando a la primera). Evidencias: `20261207T150751Z_C02_entender.txt`, `20261207T150802Z_C02_validar.txt` y `20261207T150803Z_C02_observar.txt`.

## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?

   El DELETE (sesión 213, `bajas`) esperaba en `enq: TX - row lock contention` a la sesión 223 (`cafeteria`, INACTIVE), con REQUEST = S(4) sobre el TX de la cafetería. ROW_WAIT_OBJ# apuntaba a MOVIMIENTO, la tabla hija, donde la baja no toca ninguna fila: la cuenta 10003 tenía 0 movimientos. La cafetería tenía MOVIMIENTO en RX(3) por su INSERT de la cuenta 55, y la consulta de FK dio FK_MOV_CUENTA (ID_CUENTA) sin índice. Evidencias: `docs/bitacora/lab8/evidencia/casos/20261207T150816Z_C03_entender.txt` y `20261207T150819Z_C03_diagnosticar.txt`.

2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?

   Antes el DELETE no terminaba: en entender llevaba 4 s esperando y solo acabó cuando solucionar cortó las sesiones. Después del índice, el mismo DELETE con el INSERT aún abierto tardó 00:00:00.00 y no quedó nadie esperando. El CREATE INDEX ... ONLINE tardó 0,80 s. Lo creé ONLINE porque MOVIMIENTO recibe inserts todo el rato y ONLINE no bloquea el DML mientras se construye; sin ONLINE la cafetería y el resto se quedarían esperando al índice. Evidencias: `20261207T150826Z_C03_solucionar.txt` y `20261207T150834Z_C03_validar.txt`.

## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.

   Esperaba 1300 y obtuve 1100, sin errores y con 0 sesiones esperando en `enq: TX`.
   ```
   0,4 s  I1 lee 1000
   0,9 s  I2 lee 1000          (I1 aún no ha confirmado)
   1,4 s  I1 escribe 1100, COMMIT;  I3 lee 1000
   1,9 s  I2 escribe 1100, COMMIT   (pisa a I1)
   2,4 s  I3 escribe 1100, COMMIT   (pisa a I2)
   ```
   Las tres leyeron 1000 sin bloquear y escribieron un valor absoluto (v_saldo + 100). ORA_ROWSCN 3191438 marca el último cambio que «ganó». Evidencias: `docs/bitacora/lab8/evidencia/casos/20261207T150844Z_C04_entender.txt` y `20261207T150845Z_C04_diagnosticar.txt`.

2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.

   Con SELECT ... FOR UPDATE (el que aplicó solucionar) gano que la lectura ya bloquea la fila y el siguiente lee el valor nuevo; pierdo tiempo, porque se serializan: los tres ingresos tardaron unos 3 s y el saldo quedó en 1300. El UPDATE atómico `saldo = saldo + x` es el más simple y rápido, pero solo sirve si no tengo que decidir nada con el valor leído (por ejemplo, rechazar si no hay saldo). El optimista con columna de versión no bloquea mientras se piensa, pero si alguien cambió la fila el UPDATE afecta a 0 filas y la aplicación tiene que reintentar. Evidencias: `20261207T150851Z_C04_validar.txt` y `20261207T150852Z_C04_observar.txt`.

## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?

   PAGO_PENDIENTE la tenía la sesión 224, MODULE `L8-C09` y ACTION `cobros`, en estado INACTIVE desde hacía 5 s y con LOCKED_MODE RX(3), por el SELECT ... FOR UPDATE de los pagos 1 y 2. DDL_LOCK_TIMEOUT valía 0, así que el ALTER TABLE falló al instante con ORA-00054 (TM), igual que el SELECT con NOWAIT (TX, con ORA-40097 y el XID 1.7.578). Evidencias: `docs/bitacora/lab8/evidencia/casos/20261207T150903Z_C09_entender.txt` y `20261207T150904Z_C09_diagnosticar.txt`.

2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?

   El segundo cobrador cogió los pagos 3, 4, 5 y 6 (importes 30 a 60) y se saltó el 1 y el 2. El ALTER TABLE con DDL_LOCK_TIMEOUT = 60 esperó 5,09 s, hasta que terminó el cobro, y la columna quedó en VARCHAR2(12). NOWAIT falla al momento si la fila está bloqueada; WAIT n espera como mucho n segundos y luego falla con ORA-00054; SKIP LOCKED no espera ni falla, devuelve solo las filas libres, que es lo que quiere una cola de trabajo. Evidencias: `20261207T150912Z_C09_solucionar.txt` y `20261207T150913Z_C09_validar.txt`.

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?

   Antes del arreglo el pago falló con ORA-02290 (CK_SALDO_NO_NEGATIVO) y los saldos se quedaron en 1000 / 1000 / 0. Después quedaron 900 / 1100 / 0, con 1 comisión pendiente (id_pago 7, 2 € de la 503). ROLLBACK TO SAVEPOINT deshace solo lo posterior al savepoint (la comisión) y deja el pago. La transacción sigue abierta porque ROLLBACK TO no la termina: en diagnosticar, tras el ROLLBACK TO, la 501 estaba en 900, la 502 en 1000 y la transacción 6.11.612 seguía activa hasta el COMMIT o el ROLLBACK. Evidencias: `docs/bitacora/lab8/evidencia/casos/20261207T150629Z_C13_entender.txt`, `20261207T150644Z_C13_diagnosticar.txt` y `20261207T150651Z_C13_validar.txt`.

2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?

   S2 (sesión 228) se puso en cola sobre la transacción de S1 (227), no sobre la fila. El ROLLBACK TO soltó el bloqueo de la 502, pero la transacción de S1 seguía viva, así que en el segundo 6,7 S2 seguía en `enq: TX` con bloqueador 227 y solo avanzó cuando S1 hizo ROLLBACK en el 10,8. S3 llegó después, sin estar en cola, y tomó la 502 con FOR UPDATE NOWAIT en el segundo 7,0. El UPDATE dejaba CUENTA en RX(3). SHARE (4) no es compatible con RX, así que con NOWAIT dio ORA-00054; ROW SHARE (2) sí convive con RX y devolvió «Table(s) Locked». Evidencia: `20261207T150644Z_C13_diagnosticar.txt`.

## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?

   Con READ COMMITTED salió DIFERENCIA=500, y con SERIALIZABLE y con READ ONLY, DIFERENCIA=0. En READ COMMITTED cada SELECT ve lo confirmado cuando empieza esa sentencia, y entre la primera suma y la segunda se confirmó el ingreso de 500 € en la cuenta 1. Con SERIALIZABLE o READ ONLY toda la transacción ve la foto de su inicio, y el undo reconstruye los bloques que cambiaron después. El ingreso se confirmó igual (cuenta 1 = 1500) y nadie esperó. Evidencias: `docs/bitacora/lab8/evidencia/casos/20261207T150923Z_C14_entender.txt`, `20261207T150928Z_C14_diagnosticar.txt` y `20261207T150933Z_C14_validar.txt`.

2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?

   El UPDATE dio ORA-01456 (no se puede insertar, borrar ni actualizar dentro de una transacción READ ONLY). El precio de alargarla es que, para mantener su foto, necesita el undo de todo lo que los demás confirmen desde que empezó. Aquí UNDO_RETENTION era 900 s sobre UNDOTBS1: si el informe durara más, o el undo fuera pequeño, ese undo se reutilizaría y el informe fallaría con ORA-01555 (como en C05). Por eso el informe hace COMMIT al terminar. Evidencias: `20261207T150928Z_C14_diagnosticar.txt` y `20261207T150929Z_C14_solucionar.txt`.

## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?

   La PDB usaba UNDO_L8 con 10 MB, AUTOEXTENSIBLE = NO (MAX_MB 0), y UNDO_RETENTION = 900 s. El informe falló a los 20,12 s con ORA-01555 sobre el segmento 13 (`_SYSSMU13_1688268493$`), después de leer 1 fila; los lotes habían terminado en 0,83 s. En V$UNDOSTAT, la franja de 15:09 a 15:11 tenía UNDOBLKS 6166, SSOLDERRCNT = 1 (el ORA-01555 del informe) y NOSPACEERRCNT = 0. MAXQUERYLEN marcaba 0, así que esa franja no recogió los 20 s del informe; el error sí quedó contado, y también en el alert log a las 15:11:40. El undo estaba casi entero UNEXPIRED (9 MB). Evidencias: `docs/bitacora/lab8/evidencia/casos/20261207T151140Z_C05_entender.txt` y `20261207T151141Z_C05_diagnosticar.txt`.

2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?

   Lo sufre el lector, el informe, que necesita el undo para reconstruir MOVIMIENTO tal como estaba al abrir el cursor. Lo provocan los lotes, que modifican la tabla y confirman cada 1000 filas: al confirmar, su undo puede reutilizarse, y en 10 MB fijos se reutilizó enseguida. En observar, la franja de las 15:09 tenía TUNED_UNDORETENTION = 13 s, muy lejos de los 900 s pedidos. Lo arreglé con 200 MB autoextensibles y UNDO_RETENTION = 1800, y el informe leyó 200000 filas sin error. RETENTION GUARANTEE no es gratis porque el undo UNEXPIRED no se puede reutilizar nunca, y si no hay sitio el que falla es el que escribe, con ORA-30036 (C06). Evidencias: `20261207T151147Z_C05_solucionar.txt`, `20261207T151209Z_C05_validar.txt` y `20261207T151211Z_C05_observar.txt`.

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.

   La carga (UPDATE de las 200000 filas de MOVIMIENTO en una transacción) necesitaba 5651 bloques de undo, 44,1 MB según USED_UBLK de V$TRANSACTION. Cuando falló, el undo era UNDO_L8 con 10 MB fijos (AUTOEXTENSIBLE = NO), con 8,4 MB UNEXPIRED y 0,6 MB EXPIRED, y retención NOGUARANTEE. Falló a los 0,59 s con ORA-30036 (unable to extend segment by 8) y V$UNDOSTAT lo contó en NOSPACEERRCNT = 1. La carga necesitaba más de cuatro veces el undo disponible. Evidencias: `docs/bitacora/lab8/evidencia/casos/20261207T151218Z_C06_entender.txt`, `20261207T151219Z_C06_diagnosticar.txt` y `20261207T151223Z_C06_validar.txt`.

2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?

   Perdería la atomicidad de la carga: si fallara a mitad, quedarían unas filas cambiadas y otras no, y el ROLLBACK ya no podría deshacer lo confirmado. Además pasaría el problema a los lectores, porque el undo de cada lote confirmado se puede reutilizar y una consulta larga sobre MOVIMIENTO podría dar ORA-01555 (como en C05). Lo aceptaría solo si la carga se puede reanudar sin repetir trabajo (por ejemplo, guardando el último lote confirmado) y si nadie necesita ver la tabla «todo o nada» mientras se carga. Aquí preferí dar espacio al undo: 200 MB autoextensibles. Evidencias: `20261207T151221Z_C06_solucionar.txt` y `20261207T151225Z_C06_observar.txt`.

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.

   Tras la caída, la cuenta 1 tenía 1111 y la cuenta 2 tenía 1000. La 1 sobrevive porque su cambio estaba confirmado: en el COMMIT, LGWR escribió su redo en disco. La 2 vuelve a 1000 porque su 2222 no estaba confirmado y la recuperación lo deshizo con el undo. Líneas del alert log:
   ```
   Shutting down Oracle instance (abort) (OS id: 6149).
   Instance terminated by USER, PID = 6149
   15:12:44 Started redo application at
   15:12:44 Completed redo application of 53.58MB
   15:12:45 Completed crash recovery at
   ```
   Evidencias: `docs/bitacora/lab8/evidencia/casos/20261207T151238Z_C12_diagnosticar.txt`, `20261207T151248Z_C12_solucionar.txt` y `20261207T151250Z_C12_validar.txt`.

2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?

   El roll forward aplica los 53,58 MB de redo en línea desde el último checkpoint y rehace todo, también lo no confirmado, así que en ese momento la cuenta 2 vuelve a tener 2222. Después la base se abre y el rollback usa el undo para deshacer las transacciones que no llegaron a confirmar (SMON y las sesiones que tropiezan con esas filas), y la cuenta 2 vuelve a 1000. No hubo que restaurar porque no se perdió ningún fichero: solo murió la instancia (memoria y procesos) y bastó con STARTUP. En observar, ESTIMATED_MTTR era de 18 s con FAST_START_MTTR_TARGET = 0. Evidencias: `20261207T151248Z_C12_solucionar.txt` y `20261207T151251Z_C12_observar.txt`.

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?

   El SCN anotado fue 4196439, con 20 movimientos de la cuenta 77. Después del DELETE confirmado había 0, y con `AS OF SCN 4196439` la consulta veía las 20. El INSERT ... SELECT ... AS OF SCN las devolvió («20 rows created») y validar contó 20. Habría podido recuperarlas mientras el undo de ese DELETE siguiera en UNDOTBS1: UNDO_RETENTION era 900 s sin GUARANTEE, así que unos 15 minutos desde las 15:13 como objetivo, y menos si otra transacción hubiera necesitado ese espacio. Pasado ese punto, ORA-01555. Evidencias: `docs/bitacora/lab8/evidencia/casos/20261207T151258Z_C15_provocar.txt`, `20261207T151303Z_C15_diagnosticar.txt`, `20261207T151307Z_C15_solucionar.txt` y `20261207T151309Z_C15_validar.txt`.

2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?

   El INSERT de 20000 filas en la tabla temporal generó 124776 bytes de redo con TEMP_UNDO_ENABLED = FALSE y 280 bytes con TRUE, porque con TRUE el undo de la tabla temporal va a TEMP y no necesita redo. Al poner UNDO_TABLESPACE = UNDO_L8B, los 10 segmentos de UNDOTBS1 pasaron a OFFLINE y los 10 de UNDO_L8B a ONLINE. El viejo pasó directamente a OFFLINE y no a PENDING OFFLINE porque no tenía transacciones activas; solo hay un undo activo por PDB. Evidencia: `20261207T151303Z_C15_diagnosticar.txt`.

## Parte D · Incidente 1 · INC-806
- **Síntoma (con números):** tres ingresos simultáneos de 100 € sobre 1000 en la cuenta 441 dejaron el saldo en 1100 en lugar de 1300, sin ningún error ni espera. La primera verificación dio FALLO: «hay '1100', se esperaba '1300'» (`docs/bitacora/lab8/evidencia/incidentes/20261207T151413Z_INC-806_romper.txt` y `20261207T151417Z_INC-806_verificar.txt`).
- **Pasos del PB-8 seguidos (herramientas y vistas):** en el paso 0 lo clasifiqué como D (resultado incorrecto sin error). Con `t8 bloqueos` el árbol salió vacío y en V$SESSION había 0 sesiones de U8 en `enq: TX`, así que no era un bloqueo. En D.1 leí el código de U8.INGRESAR en DBA_SOURCE: la línea 4 lee el saldo sin FOR UPDATE, la 5 hace 1 s de validaciones y la 6 escribe `saldo = v_saldo + p_importe`. ORA_ROWSCN de la cuenta 441 era 4196957, el último ingreso que «ganó».
- **Causa raíz:** una actualización perdida (8.3.3). El procedimiento lee, calcula fuera y escribe un valor absoluto con un hueco de 1 s en medio: las tres ejecuciones leyeron 1000 y las tres escribieron 1100, y cada una pisó a la anterior.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `CREATE OR REPLACE PROCEDURE u8.ingresar` igual que estaba, cambiando solo la línea 4 a `SELECT saldo INTO v_saldo FROM u8.cuenta WHERE id_cuenta = p_cuenta FOR UPDATE;` (quedó VALID). Elegí el bloqueo pesimista porque el hueco son validaciones (antifraude, límites) que deciden con el saldo leído; con un UPDATE atómico esas validaciones no verían el valor bueno, y el optimista o SERIALIZABLE obligarían a la aplicación a reintentar (0 filas u ORA-08177).
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab8/evidencia/incidentes/20261207T151450Z_INC-806_verificar.txt`: los tres ingresos simultáneos dejan la cuenta 441 en 1300.
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** revisar en el código cualquier «leer y luego escribir» sobre la misma fila y exigir FOR UPDATE o una escritura relativa (`saldo = saldo + x`), y probar los procedimientos de dinero con varias sesiones a la vez y no solo con una. El precio que acepto es que los ingresos a la misma cuenta se serializan: cada uno espera al anterior (unos 3 s para tres ingresos, por el segundo de validaciones).

## Parte D · Incidente 2 · INC-808
- **Síntoma (con números):** `SELECT COUNT(*) FROM u8.v_campana` devolvía 0 sin ningún error desde que se añadió una fila a U8.SEGMENTO_VETADO; el segmento vetado del trimestre es ESTANDAR. La primera verificación dio FALLO: «hay '0', se esperaba '600'» (`docs/bitacora/lab8/evidencia/incidentes/20261207T151456Z_INC-808_romper.txt` y `20261207T151457Z_INC-808_verificar.txt`).
- **Pasos del PB-8 seguidos (herramientas y vistas):** en el paso 0 lo clasifiqué como D (resultado incorrecto sin error). En D.1 leí la vista en DBA_VIEWS: `... WHERE segmento NOT IN (SELECT segmento FROM u8.segmento_vetado)`. En SEGMENTO_VETADO había 2 filas: ESTANDAR y un NULL. Los clientes eran 1200 ESTANDAR, 600 PREMIUM y 200 sin segmento. Comparé las dos formas: con NOT IN salían 0 y con NOT EXISTS (y segmento no nulo), 600.
- **Causa raíz:** la lógica de tres valores (8.1.1). `segmento NOT IN ('ESTANDAR', NULL)` equivale a `segmento <> 'ESTANDAR' AND segmento <> NULL`, y la comparación con NULL es UNKNOWN, así que la condición nunca es TRUE para ningún cliente y la vista sale vacía.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `CREATE OR REPLACE VIEW u8.v_campana AS SELECT c.id_cliente, c.nombre FROM u8.cliente c WHERE c.segmento IS NOT NULL AND NOT EXISTS (SELECT 1 FROM u8.segmento_vetado v WHERE v.segmento = c.segmento);` (quedó VALID, 600 filas). No borré el NULL porque el dato es de Marketing y lo usa para otra cosa. NOT EXISTS no tiene el problema porque busca, para cada cliente, si existe una fila vetada igual a su segmento: la fila NULL nunca es igual a nada, así que no veta a nadie, en lugar de anularlo todo. El `IS NOT NULL` deja fuera a los clientes sin segmento, como confirmó Marketing.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab8/evidencia/incidentes/20261207T151516Z_INC-808_verificar.txt`: 600 clientes en la campaña y la lista de vetados conserva su NULL.
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** no usar NOT IN con una subconsulta sobre una columna que admite NULL; usar NOT EXISTS por norma y decidir de forma explícita qué pasa con los NULL. El precio es que la regla de los clientes sin segmento queda escrita en la vista: si Marketing cambia de criterio hay que cambiar la vista, y la consulta es algo más larga de leer.

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?

   El que más se parece a algo que he visto es C04, la actualización perdida. En ReservaSalud, la aplicación de citas de la práctica de Calidad de Software, reservar una cita era comprobar primero si el hueco estaba libre y después guardarla, las dos cosas en la misma transacción. Con un solo usuario funciona, pero si dos pacientes piden el mismo hueco a la vez, los dos pueden ver que está libre y los dos lo reservan, sin ningún error, porque la tabla no tenía ninguna restricción sobre médico y hora. El efecto es el de los tres ingresos que leyeron 1000 y escribieron 1100: todos creen que lo han hecho bien. La diferencia es que aquí no se sobrescribe ninguna fila, sino que se insertan dos citas nuevas, así que más que una actualización perdida es un fantasma. Entonces solo lo probábamos con un usuario cada vez. Ahora bloquearía la fila del médico al leerla (SELECT ... FOR UPDATE sobre la tabla de profesionales), porque si el hueco está libre no hay ninguna cita que bloquear. O pondría una restricción para que la base rechace la segunda reserva: un UNIQUE sobre médico y hora solo para las citas activas, o mejor una restricción de exclusión (en PostgreSQL), porque en cardiología una cita de 45 minutos se solapa con la siguiente aunque no empiecen a la misma hora. Y lo probaría con varias sesiones a la vez, como hace el kit.

2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).

   Hice C07, que es el que prepara mi incidente INC-808. La campaña con `NOT IN` daba 0 destinatarios porque la lista de vetados tenía PREMIUM y un NULL. Con `NOT EXISTS` y `segmento IS NOT NULL` salieron 1200, los ESTANDAR. Aprendí que con IN un NULL en la lista no molesta, porque basta con que una comparación sea TRUE, pero con NOT IN lo anula todo; y que un resultado falso sin error es peor que un error, porque nadie lo ve hasta que alguien revisa los datos. Evidencias: `docs/bitacora/lab8/evidencia/casos/20261207T151541Z_C07_entender.txt`, `20261207T151543Z_C07_diagnosticar.txt` y `20261207T151545Z_C07_validar.txt`.
