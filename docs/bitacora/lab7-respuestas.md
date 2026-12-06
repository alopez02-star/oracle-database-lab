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
2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.
2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?
2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.
2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.
2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?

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
