# Laboratorio 7 · Respuestas · E041

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab7-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab7/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab7/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · Más sesiones no es más rendimiento
1. ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones recomiendas y por qué?

   Con 1 sesión tuve 6,0 llamadas/s y un p95 de 179,4 ms; con 8 sesiones, 11,5 llamadas/s y un p95 de 1166 ms (`20261206T224452Z_C01_entender.txt`). Con 2 sesiones saqué las mismas 11,5 llamadas/s que con 8, pero con un p95 de 205 ms (`20261206T224536Z_C01_validar.txt`). Recomiendo un pool de 2 sesiones, igual a CPU_COUNT = 2 (`20261206T224453Z_C01_diagnosticar.txt`): con 8 no se atiende ni una llamada más y la latencia se multiplica por casi 6, porque las 6 sesiones de más solo hacen cola.

2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?

   Con 8 sesiones domina `resmgr:cpu quantum`, con 237 de 322 muestras de ASH (73,6 %); solo 85 muestras (26,4 %) estaban en CPU. El AAS fue 7,8 frente a CPU_COUNT = 2 (`20261206T224453Z_C01_diagnosticar.txt`). Es la espera de turno de CPU que pone el gestor de recursos: Oracle Free limita la instancia a 2 CPU, así que lo que pasa de 2 sesiones activas espera su turno. No es trabajo, es cola.

3. Comprueba la ley de Little (N = X · R) con tus tres medidas.

   Con mis medias (`20261206T224537Z_C01_observar.txt`): 1 sesión, 6,0 llamadas/s × 0,1606 s = 0,96 ≈ 1; 2 sesiones, 11,5 × 0,1726 s = 1,98 ≈ 2; 8 sesiones, 11,5 × 0,6797 s = 7,82 ≈ 8. Se cumple en las tres. Con 8 el throughput no sube respecto a 2, así que para mantener 8 sesiones ocupadas solo puede crecer R: la latencia media pasa de 173 a 680 ms.

## Parte C · C03 · Literales y análisis completos

1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).

   Con literales, las 5000 fichas tardaron 3590 ms (0,72 ms por ficha) con 5053 análisis completos, y el 87 % del tiempo de la sesión fue analizar (`20261206T224635Z_C03_diagnosticar.txt`). Con variables de enlace bajó a 210 ms (0,042 ms por ficha) y 31 análisis completos (`20261206T224636Z_C03_solucionar.txt`). Con CURSOR_SHARING = FORCE y el mismo código de literales salieron 290 ms y 28 análisis completos (`20261206T224639Z_C03_observar.txt`). Las variables de enlace son 17 veces más rápidas que los literales.

2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?

   FORCE no arregla la aplicación: Oracle reescribe cada literal como una variable del sistema (`:"SYS_B_0"`, un único SQL_ID con 5000 ejecuciones en mi `observar`). Pero lo hace con todos los literales, también con los que el optimizador necesita para estimar bien la selectividad, y esconde el defecto, que sigue en el código. Se pone como parche documentado y se quita cuando llega la versión con variables. El DBA lo detecta en V$SQL porque muchos SQL_ID distintos, cada uno con una ejecución, comparten la misma FORCE_MATCHING_SIGNATURE: en mi caso, 522 SQL_ID con la firma 14573098645096361820 (`20261206T224635Z_C03_diagnosticar.txt`).

## Parte C · C04 · El informe que se desborda a TEMP

1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?

   Antes, el ranking de 1 000 000 de pedidos tardó 3100 ms y escribió y leyó 5456 bloques de TEMP (42,6 MB), en una pasada (1 PASS): necesitaba 48 MB y solo usó unos 1016 KB (`20261206T224646Z_C04_diagnosticar.txt`). Después, el informe completo con la PGA automática tardó 870 ms sin TEMP, y el TOP 100 tardó 120 ms, también con 0 bloques y en OPTIMAL (`20261206T224649Z_C04_solucionar.txt`, `20261206T224650Z_C04_validar.txt`). El disparador de logon `T6.C04_LEGADO`, de una versión antigua de la herramienta, ponía en cada sesión de T6_INF `WORKAREA_SIZE_POLICY = MANUAL` y `SORT_AREA_SIZE = 1 MB`, y así anulaba la PGA automática.

2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?

   Para devolver las 100 primeras filas por importe, Oracle no necesita ordenar el millón entero: con un TOP-N (SORT ORDER BY STOPKEY) va guardando solo las 100 mejores mientras lee, así que el área de trabajo necesita KB (en mi `observar`, 0,0 MB óptimos). El informe completo tiene que ordenar todas las filas antes de devolver la primera, y eso pedía 48 MB. Con 1 MB de SORT_AREA_SIZE no cabía y se fue a TEMP (`20261206T224651Z_C04_observar.txt`). Reducir antes de ordenar vale más que dar más memoria.

## Parte D · C07 · EXPLAIN PLAN frente al plan real

1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.

   En el plan real de DISPLAY_CURSOR (SQL_ID `0dbx7196jdajy`, plan 2571571058) aparece `2 - filter(TO_NUMBER("CODIGO_POSTAL")=:B1)` sobre un TABLE ACCESS FULL de PEDIDO (`20261206T224858Z_C07_diagnosticar.txt`). La V1 de la web manda el código postal como NUMBER (variable capturada `:B1 (NUMBER): 30038`), pero la columna es VARCHAR2(5). Para comparar, Oracle convierte la columna en cada fila con TO_NUMBER, y una columna envuelta en una función ya no puede usar el índice IX_T6_PED_CP.

2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?

   V1 hacía 5259 lecturas por búsqueda con un p95 de 67,8 ms; V2, que pasa el código postal como texto, hace 95 lecturas y tiene un p95 de 1,5 ms con INDEX RANGE SCAN (`20261206T224901Z_C07_validar.txt`). EXPLAIN PLAN no ejecuta la sentencia ni conoce el tipo de la variable: trata `:cp` como texto, por eso predijo `access("CODIGO_POSTAL"=:CP)` con el índice y coste 94 (`20261206T224857Z_C07_entender.txt`). El plan real solo lo da DISPLAY_CURSOR.

## Parte D · C08 · E-Rows frente a A-Rows

1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?

   Antes, la línea 3 (TABLE ACCESS BY INDEX ROWID BATCHED de CLIENTE, con el filtro `COMUNIDAD='COM09'`) estimaba 3 filas y salieron 56; por encima se arrastraba el error: 30 estimadas frente a 599 reales en el NESTED LOOPS de la línea 2 (`20261206T224905Z_C08_diagnosticar.txt`). La línea 4 (índice por ciudad) estimaba bien, 50 frente a 56, así que la primera que se separa es la 3. Con el grupo de columnas (CIUDAD, COMUNIDAD) la línea 3 estima 50 frente a 56 y la línea 2, 500 frente a 599 (`20261206T224908Z_C08_solucionar.txt`, `20261206T224909Z_C08_validar.txt`).

2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?

   Sin más información, el optimizador supone que las columnas son independientes y multiplica sus selectividades: 100 000 × 1/2000 × 1/17 ≈ 2,9 clientes (`20261206T224905Z_C08_entender.txt`). Pero ciudad y comunidad están correlacionadas: cada ciudad pertenece a una sola comunidad (MAX_COMUNIDADES_POR_CIUDAD = 1), así que el filtro de comunidad no quita nada una vez filtrada la ciudad. El grupo de columnas crea una columna virtual oculta (`SYS_STUBJHRJ63BYYQ61EBQAQU2TM_`) que cuenta las combinaciones reales: 2000 (`20261206T224910Z_C08_observar.txt`).

## Parte E · C12 · Estadísticas obsoletas

1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.

   Tras la carga nocturna, las estadísticas de CARRITO decían 100 filas y había 200 100, con STALE = YES y 200 000 inserciones en DBA_TAB_MODIFICATIONS (`20261206T224941Z_C12_entender.txt`, `20261206T224943Z_C12_diagnosticar.txt`). Con E-Rows = 100 el optimizador eligió NESTED LOOPS por la PK de PEDIDO: 200 000 visitas al índice y a la tabla, con 212 257 lecturas lógicas. Después de recoger, la estimación es de 200 100 filas, el plan usa HASH JOIN con dos recorridos completos y baja a 5907 lecturas (`20261206T224944Z_C12_solucionar.txt`, `20261206T224946Z_C12_validar.txt`).

2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?

   La tarea automática (`auto optimizer stats collection`, ENABLED) solo recoge en la ventana de mantenimiento: en mi base, la siguiente era MONDAY_WINDOW, el 07/12 a las 22:00 y durante 4 horas (`20261206T224947Z_C12_observar.txt`). El informe se lanza a primera hora, justo después de la carga, así que habría pasado todo el día con el plan malo. Debe recoger el propio proceso que carga, con DBMS_STATS.GATHER_TABLE_STATS al terminar la carga y antes de que se usen los datos (runbook RB-2).

## Parte E · C13 · El ciclo de estadísticas con red

1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.

   Partí de PEDIDO con STALE = YES, 135 277 filas cambiadas y ESTADO sin histograma: se estimaban 250 000 pedidos en E y eran 185 277 (`20261206T224954Z_C13_entender.txt`, `20261206T224955Z_C13_diagnosticar.txt`). Puse PUBLISH = FALSE y recogí: las estadísticas nuevas aparecieron en DBA_TAB_PENDING_STATS y las publicadas seguían igual en DBA_TAB_STATISTICS. Las probé solo en mi sesión con OPTIMIZER_USE_PENDING_STATISTICS = TRUE: la estimación pasó a 185 277. Después las publiqué y volví a dejar PUBLISH = TRUE (DBA_TAB_STAT_PREFS); STALE quedó en NO (`20261206T225001Z_C13_solucionar.txt`). En `observar`, DBA_TAB_STATS_HISTORY guardaba las tres últimas recogidas, con 31 días de retención; RESTORE_TABLE_STATS devolvió las de antes (ESTADO otra vez sin histograma), y LOCK_TABLE_STATS dejó STATTYPE_LOCKED = ALL (`20261206T225010Z_C13_observar.txt`).

2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?

   `ORA-20005: object statistics are locked (stattype = ALL)` al lanzar DBMS_STATS.GATHER_TABLE_STATS('T6', 'PEDIDO') (`20261206T225010Z_C13_observar.txt`). El bloqueo protege la tabla de la tarea automática y avisa a quien intente recoger. Si de verdad hace falta, hay dos caminos: desbloquear con DBMS_STATS.UNLOCK_TABLE_STATS, recoger y volver a bloquear, o recoger con `force => TRUE`. En los dos casos es una decisión consciente que hay que justificar, no un truco para que el error desaparezca.

## Parte E · C14 · El índice invisible

1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?

   Antes, el panel leía la tabla entera para enseñar 2056 de 1 000 000 de pedidos: 5263 lecturas lógicas y 17,3 ms por apertura (`20261206T225013Z_C14_entender.txt`). Después, 118 lecturas y 0,35 ms (`20261206T225019Z_C14_solucionar.txt`, `20261206T225020Z_C14_validar.txt`). Creé IX_T6_C14_PEND (estado, canal, fecha_pedido) como INVISIBLE: EXPLAIN PLAN seguía mostrando TABLE ACCESS FULL para todos. Lo probé solo en mi sesión con OPTIMIZER_USE_INVISIBLE_INDEXES = TRUE; el plan real hizo INDEX RANGE SCAN con 116 buffers. Con la prueba buena, lo puse VISIBLE.

2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?

   Al cambiar el canal de 20 000 pedidos se generaron 9008 KB de redo sin el índice, 10 406 KB con el índice INVISIBLE y otros 10 406 KB con él VISIBLE (`20261206T225026Z_C14_observar.txt`). Un índice invisible cuesta lo mismo al escribir que uno visible: el optimizador no lo usa, pero cada DML lo mantiene igual. Invisible quiere decir sin riesgo para los planes, no gratis. Con eso se demuestra que el índice tiene un coste en escritura (unos 1,4 MB más de redo en esta prueba) que hay que medir antes de publicarlo.

## Parte F · C17 · INC-604 con AWR, ASH y ADDM

1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.

   El SLI es la latencia p95 de la búsqueda de pedidos por código postal, medida en T6.APP_LOG; el SLO, p95 < 20 ms. Antes, con la V1 en producción y 3 sesiones durante 120 s, hubo 3909 búsquedas con p50 de 59 ms y p95 de 82 ms: INCUMPLE (`20261206T231052Z_C17_entender.txt`). Después, con la V2 y la misma carga, 32 130 búsquedas y p95 de 1,02 ms (`20261206T231306Z_C17_validar.txt`). Para la V1 usé el intervalo AWR entre las instantáneas 14 (23:08:46) y 15 (23:10:49), que cubre justo la carga; la V2 se midió en otro intervalo igual (16 y 17 en T6.C17_SNAP). Es mi tercera pasada de C17: en las dos primeras validar dio FALLO en la línea base y en el índice porque el cursor ya no estaba en V$SQL al terminar la carga, y la guía manda repetir.

2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?

   ASH dijo quién y en qué: la acción C17_V1 con el SQL_ID `0dbx7196jdajy`, 249 muestras en CPU y 31 en `resmgr:cpu quantum`. AWR dijo qué SQL pesaba en el intervalo 14 → 15: ese mismo, con 3885 ejecuciones, 271,7 s y 5255 lecturas por ejecución. ADDM lo cuantificó: 323 s de DB time, 2,63 sesiones activas, «Top SQL Statements» con el 83,33 % de la actividad y «Resource Manager CPU Throttling» con el 24,99 % (`20261206T231056Z_C17_diagnosticar.txt`). Ninguno podía decir por qué: ADDM proponía el SQL Tuning Advisor, pero la causa estaba en el plan, un TABLE ACCESS FULL de PEDIDO (plan 2571571058, guardado en AWR, `20261206T231307Z_C17_observar.txt`) por la conversión TO_NUMBER del código postal que vi en C07. El único cambio fue el despliegue: la web llama a `buscar_cp_v2(TO_CHAR(:cp))`, con el parámetro VARCHAR2 (`20261206T231057Z_C17_solucionar.txt`). No toqué ni índices ni estadísticas. En `observar`, V1 sale con 69,92 ms y 5255 lecturas por ejecución, y V2 con 0,55 ms y 94.

## Parte F · C18 · SQL Plan Management

1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.

   El lunes, con el histograma de ESTADO, el informe de pendientes usó el plan 1767728868 (INDEX RANGE SCAN de IX_T6_PED_ESTADO), con 220 lecturas por ejecución y 4,8 ms. El martes, después de que la recogida nocturna quitara el histograma (METHOD_OPT = FOR ALL COLUMNS SIZE 1), el mismo SQL_ID `8hn59jfgw00y7` cambió al plan 2571571058 (TABLE ACCESS FULL), con 5264 lecturas y 20,3 ms (`20261206T225546Z_C18_provocar.txt`, `20261206T225548Z_C18_entender.txt`). Cargué el plan del lunes desde el AWR de la PDB (instantáneas 5 a 6) con DBMS_SPM.LOAD_PLANS_FROM_AWR como línea base aceptada, SQL_PLAN_0a27u7nan424ba00b9863. Con ella, y sin tocar las estadísticas del martes, el informe volvió al plan 1767728868 con 196 lecturas y 7,6 ms (`20261206T225553Z_C18_solucionar.txt`, `20261206T225555Z_C18_validar.txt`).

2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?

   El optimizador seguía queriendo el recorrido completo, y SPM lo guardó en la historia del plan como SQL_PLAN_0a27u7nan424b95a18d93 (AUTO-CAPTURE), sin aceptar. La evolución ejecutó los dos planes y lo rechazó: verificado en 0,231 s, «failed the benefit criterion» porque era 0,138 veces peor que el de la línea base, así que siguió con ACC = NO (`20261206T225557Z_C18_observar.txt`). SPM solo acepta un plan nuevo si demuestra que es mejor. Queda pendiente arreglar la causa: la preferencia METHOD_OPT de PEDIDO, FOR ALL COLUMNS SIZE 1, que hace que la tarea nocturna borre el histograma de ESTADO. Hay que cambiarla para que recoja histograma en ESTADO (ciclo de C13, runbook RB-2). SPM da tiempo, pero no arregla las estadísticas.

## Parte G · Incidente 1 · INC-6NN
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte G · Incidente 2 · INC-6NN
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte G · Incidente 3 · INC-6NN
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.
2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
