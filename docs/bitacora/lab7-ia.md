He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E041

## Entrada 1
- **Herramienta:** Claude Code (Anthropic), modelo Claude Opus 5.5
- **Prompt (literal, copiado tal cual):**
```text
LEE LOS ARCHIVOS HAZ EL CRONOGRABA LO REVISO Y EMPEZAMOS
```
```text
lo vamos ha hacer en 2.5 horas sin descanso que se haga todo en ese margen. refactorizalo para que coja en ese tiempo. hay prorroga hasta mañana, sino eaplica un cronograma a los commit y seguimos haciendo el push como dice la guia, es mi segunda cuenta tubolimones, lanzas tu las ordenes wsl, todo de corrodp ahora busco el pptx. el uso de ia se mantiene igual hasta la ultima fase que se pueda editar ahi yo ya lo revisare y comprobare que eta todo correcto de mientras trabajas en local
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
no aplica
```
- **Dónde lo usé (parte, script o pregunta):** organización de todo el laboratorio (antes de la Parte A).
- **Propósito (para qué lo necesitaba):** repartir las Partes A a H en 2 h 30 min, con un commit por parte a su hora y un solo push en H.3, como dice la guía.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** la IA leyó la guía y calculó un cronograma con la hora de cada paso y de cada commit. Yo fijé la duración, el revisor del PR y que la IA lanzara las órdenes en mi WSL.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 2
- **Herramienta:** Claude Code (Anthropic), modelo Claude Opus 5.5
- **Prompt (literal, copiado tal cual):**
```text
montamos todo aqui
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Solo scripts del propio repositorio, sin código nuevo:
bash scripts/05-crear-contenedor.sh
bash scripts/06-esperar-arranque.sh
bash scripts/08-aplicar-migraciones.sh
bash scripts/lab5/11-activar-archivelog.sh
```
- **Dónde lo usé (parte, script o pregunta):** prerrequisitos, antes de la Parte A.
- **Propósito (para qué lo necesitaba):** en el equipo donde hice el Lab 7 no estaban el repositorio ni el contenedor del Lab 6, y había que rehacer el entorno.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** el primero crea el contenedor `oralab-26ai` con la imagen de Oracle Free; el segundo espera a que la base esté abierta; el tercero aplica las migraciones V000 a V005 (TiendaSur, con 1 000 000 de pedidos); el cuarto pone la CDB en ARCHIVELOG con la FRA, como en el Lab 5. Por eso el contenedor y el DBID son nuevos (lo explico en el commit A).
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** `docs/bitacora/lab7/evidencia/casos/20261206T224256Z_00_preparar.txt` (contenedor 7c9cc2a9369b, DBID 1518998245)

## Entrada 3
- **Herramienta:** Claude Code (Anthropic), modelo Claude Opus 5.5
- **Prompt (literal, copiado tal cual):**
```text
lo vamos ha hacer en 2.5 horas sin descanso que se haga todo en ese margen. refactorizalo para que coja en ese tiempo. hay prorroga hasta mañana, sino eaplica un cronograma a los commit y seguimos haciendo el push como dice la guia, es mi segunda cuenta tubolimones, lanzas tu las ordenes wsl, todo de corrodp ahora busco el pptx. el uso de ia se mantiene igual hasta la ultima fase que se pueda editar ahi yo ya lo revisare y comprobare que eta todo correcto de mientras trabajas en local
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Órdenes de la guía lanzadas por la IA en mi WSL, una por fase y caso:
caso C01 provocar   # y entender, diagnosticar, solucionar, validar, observar
# igual con C03, C04, C07, C08, C12, C13, C14, C17 y C18
```
- **Dónde lo usé (parte, script o pregunta):** Partes A a F (los 10 casos con estrella).
- **Propósito (para qué lo necesitaba):** ejecutar las seis fases de cada caso y guardar la evidencia con mi cabecera.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** `caso Cnn fase` ejecuta el script de esa fase del kit y guarda la salida en `evidencia/casos/` con mi código, el contenedor y el DBID. En C17, validar dio FALLO en las dos primeras pasadas: el cursor de la búsqueda ya no estaba en V$SQL cuando el kit fue a registrar la línea base. La IA lo investigó con consultas de solo lectura y repitió el caso, como dice la guía; a la tercera dio 5 OK. Dejo en el repositorio las evidencias de las tres pasadas.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** `docs/bitacora/lab7/evidencia/casos/` (validar en OK en los 10 casos; C17: `20261206T231306Z_C17_validar.txt`)

## Entrada 4
- **Herramienta:** Claude Code (Anthropic), modelo Claude Opus 5.5
- **Prompt (literal, copiado tal cual):**
```text
lo vamos ha hacer en 2.5 horas sin descanso que se haga todo en ese margen. refactorizalo para que coja en ese tiempo. hay prorroga hasta mañana, sino eaplica un cronograma a los commit y seguimos haciendo el push como dice la guia, es mi segunda cuenta tubolimones, lanzas tu las ordenes wsl, todo de corrodp ahora busco el pptx. el uso de ia se mantiene igual hasta la ultima fase que se pueda editar ahi yo ya lo revisare y comprobare que eta todo correcto de mientras trabajas en local
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```text
docs/bitacora/lab7-respuestas.md (texto de las respuestas de las Partes B a H)
```
- **Dónde lo usé (parte, script o pregunta):** todas las preguntas de `lab7-respuestas.md`.
- **Propósito (para qué lo necesitaba):** redactar las respuestas con las cifras de mis evidencias.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** la IA redactó cada respuesta a partir de mis archivos de evidencia y cita el archivo de donde sale cada cifra. Yo las he revisado antes del commit H.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** las citadas en cada respuesta (`docs/bitacora/lab7/evidencia/casos/`, `incidentes/` y `herramientas/`)

## Entrada 5
- **Herramienta:** Claude Code (Anthropic), modelo Claude Opus 5.5
- **Prompt (literal, copiado tal cual):**
```text
lo vamos ha hacer en 2.5 horas sin descanso que se haga todo en ese margen. refactorizalo para que coja en ese tiempo. hay prorroga hasta mañana, sino eaplica un cronograma a los commit y seguimos haciendo el push como dice la guia, es mi segunda cuenta tubolimones, lanzas tu las ordenes wsl, todo de corrodp ahora busco el pptx. el uso de ia se mantiene igual hasta la ultima fase que se pueda editar ahi yo ya lo revisare y comprobare que eta todo correcto de mientras trabajas en local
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

## Entrada 6
- **Herramienta:** Claude Code (Anthropic), modelo Claude Opus 5.5
- **Prompt (literal, copiado tal cual):**
```text
lo vamos ha hacer en 2.5 horas sin descanso que se haga todo en ese margen. refactorizalo para que coja en ese tiempo. hay prorroga hasta mañana, sino eaplica un cronograma a los commit y seguimos haciendo el push como dice la guia, es mi segunda cuenta tubolimones, lanzas tu las ordenes wsl, todo de corrodp ahora busco el pptx. el uso de ia se mantiene igual hasta la ultima fase que se pueda editar ahi yo ya lo revisare y comprobare que eta todo correcto de mientras trabajas en local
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

## Entrada 7
- **Herramienta:** Claude Code (Anthropic), modelo Claude Opus 5.5
- **Prompt (literal, copiado tal cual):**
```text
lo vamos ha hacer en 2.5 horas sin descanso que se haga todo en ese margen. refactorizalo para que coja en ese tiempo. hay prorroga hasta mañana, sino eaplica un cronograma a los commit y seguimos haciendo el push como dice la guia, es mi segunda cuenta tubolimones, lanzas tu las ordenes wsl, todo de corrodp ahora busco el pptx. el uso de ia se mantiene igual hasta la ultima fase que se pueda editar ahi yo ya lo revisare y comprobare que eta todo correcto de mientras trabajas en local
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

## Entrada 8
- **Herramienta:** Claude Code (Anthropic), modelo Claude Opus 5.5
- **Prompt (literal, copiado tal cual):**
```text
si, pero a la hora que se te indica
```
(Contexto: respuesta a si la IA podía crear el Issue en la web desde mi Chrome. Los commits siguen el cronograma del prompt de la entrada 1.)
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
git switch -c perf/14-optimizacion
git commit -m "chore(perf): add Lab 7 kit and answers template" -m "..." -m "Refs #14"
# y un commit por parte (B a H) con los mensajes de la guía, cada uno a su hora
git rm --cached docs/bitacora/lab4/evidencia/config/*.ora docs/bitacora/lab6/evidencia/config/*.ora
```
- **Dónde lo usé (parte, script o pregunta):** Issue #14, rama, commits de las Partes A a H y `.gitignore`.
- **Propósito (para qué lo necesitaba):** seguir el flujo de Git de la guía con mi identidad; los commits se hicieron a su hora y el push, uno solo, en H.3.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** la IA creó el Issue #14 desde mi sesión de GitHub con el texto y las etiquetas de la guía, creó la rama y fue haciendo los commits a su hora; antes de cada uno buscaba en el diff firmas de IA y caracteres invisibles. `git rm --cached` deja de seguir en Git los cuatro `.ora` de los Labs 4 y 6, que hacían fallar la verificación final; siguen en el disco y en `lab4-final` y `lab6-final`. Esa decisión la tomé yo.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** `docs/bitacora/lab7/evidencia/09-verificacion-final.txt`
