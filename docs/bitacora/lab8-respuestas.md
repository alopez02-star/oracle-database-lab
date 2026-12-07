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
2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.
2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.
2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?
2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?

## Parte D · Incidente 1 · INC-8NN
- **Síntoma (con números):**
- **Pasos del PB-8 seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**

## Parte D · Incidente 2 · INC-8NN
- **Síntoma (con números):**
- **Pasos del PB-8 seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?
2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
