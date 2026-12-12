---
titulo: "Orquestación: Airflow y Dagster"
curso: "Ingeniería de datos"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/ingenieria-de-datos/09-orquestacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Orquestación: Airflow y Dagster

*Un pipeline que corre solo de noche necesita a alguien que lo despierte, lo vigile y lo levante cuando se cae. Este capítulo pasa del `cron` al orquestador: el DAG de dependencias, Airflow con sus horarios y reprocesos, Dagster con sus activos, los reintentos y alertas, y cómo reanudar un pipeline desde el paso que falló.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ingenieria-de-datos/09-orquestacion.html.

Un martes a las 8:40, Elena Vargas abrió el tablero para el comité y vio las ventas del domingo. Faltaba el lunes entero. Natalia Herrera revisó el servidor: el script de extracción, programado a las 2:00, había tardado más de lo normal porque la base de la tienda estaba haciendo un respaldo. El de transformación, programado a las 2:30, arrancó igual, con la mitad de los pedidos, y terminó sin errores. El de publicación, a las 3:00, publicó esa mitad. Nadie se enteró hasta que Elena preguntó por qué el lunes había vendido la mitad que el domingo.

Ningún script falló. Falló la forma de encadenarlos: tres horarios con media hora de margen, apostando a que cada uno termina antes que empiece el siguiente. Este capítulo reemplaza esa apuesta por un **orquestador**, la pieza que corre los pasos de un pipeline en el orden de sus dependencias, los reintenta, avisa cuando algo sale mal y sabe por dónde seguir.

## De `cron` al orquestador: por qué hace falta

**cron** es el programador de tareas de los sistemas tipo Unix (en Windows, el equivalente es el Programador de tareas). Cada línea de su tabla dice «a esta hora, corre este comando»: `0 2 * * *` significa «todos los días a las 2:00». Es simple, viene instalado y sirve perfectamente para un script suelto.

El problema empieza cuando los scripts dependen unos de otros. cron no sabe que la transformación necesita la extracción: solo sabe la hora. Tampoco reintenta, no guarda un historial que se pueda consultar, no avisa a nadie y no sabe recalcular el mes pasado.

> **Imagínalo así.** cron es un despertador: suena a la hora, pase lo que pase. Un orquestador es la torre de control de un aeropuerto: un avión despega cuando la pista está libre y el anterior ya salió, no cuando lo dice un horario impreso; si hay tormenta, lo retiene y vuelve a intentar; y en la pantalla se ve qué vuelo salió, cuál se atrasó y por qué.

Un **orquestador** (*orchestrator*) de datos resuelve seis preguntas que cron deja sin responder:

- **Dependencias**: cada paso empieza cuando terminaron bien los que necesita, no a una hora fija.
- **Reintentos**: si un paso falla por algo pasajero (un corte de red, una base ocupada), lo vuelve a intentar.
- **Historial**: qué corrió, cuándo, cuánto tardó y con qué resultado, por corrida y por paso.
- **Reprocesos**: recalcular un período pasado sin escribir un script nuevo.
- **Alertas**: si algo falla, avisa a quien corresponde, con el error.
- **Tiempos máximos**: si un paso se cuelga, lo corta.

*Diagrama: **cron frente a un orquestador.** Arriba a la izquierda, cron lanza tres scripts a horas fijas (verde, ingesta; morado, transformación; rosa, consumo) y en rojo la pregunta que no puede responder: ¿y si el primero tarda 40 minutos? Arriba a la derecha, el orquestador lanza cada paso cuando el anterior terminó bien. La tabla de abajo recorre las seis preguntas: en rojo lo que cron no hace, a la derecha cómo lo resuelve el orquestador.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/09-orquestacion.html#09-diagrama-1))

Los orquestadores no hacen el trabajo pesado: no transforman datos ni los mueven. Le dicen a DuckDB, a Spark, a dbt o a un script de Python qué correr y cuándo, y anotan qué pasó. En el mapa de la plataforma del capítulo 01, la orquestación es parte de la franja transversal de operación, debajo de todas las piezas.

## El DAG: tareas y dependencias

Un pipeline orquestado se describe como un **grafo dirigido acíclico** (*Directed Acyclic Graph*, DAG): un conjunto de **tareas** (*tasks*) unidas por flechas que dicen qué depende de qué.

- **Grafo**: nodos (las tareas) y aristas (las dependencias).
- **Dirigido**: cada flecha va en un sentido: `stg_pedidos → fct_ventas` significa que `fct_ventas` necesita a `stg_pedidos`.
- **Acíclico**: no hay ciclos. Si A necesita a B y B necesita a A, nadie puede empezar.

El DAG de ventas de Tienda Ejemplo tiene nueve tareas en cuatro niveles: tres extracciones (pedidos con su detalle, clientes y pagos), tres limpiezas (las tablas `stg_` de *staging*, la capa de preparación), dos modelos (`fct_ventas` y `dim_clientes`: las `fact_ventas` y `dim_cliente` del capítulo 05, con los nombres de la convención de dbt que explica el capítulo 10 y que el curso usa desde aquí) y la publicación del tablero.

Con el DAG, el orquestador calcula un **orden topológico** (*topological order*): una secuencia en la que cada tarea aparece después de todas las que necesita. Y descubre algo gratis: las tareas que no dependen entre sí pueden correr en paralelo. Las tres extracciones no se necesitan unas a otras, así que arrancan juntas.

Para que el DAG funcione, cada tarea tiene que cumplir tres reglas que ya aparecieron en el curso. Debe ser **idempotente** (capítulo 04): correrla dos veces deja el mismo resultado. Debe recibir como parámetro el período que procesa, en lugar de calcular «ayer» con el reloj. Y debe escribir su resultado antes de terminar, para que la siguiente lo lea de ahí y no de la memoria.

## Airflow: operadores, horarios y *backfill*

**Apache Airflow** nació en Airbnb en 2014, pasó a la Fundación Apache y es, a noviembre de 2026, el orquestador de datos más usado. Su versión 3, publicada en 2025, renovó la interfaz y la forma en que los trabajadores se comunican con el resto del sistema. Un DAG de Airflow es un archivo de Python:

```
from datetime import datetime
from airflow.sdk import dag, task

@dag(schedule="0 2 * * *", start_date=datetime(2026, 1, 1), catchup=False,
     max_active_runs=2, default_args={"retries": 2})
def ventas_diarias():

    @task
    def extraer_pedidos(ds=None):       # ds = la fecha lógica de la corrida, por ejemplo "2026-10-15"
        ...

    @task
    def construir_fct_ventas(ds=None):
        ...

    @task
    def publicar_tablero(ds=None):
        ...

    extraer_pedidos() >> construir_fct_ventas() >> publicar_tablero()

ventas_diarias()
```

Las piezas que importan:

- **Operadores** (*operators*): plantillas de tareas. `@task` envuelve una función de Python; hay operadores para correr un comando, una consulta SQL, un trabajo de Spark o un modelo de dbt, y **sensores** (*sensors*), que esperan a que algo exista (un archivo, una partición) antes de seguir.
- **Horario** (*schedule*): cuándo se crea una corrida, en la sintaxis de cron o con expresiones como `@daily`.
- **Fecha lógica** (*logical date*): cada corrida tiene una fecha que la identifica, y la tarea la recibe como parámetro (`ds`). Con un horario cron, en Airflow 3 esa fecha es el momento programado del disparo: la corrida del 15 de octubre a las 2:00 recibe `2026-10-15` y calcula a partir de ella el día que procesa, el 14. Lo importante es que la fecha viene de la corrida y no del reloj: si la corrida se repite una semana después, sigue procesando el 14.
- **Dependencias**: el operador `>>` dice qué va después de qué.

*Diagrama: **Una corrida programada en Airflow.** Cinco participantes arriba: la carpeta de DAGs, el planificador (borde punteado, operación), la base de metadatos (azul), el ejecutor con sus trabajadores (morado) y la interfaz web (rosa). El tiempo corre hacia abajo. ① Se leen los archivos de DAG. ② A las 2:00 el planificador crea en la base la corrida que procesa el 14 de octubre. ③ Marca listas las tareas sin dependencias pendientes. ④ Las envía al ejecutor. ⑤ Un trabajador corre cada tarea y reporta su estado. ⑥ La interfaz muestra estados, registros y duraciones. Los pasos ③ a ⑤ se repiten hasta terminar el DAG.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/09-orquestacion.html#09-diagrama-3))

### *Backfill*: recalcular el pasado

Un **backfill** (*reproceso histórico*) es correr el DAG para fechas pasadas. Hace falta más seguido de lo que parece: cuando se corrige una regla de negocio, cuando se agrega una columna que hay que llenar hacia atrás, o cuando un DAG nuevo debe llenar los meses anteriores a su primer día.

Como cada corrida procesa su fecha lógica, recalcular octubre es pedir 31 corridas, una por día. En Airflow 3 se pide con `airflow backfill create --dag-id ventas_diarias --from-date 2026-10-01 --to-date 2026-10-31`, o desde la interfaz. El parámetro `catchup` decide si, al activar un DAG con `start_date` en el pasado, el orquestador crea solo todas las corridas pendientes; casi siempre conviene dejarlo en `False` y pedir el backfill a propósito.

> **Laboratorio interactivo: *Backfill*: recalcula un mes de ventas**
>
> Pulsa «Recalcular octubre» y mira cómo el orquestador crea 31 ejecuciones, una por día, y las reparte según cuántas permites a la vez. Sube el paralelismo y mira el tiempo total y la carga sobre el almacén. Después haz que el 21 de octubre falle, con y sin «cada día espera al anterior», y compara qué días quedan listos.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/09-orquestacion.html#09-lab-2

Dos opciones del laboratorio son parámetros reales de Airflow: `max_active_runs` limita cuántas corridas del mismo DAG pueden ir a la vez, y `depends_on_past` hace que una tarea no corra si la misma tarea del día anterior no terminó bien. La segunda solo tiene sentido cuando un día necesita el resultado del anterior, como un saldo acumulado; si cada día es independiente, solo frena todo por un día malo.

## Dagster: activos de datos en lugar de tareas

Airflow piensa en verbos: tareas que hay que hacer en orden. **Dagster**, un orquestador de código abierto publicado en 2019, propone pensar en sustantivos: los **activos de datos** (*data assets*), las tablas, archivos o modelos que deben existir.

> **Imagínalo así.** Una lista de tareas dice «comprar harina, amasar, hornear». Un inventario dice «debe haber pan del día; el pan sale de la masa; la masa, de la harina», y anota cuándo se horneó el último pan. Con la lista, sabes qué hiciste. Con el inventario, además sabes qué está fresco y qué hay que rehacer cuando llega harina nueva.

En Dagster, cada activo es una función de Python decorada con `@asset` que produce una tabla; sus dependencias se declaran con los nombres de otros activos. El orquestador arma el grafo solo y, para cada activo, sabe cuándo se **materializó** (*materialized*, se calculó y se guardó) por última vez, con qué código y si quedó desactualizado respecto de lo que lo alimenta.

*Diagrama: **Tareas frente a activos.** A la izquierda, el DAG de tareas, en morado: verbos encadenados (extraer, construir, refrescar); las tablas existen pero el orquestador no las ve. A la derecha, el grafo de activos: tablas en azul y el tablero en rosa, cada una con cuándo se materializó; `ventas_diarias` tiene 31 particiones, una de ellas vieja, y el tablero aparece en rojo como desactualizado.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/09-orquestacion.html#09-diagrama-4))

La diferencia se nota en las preguntas que el orquestador puede responder. Con tareas: «¿terminó la tarea `construir_ventas` de anoche?». Con activos: «¿la tabla `fct_ventas` está al día con los pedidos de ayer?, ¿qué tablas hay que recalcular si cambio esta?». Dagster también tiene **particiones** (*partitions*), por día o por cualquier clave, que son la forma natural de hacer backfills: se pide materializar las particiones de octubre.

Las dos visiones convergen: Airflow agregó desde su versión 2.4 la posibilidad de disparar DAGs cuando se actualiza un conjunto de datos, y en Airflow 3 los llama activos (*assets*); Prefect, Kestra y otros orquestadores del mercado tienen sus propias variantes. La herramienta importa menos que la idea: un orquestador que sabe qué tablas produce cada paso puede decir qué está viejo.

### Práctica (en la terminal): Activos con particiones en Dagster

Vas a declarar dos activos en Dagster, las ventas por día (con una partición por día de octubre) y la cifra de octubre, y a materializarlos desde la terminal, sin abrir la interfaz web. Usa la carpeta `datos-tienda` con su entorno virtual activado. La instalación de Dagster trae muchas dependencias y puede tardar unos minutos:

```
pip install dagster duckdb
```

Guarda esto como `activos.py` en `datos-tienda`:

```
"""Los mismos pasos como activos de Dagster: cada función es una tabla, no una tarea."""
import duckdb
import dagster as dg

DIAS = dg.DailyPartitionsDefinition(start_date="2026-10-01", end_date="2026-11-01")

def base():
    con = duckdb.connect("analitica.duckdb")
    con.sql("INSTALL sqlite; LOAD sqlite; ATTACH IF NOT EXISTS 'tienda.db' AS t (TYPE sqlite, READ_ONLY)")
    return con

@dg.asset(partitions_def=DIAS, backfill_policy=dg.BackfillPolicy.single_run())
def ventas_diarias(context: dg.AssetExecutionContext) -> None:
    """Ventas netas por día: reescribe solo los días pedidos (idempotente)."""
    desde, hasta = (f"{t:%Y-%m-%d}" for t in context.partition_time_window)
    con = base()
    con.sql("CREATE TABLE IF NOT EXISTS ventas_diarias (dia DATE, ventas DECIMAL(12,2), pedidos INT)")
    con.sql(f"DELETE FROM ventas_diarias WHERE dia >= DATE '{desde}' AND dia < DATE '{hasta}'")
    con.sql(f"""INSERT INTO ventas_diarias
        SELECT CAST(substr(p.creado_en, 1, 10) AS DATE), SUM(d.cantidad * d.precio_unitario),
               COUNT(DISTINCT p.pedido_id)
        FROM t.pedidos p JOIN t.detalle_pedido d USING (pedido_id)
        WHERE p.creado_en >= '{desde}' AND p.creado_en < '{hasta}'
          AND p.estado IN ('pagado', 'enviado', 'entregado')
        GROUP BY 1""")
    context.log.info(f"días reescritos: desde {desde} hasta antes de {hasta}")

@dg.asset(deps=[ventas_diarias])
def ventas_octubre(context: dg.AssetExecutionContext) -> None:
    """La cifra del tablero, a partir de las particiones diarias."""
    total, dias = base().sql("SELECT SUM(ventas), COUNT(*) FROM ventas_diarias").fetchall()[0]
    context.log.info(f"ventas netas de octubre: {total} con {dias} días cargados")

defs = dg.Definitions(assets=[ventas_diarias, ventas_octubre])
```

Materializa un solo día, después todo octubre de una vez y al final la cifra:

```
dagster asset materialize -f activos.py --select ventas_diarias --partition 2026-10-14
dagster asset materialize -f activos.py --select ventas_diarias --partition-range 2026-10-01...2026-10-31
dagster asset materialize -f activos.py --select ventas_octubre
```

1. En la salida de cada comando, busca la línea `días reescritos` y la final `RUN_SUCCESS`.
2. En la salida del último, busca `ventas netas de octubre`.
3. Vuelve a correr el segundo comando y después el tercero.

**Qué observar:** el primer comando escribe solo el 14 de octubre; el segundo, un backfill de 31 particiones en una sola corrida; el tercero lee la tabla y muestra 782785.77 con 31 días cargados, la cifra del tablero del capítulo 01. Al repetir el backfill, la cifra no cambia y siguen siendo 31 días, no 32: el activo borra y reescribe sus días, es idempotente. Verás avisos en amarillo (por ejemplo, que el comando tiene un reemplazo más nuevo o que la opción de backfill está en beta): no afectan el resultado. Si quieres ver el grafo, `dagster dev -f activos.py` abre la interfaz en `http://localhost:3000`; deténla con Ctrl+C al terminar.

## Reintentos, alertas y tiempos máximos

Un pipeline falla por dos tipos de causas, y cada una se trata distinto.

- **Fallas pasajeras** (*transient failures*): un corte de red, la base ocupada por un respaldo, un servicio que respondió con un error temporal. Al reintentar, casi siempre funcionan.
- **Fallas permanentes**: un error en el código, una columna que cambió de nombre en el origen, un dato que rompe una regla. Reintentar diez veces da diez veces el mismo error.

Para las pasajeras, se configuran **reintentos** (*retries*) con una **espera exponencial** (*exponential backoff*): esperar 30 segundos antes del primer reintento, un minuto antes del segundo, dos antes del tercero. La espera creciente le da tiempo al sistema caído para recuperarse y evita que cien tareas lo golpeen a la vez. En Airflow son los parámetros `retries`, `retry_delay` y `retry_exponential_backoff`; en Dagster, una política de reintentos (`RetryPolicy`) por activo.

Para las permanentes, los reintentos solo retrasan la noticia. Por eso se combinan con **alertas** (*alerts*): cuando una tarea agota sus reintentos, el orquestador avisa por correo o por el chat del equipo, con el nombre de la tarea, la fecha que procesaba y el error. Una buena alerta llega a quien puede arreglar el problema, una sola vez y con lo necesario para empezar; un canal con cien alertas diarias que nadie lee es igual a no tener alertas.

Y para lo que se cuelga, un **tiempo máximo** (*timeout*): si la extracción normalmente tarda seis minutos, que se corte a los treinta (`execution_timeout` en Airflow). Una tarea colgada es peor que una fallida, porque no avisa y bloquea a las que dependen de ella. A esto se suma la pregunta de negocio: si el tablero tiene que estar listo a las 8:00, el orquestador puede avisar a las 7:00 si todavía no terminó, aunque nada haya fallado.

## Reanudar desde el paso que falló

Cuando una tarea falla después de sus reintentos, el orquestador marca como **omitidas por dependencia** (*upstream failed*) a todas las que dependen de ella, directa o indirectamente, y deja terminar las ramas que no dependen. El tablero no se publica con datos a medias: conserva la cifra de ayer, atrasada pero correcta.

*Diagrama: **La corrida del 14 de octubre, con una falla.** Las tareas en verde terminaron bien; `extraer_pagos` necesitó un reintento. `fct_ventas`, en rojo, falló después de tres intentos, y `tablero_ventas`, con borde rojo punteado, no corrió porque depende de ella. `dim_clientes` sí terminó: su rama no depende de la falla. La franja de abajo dice qué pasa al reanudar después de corregir la causa: se reutilizan las siete tareas terminadas y solo se vuelven a ejecutar `fct_ventas` y el tablero, nueve minutos en lugar de veintinueve.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/09-orquestacion.html#09-diagrama-2))

Después de corregir la causa, hay dos opciones: correr todo de nuevo o **reanudar** (*resume*), es decir, volver a ejecutar solo lo que falló y lo que depende de ello. Reanudar es más rápido, más barato y no vuelve a cargar la base de Diego. Funciona solo si se cumplen las reglas del DAG: cada tarea es idempotente y escribió su resultado antes de terminar, así que lo que ya está hecho se puede reutilizar sin miedo. En Airflow se hace limpiando (*clear*) la tarea fallida con la opción de incluir las que dependen de ella; en Dagster, volviendo a lanzar la corrida desde lo que falló.

> **Laboratorio interactivo: Un DAG que falla y se reanuda**
>
> Este es el DAG de ventas de la tienda. Rompe una tarea (una vez para una falla pasajera, dos para una permanente), elige cuántos reintentos tiene cada tarea y pulsa «Correr el DAG». Mira qué tareas terminan, cuáles no corren por depender de la que falló y cuántos minutos de cómputo se gastaron. Después compara «Corregir y reanudar» con «Corregir y correr todo de nuevo».
>
> Pulsa (o elige con Tab y Enter) una tarea para romperla: la primera vez falla una sola vez y se recupera al reintentar; la segunda, falla siempre; la tercera, la arregla.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/09-orquestacion.html#09-lab-1

### Práctica (en la terminal): Un orquestador mínimo: reintentos, estado y reanudación

Vas a correr un orquestador de 70 líneas, escrito solo con la biblioteca estándar de Python, que tiene lo esencial de Airflow y Dagster: un DAG, el orden topológico, reintentos con espera exponencial, un archivo de estado y la opción de reanudar. Sus tareas copian las tablas de `tienda.db` a otra base, `analitica.db`, y construyen las ventas mensuales. No hace falta el entorno virtual. Guarda esto como `orquestador.py` en `datos-tienda`:

```
"""Un orquestador mínimo: DAG, orden topológico, reintentos, estado y reanudación.

Uso:
  python orquestador.py                         corre el DAG completo
  python orquestador.py --romper fct_ventas     esa tarea falla siempre
  python orquestador.py --intermitente copiar_pagos   falla solo el primer intento
  python orquestador.py --reanudar              salta lo que ya terminó bien
"""
import json, sqlite3, sys, time
from graphlib import TopologicalSorter
from pathlib import Path

ESTADO = Path("estado.json")
REINTENTOS, ESPERA = 2, 0.5          # segundos; se duplica en cada reintento
args = sys.argv[1:]
romper = args[args.index("--romper") + 1] if "--romper" in args else None
intermitente = args[args.index("--intermitente") + 1] if "--intermitente" in args else None

def sql(consulta):
    con = sqlite3.connect("tienda.db")
    con.execute("ATTACH 'analitica.db' AS a")
    for sentencia in consulta.split(";"):
        con.execute(sentencia)
    con.commit()
    con.close()

def copiar(tabla):  # idempotente: borra y vuelve a crear la copia completa
    return lambda: sql(f"DROP TABLE IF EXISTS a.{tabla}; CREATE TABLE a.{tabla} AS SELECT * FROM main.{tabla}")

TAREAS = {
    "copiar_pedidos": ([], copiar("pedidos")),
    "copiar_detalle": ([], copiar("detalle_pedido")),
    "copiar_pagos": ([], copiar("pagos")),
    "fct_ventas": (["copiar_pedidos", "copiar_detalle", "copiar_pagos"], lambda: sql("""
        DROP TABLE IF EXISTS a.fct_ventas;
        CREATE TABLE a.fct_ventas AS
        SELECT p.pedido_id, substr(p.creado_en, 1, 7) AS mes, d.cantidad * d.precio_unitario AS venta
        FROM a.pedidos p JOIN a.detalle_pedido d USING (pedido_id)
        WHERE p.estado IN ('pagado', 'enviado', 'entregado')""")),
    "ventas_mensuales": (["fct_ventas"], lambda: sql("""
        DROP TABLE IF EXISTS a.ventas_mensuales;
        CREATE TABLE a.ventas_mensuales AS
        SELECT mes, ROUND(SUM(venta), 2) AS ventas_netas, COUNT(DISTINCT pedido_id) AS pedidos
        FROM a.fct_ventas GROUP BY mes""")),
}

estado = json.loads(ESTADO.read_text()) if ESTADO.exists() and "--reanudar" in args else {}
orden = list(TopologicalSorter({t: deps for t, (deps, _) in TAREAS.items()}).static_order())
print("orden:", " → ".join(orden))
for tarea in orden:
    deps, funcion = TAREAS[tarea]
    if estado.get(tarea) == "ok":
        print(f"  {tarea:17} ya estaba hecha: se reutiliza")
        continue
    if any(estado.get(d) != "ok" for d in deps):
        estado[tarea] = "omitida"
        print(f"  {tarea:17} OMITIDA: falló algo de lo que depende")
        continue
    for intento in range(REINTENTOS + 1):
        try:
            if tarea == romper or (tarea == intermitente and intento == 0):
                raise RuntimeError("se perdió la conexión con la base")
            inicio = time.perf_counter()
            funcion()
            estado[tarea] = "ok"
            print(f"  {tarea:17} ok en {time.perf_counter() - inicio:.2f} s (intento {intento + 1})")
            break
        except Exception as error:
            espera = ESPERA * 2 ** intento
            if intento < REINTENTOS:
                print(f"  {tarea:17} falló ({error}); reintento en {espera:.1f} s")
                time.sleep(espera)
            else:
                estado[tarea] = "falló"
                print(f"  {tarea:17} FALLÓ tras {REINTENTOS + 1} intentos: aviso al equipo de datos")
ESTADO.write_text(json.dumps(estado, indent=2))
if estado.get("ventas_mensuales") == "ok":
    con = sqlite3.connect("analitica.db")
    print("ventas netas 2026-10:", con.execute(
        "SELECT ventas_netas, pedidos FROM ventas_mensuales WHERE mes = '2026-10'").fetchone())
```

Primero, una noche mala: `copiar_pagos` falla una vez y `fct_ventas` falla siempre. Después, la causa «se corrige» y se reanuda dos veces:

```
# Windows
python orquestador.py --romper fct_ventas --intermitente copiar_pagos
python orquestador.py --reanudar
python orquestador.py --reanudar

# macOS y Linux
python3 orquestador.py --romper fct_ventas --intermitente copiar_pagos
python3 orquestador.py --reanudar
python3 orquestador.py --reanudar
```

1. En la primera corrida, sigue a `copiar_pagos` y a `fct_ventas`: cuántos intentos y cuánto espera entre ellos.
2. Abre `estado.json` y mira qué quedó anotado.
3. Compara la segunda corrida con la tercera.

**Qué observar:** `copiar_pagos` falla, espera medio segundo y termina en el segundo intento, sin que nadie intervenga. `fct_ventas` falla tres veces, con esperas de 0,5 y 1 segundo, y `ventas_mensuales` queda omitida: no se publica nada a medias. La segunda corrida reutiliza las tres copias y ejecuta solo `fct_ventas` y `ventas_mensuales`, que dan US$ 782.785,77 y 8.376 pedidos en octubre. La tercera no ejecuta nada: todo ya estaba hecho. Un orquestador real agrega horarios, paralelismo, una interfaz y alertas, pero la mecánica es esta.

> **Un caso real.** **El backfill que tumbó la base.** Un equipo de datos de una empresa de suscripciones corrigió una regla de facturación y lanzó un backfill de dos años de su DAG diario, con el paralelismo por defecto del orquestador. Decenas de corridas arrancaron a la vez, cada una con su extracción contra la base de producción, que se puso lenta para los clientes durante una hora hasta que alguien pausó el DAG. La corrección fue doble: un **grupo de recursos** (*pool*) que limita a dos las extracciones simultáneas contra esa base, sin importar cuántas corridas haya, y la regla de lanzar los backfills largos de noche y en tramos de un mes. Es un tropiezo tan común que la documentación de los orquestadores dedica secciones enteras a limitar la concurrencia.

> **En la práctica.** **El martes siguiente.** Natalia pasó los tres scripts a un DAG de Airflow con nueve tareas, programado a las 2:00, con dos reintentos con espera exponencial, un tiempo máximo de 30 minutos por tarea y un grupo de recursos que deja una sola extracción a la vez contra la base de Diego. Si a las 7:00 el tablero no está publicado, el orquestador escribe en el canal del equipo con la tarea y el error. A las tres semanas, un respaldo de la base volvió a atrasar la extracción: la transformación esperó, la extracción terminó al segundo intento y el tablero estuvo listo a las 4:10. Elena no se enteró, que era exactamente la idea. El DAG quedó en el repositorio, revisado como cualquier código, y en el capítulo 10 sus transformaciones pasan a dbt.

## La idea clave

Un pipeline es un grafo de dependencias, no una lista de horarios. El orquestador lo corre en orden topológico, en paralelo donde puede, con reintentos y espera exponencial para las fallas pasajeras, alertas y tiempos máximos para las permanentes, y un historial de cada corrida. Si cada tarea es idempotente, recibe su fecha como parámetro y escribe su resultado, el pipeline se puede reprocesar hacia atrás con un backfill y reanudar desde el paso que falló sin repetir lo que ya estaba bien. Airflow lo piensa como tareas; Dagster, como las tablas que esas tareas producen.

## Pruébate

### Pruébate

- **¿Por qué la transformación del caso del martes terminó sin errores y aun así publicó un dato malo?**
  Respuesta: Porque cron la lanzó a su hora sin saber que la extracción no había terminado: leyó la mitad de los pedidos y la procesó bien. El problema no era un error de código, sino la falta de dependencias.
- **En un DAG, ¿qué tareas pueden correr al mismo tiempo?**
  Respuesta: Las que no dependen entre sí, directa ni indirectamente, como las tres extracciones del DAG de ventas.
- **¿Por qué una tarea de un DAG debe recibir la fecha que procesa como parámetro y no calcular «ayer»?**
  Respuesta: Para que un reintento, una reanudación o un backfill procesen el período correcto: si la corrida del 14 se repite el 20, «ayer» sería el 19.
- **¿Qué diferencia hay entre una falla pasajera y una permanente, y qué conviene configurar para cada una?**
  Respuesta: La pasajera (corte de red, base ocupada) se resuelve sola al reintentar: reintentos con espera exponencial. La permanente (error de código, cambio en el origen) se repite siempre: alertas a quien puede corregirla, y un tiempo máximo si la tarea se cuelga.
- **¿Qué condición tienen que cumplir las tareas para que reanudar desde la que falló sea seguro?**
  Respuesta: Ser idempotentes y haber escrito su resultado al terminar, de modo que lo ya hecho se pueda reutilizar y lo que se repite deje el mismo resultado.
- **¿Qué sabe un orquestador basado en activos que uno basado en tareas no sabe?**
  Respuesta: Qué tablas produce cada paso, cuándo se materializó cada una y cuáles quedaron desactualizadas respecto de sus fuentes, además de qué hay que recalcular si una cambia.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué significan los cinco campos de una línea de cron, como `0 2 * * 1-5`?
   Pista: busca «crontab syntax».
2. ¿Qué tipos de ejecutores tiene Airflow (local, Celery, Kubernetes) y en qué se diferencian?
   Pista: busca «Airflow executors».
3. ¿Por qué se suele agregar un componente aleatorio (*jitter*) a la espera exponencial de los reintentos?
   Pista: busca «exponential backoff and jitter».
4. ¿Qué es un sensor en modo *reschedule* y por qué ocupa menos recursos que uno que espera activamente?
5. ¿Qué algoritmo usa el módulo `graphlib` de Python para el orden topológico y cómo detecta un ciclo?
   Pista: busca «Kahn's algorithm».

## Para saber más

### Para saber más

- [Airflow: conceptos centrales](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/index.html) · documentación oficial, en inglés
- [Dagster: activos](https://docs.dagster.io/guides/build/assets) · documentación oficial, en inglés
- [Airflow: backfill](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/backfill.html) · documentación oficial, en inglés
- [graphlib: orden topológico en Python](https://docs.python.org/es/3/library/graphlib.html) · documentación de Python, en español
