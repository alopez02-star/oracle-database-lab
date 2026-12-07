He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E041


## Entrada 1
- **Herramienta:** Claude Code (Anthropic), modelo Claude Opus 5.5
- **Prompt (literal, copiado tal cual):**
```text
Estoy con el INC-605 de la Parte G. El informe que cruza CESTA con PEDIDO usa NESTED LOOPS y hace unas 203 000 lecturas lógicas. En DBA_TAB_STATISTICS, CESTA tiene muy pocas filas, pero un COUNT(*) devuelve 191 100. Además, STATTYPE_LOCKED = ALL. ¿Cómo actualizo las estadísticas de CESTA sin quitar el bloqueo? Estoy en sqlplus como SYSDBA en FREEPDB1.

He ejecutado el GATHER_TABLE_STATS con force => TRUE y NUM_ROWS ya marca 191 100, pero el informe sigue con NESTED LOOPS y el mismo plan. ¿Por qué no cambia?
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
-- INC-605, en sqlplus como SYSDBA, en FREEPDB1
EXEC DBMS_STATS.GATHER_TABLE_STATS('T6', 'CESTA', force => TRUE)
EXEC DBMS_STATS.GATHER_TABLE_STATS('T6', 'CESTA', force => TRUE, no_invalidate => FALSE)
```
- **Dónde lo usé (parte, script o pregunta):** Parte G, incidente INC-605.
- **Propósito (para qué lo necesitaba):** que las estadísticas de CESTA reflejaran las 191 100 filas reales y el informe dejara el NESTED LOOPS.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** la primera línea recoge las estadísticas de CESTA aunque estén bloqueadas (`force => TRUE`) y sin quitar el bloqueo. Con ella el informe aún tenía el cursor viejo, así que la segunda repite la recogida con `no_invalidate => FALSE`, que invalida al momento los cursores que dependen de la tabla y obliga a analizar de nuevo con 191 100 filas. Así pasa a HASH JOIN, con 5852 lecturas en lugar de 203 097.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** `docs/bitacora/lab7/evidencia/incidentes/20261206T231505Z_INC-605_verificar.txt`

## Entrada 2
- **Herramienta:** Claude Code (Anthropic), modelo Claude Opus 5.5
- **Prompt (literal, copiado tal cual):**
```text
INC-607: la consulta del historial de un cliente recorre PEDIDO entera (TABLE ACCESS FULL, unas 6160 lecturas), aunque existe IX_T6_PED_CLIENTE. En DBA_SQL_PLAN_BASELINES veo una línea base con FIXED = YES para ese SQL: sql_handle SQL_68ec219200df8fe9, plan_name SQL_PLAN_6jv11k80dz3z995a18d93. ¿Cómo la quito para que el optimizador vuelva a usar el índice? Sería la marcha atrás del RB-4.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
-- INC-607, en sqlplus como SYSDBA, en FREEPDB1
DECLARE
  n PLS_INTEGER;
BEGIN
  n := DBMS_SPM.DROP_SQL_PLAN_BASELINE(sql_handle => 'SQL_68ec219200df8fe9', plan_name => 'SQL_PLAN_6jv11k80dz3z995a18d93');
END;
/
```
- **Dónde lo usé (parte, script o pregunta):** Parte G, incidente INC-607.
- **Propósito (para qué lo necesitaba):** quitar la línea base fija (FIXED = YES) que obligaba al historial del cliente a recorrer PEDIDO entera.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** `DROP_SQL_PLAN_BASELINE` borra de SPM el plan indicado por su handle y su nombre, y devuelve cuántos planes ha borrado (`n`). Sin esa línea base, el optimizador vuelve a elegir libremente y usa IX_T6_PED_CLIENTE: 6 lecturas en lugar de 6160. Es la marcha atrás del RB-4.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** `docs/bitacora/lab7/evidencia/incidentes/20261206T231552Z_INC-607_verificar.txt`

## Entrada 3
- **Herramienta:** Claude Code (Anthropic), modelo Claude Opus 5.5
- **Prompt (literal, copiado tal cual):**
```text
INC-608: la consulta de PEDIDO con estado = 'P' estima 250 000 filas, pero en realidad hay unas 20 000, y por eso hace FULL SCAN. El histograma de ESTADO ha desaparecido, y creo que la recogida nocturna lo borra porque METHOD_OPT de PEDIDO está en SIZE 1. Quiero recuperar el histograma solo en ESTADO, probarlo antes con estadísticas pendientes en mi sesión y después publicarlo, siguiendo el ciclo del RB-2. ¿Qué comandos ejecuto?
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
-- INC-608, en sqlplus como SYSDBA, en FREEPDB1
EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'PEDIDO', 'METHOD_OPT', 'FOR ALL COLUMNS SIZE 1 FOR COLUMNS SIZE 254 ESTADO')
EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'PEDIDO', 'PUBLISH', 'FALSE')
EXEC DBMS_STATS.GATHER_TABLE_STATS('T6', 'PEDIDO', no_invalidate => FALSE)
ALTER SESSION SET optimizer_use_pending_statistics = TRUE;
EXPLAIN PLAN FOR SELECT COUNT(*), SUM(importe), MAX(fecha_pedido) FROM t6.pedido WHERE estado = 'P';
ALTER SESSION SET optimizer_use_pending_statistics = FALSE;
EXEC DBMS_STATS.PUBLISH_PENDING_STATS('T6', 'PEDIDO', no_invalidate => FALSE)
EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'PEDIDO', 'PUBLISH', 'TRUE')
```
- **Dónde lo usé (parte, script o pregunta):** Parte G, incidente INC-608.
- **Propósito (para qué lo necesitaba):** recuperar el histograma de ESTADO y que la recogida nocturna no lo vuelva a borrar.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):**
  - La línea 1 cambia la causa, la preferencia METHOD_OPT de PEDIDO: sigue sin histogramas salvo en ESTADO, con hasta 254 cubos.
  - Las líneas 2 y 3 recogen en pendientes, sin publicar.
  - Las líneas 4 a 6 prueban las estadísticas pendientes solo en mi sesión: la estimación de estado = 'P' pasa de 250 000 a 20 000 filas y el plan usa el índice.
  - Las líneas 7 y 8 publican las estadísticas y vuelven a dejar PUBLISH = TRUE.

  Es el ciclo del RB-2.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** `docs/bitacora/lab7/evidencia/incidentes/20261206T231646Z_INC-608_verificar.txt`, `docs/bitacora/lab7/evidencia/herramientas/20261206T231652Z_t6-estad.txt`

