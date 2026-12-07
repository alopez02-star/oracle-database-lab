He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E041

## Entrada 1
- **Herramienta:** Claude 
- **Prompt:** 
```text
Estoy con el incidente INC-806 del Lab 8 (Oracle 26ai, PDB FREEPDB1, sqlplus como SYSDBA).
Ticket: la cuenta 441 recibió tres ingresos de 100 € a la vez y el saldo solo subió 100
(queda en 1100 en vez de 1300). No hay errores ni esperas. El procedimiento es U8.INGRESAR.
1) Dame las consultas para leer el código de U8.INGRESAR desde DBA_SOURCE, ver el saldo y el
   ORA_ROWSCN de la cuenta 441 y contar las sesiones de U8 que esperan un enq: TX, para
   descartar que sea un bloqueo.
2) Si es una actualización perdida (como en el caso C04), propón el arreglo mínimo con
   CREATE OR REPLACE: deja igual la pausa de las validaciones (DBMS_SESSION.SLEEP(1)) y el
   COMMIT, y cambia solo lo necesario para que los tres ingresos simultáneos sumen 1300.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
-- INC-806, en sqlplus como SYSDBA, en FREEPDB1
SELECT line, RTRIM(text, CHR(10)) AS text FROM dba_source WHERE owner = 'U8' AND name = 'INGRESAR' ORDER BY line;
SELECT id_cuenta, saldo, ORA_ROWSCN FROM u8.cuenta WHERE id_cuenta = 441;
SELECT COUNT(*) AS esperando_tx FROM v$session WHERE username = 'U8' AND event LIKE 'enq: TX%';
CREATE OR REPLACE PROCEDURE u8.ingresar (p_cuenta NUMBER, p_importe NUMBER) AS
  v_saldo NUMBER;
BEGIN
  SELECT saldo INTO v_saldo FROM u8.cuenta WHERE id_cuenta = p_cuenta FOR UPDATE;
  DBMS_SESSION.SLEEP(1);                     -- validaciones de la aplicacion (antifraude, limites...)
  UPDATE u8.cuenta SET saldo = v_saldo + p_importe WHERE id_cuenta = p_cuenta;
  COMMIT;
END;
/
```
- **Dónde lo usé (parte, script o pregunta):** Parte D, incidente INC-806.
- **Propósito (para qué lo necesitaba):** encontrar por qué tres ingresos simultáneos de 100 € dejaban la cuenta 441 en 1100 y corregir el procedimiento.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** las tres primeras consultas leen el código de U8.INGRESAR, el saldo de la 441 con su ORA_ROWSCN y cuántas sesiones esperan un bloqueo (0): es un fallo de lógica y no un bloqueo. El CREATE OR REPLACE deja el procedimiento igual y solo añade FOR UPDATE a la lectura del saldo: así el segundo ingreso espera a que el primero confirme y lee 1100, y el tercero lee 1200.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/incidentes/20261207T151450Z_INC-806_verificar.txt`

## Entrada 2
- **Herramienta:** Claude 
- **Prompt:** 
```text
Ahora el incidente INC-808 del Lab 8 (Oracle 26ai, FREEPDB1, sqlplus como SYSDBA).
Ticket de Marketing: la vista U8.V_CAMPANA (todos los clientes menos los de segmentos
vetados) devuelve 0 filas desde que alguien añadió una fila a U8.SEGMENTO_VETADO. El segmento
vetado este trimestre es ESTANDAR. La pista dice que no borre esa fila: hay que arreglar la consulta.
1) Dame consultas para ver el texto de la vista en DBA_VIEWS, el contenido de SEGMENTO_VETADO
   agrupado por segmento (mostrando los NULL) y cuántos clientes salen con NOT IN frente a
   NOT EXISTS.
2) Reescribe la vista con el arreglo mínimo: mismas columnas (id_cliente, nombre), solo los
   clientes con un segmento que no esté vetado, y sin tocar los datos de SEGMENTO_VETADO.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
-- INC-808, en sqlplus como SYSDBA, en FREEPDB1
SELECT text FROM dba_views WHERE owner = 'U8' AND view_name = 'V_CAMPANA';
SELECT NVL(segmento, '(NULL)') AS segmento, COUNT(*) AS filas FROM u8.segmento_vetado GROUP BY segmento ORDER BY 1;
SELECT COUNT(*) AS con_not_in FROM u8.cliente WHERE segmento NOT IN (SELECT segmento FROM u8.segmento_vetado);
SELECT COUNT(*) AS con_not_exists FROM u8.cliente c WHERE c.segmento IS NOT NULL
  AND NOT EXISTS (SELECT 1 FROM u8.segmento_vetado v WHERE v.segmento = c.segmento);
CREATE OR REPLACE VIEW u8.v_campana AS
  SELECT c.id_cliente, c.nombre
  FROM   u8.cliente c
  WHERE  c.segmento IS NOT NULL
  AND    NOT EXISTS (SELECT 1 FROM u8.segmento_vetado v WHERE v.segmento = c.segmento);
```
- **Dónde lo usé (parte, script o pregunta):** Parte D, incidente INC-808.
- **Propósito (para qué lo necesitaba):** que la vista de la campaña dejara de salir vacía sin borrar el NULL de la lista de vetados.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** las dos primeras consultas enseñan la vista (usa NOT IN) y la lista de vetados (ESTANDAR y un NULL). Las dos siguientes comparan NOT IN (0 filas, porque la comparación con NULL es UNKNOWN) con NOT EXISTS (600). El CREATE OR REPLACE VIEW cambia NOT IN por NOT EXISTS, que comprueba cliente a cliente si hay un vetado igual a su segmento, y deja fuera a los clientes sin segmento, como pide Marketing.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/incidentes/20261207T151516Z_INC-808_verificar.txt`


## Entrada 3
- **Herramienta:** Claude 
- **Prompt:** 
```text
He lanzado 09-verificacion-final.sh de prueba (sin guardar la salida) y me da un FALLO:
hay un objeto inválido en U8, L8_PAGAR. Yo no he tocado ese procedimiento. ¿Por qué se ha
invalidado y cómo lo dejo válido sin cambiar su código? Dame las consultas para comprobar
antes y después.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** 
```sql
-- en sqlplus como SYSDBA, en FREEPDB1
SELECT object_name, object_type, status FROM dba_objects WHERE owner = 'U8' AND status = 'INVALID';
SELECT line, position, text FROM dba_errors WHERE owner = 'U8' AND name = 'L8_PAGAR';
ALTER PROCEDURE u8.l8_pagar COMPILE;
SELECT COUNT(*) AS invalidos FROM dba_objects WHERE owner = 'U8' AND status = 'INVALID';
```
- **Dónde lo usé (parte, script o pregunta):** Parte E, antes de E.2 (`09-verificacion-final.sh`). No es un paso de la guía: lo hice porque la prueba de la verificación dio un objeto inválido.
- **Propósito (para qué lo necesitaba):** que la verificación final no diera FALLO por el objeto inválido U8.L8_PAGAR (procedimiento del caso C13).
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** la primera consulta lista los objetos inválidos de U8 (solo L8_PAGAR). La segunda mira si tiene errores de compilación: ninguno, así que su código está bien; se invalidó por dependencia cuando el caso C09 amplió la columna PAGO_PENDIENTE.ESTADO, que L8_PAGAR usa. El ALTER PROCEDURE ... COMPILE lo vuelve a compilar sin cambiar su código, y la última consulta comprueba que no queda ningún objeto inválido (0).
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/09-verificacion-final.txt` (la comprobación «ningún objeto inválido»; se genera en E.2).


