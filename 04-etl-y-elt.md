---
titulo: "ETL y ELT, por lotes o en streaming"
curso: "Ingeniería de datos"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/ingenieria-de-datos/04-etl-y-elt.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# ETL y ELT, por lotes o en streaming

*Los datos de Tienda Ejemplo ya llegan a la zona de aterrizaje, pero nadie los puede usar todavía. Este capítulo arma el primer pipeline de la tienda: decide si transformar antes o después de cargar, cada cuánto correrlo y cómo lograr que se pueda repetir mil veces sin duplicar una venta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ingenieria-de-datos/04-etl-y-elt.html.

## Extraer, transformar y cargar: el ETL clásico

Es lunes y Martín Salas repite su rutina: exporta los pedidos de la semana a una hoja de cálculo, borra a mano los cancelados, pega los precios de otra hoja, arma una tabla dinámica por categoría y le manda el resultado a Elena Vargas. Tarda tres horas. Cuando Elena pregunta por qué la cifra de esta semana no cuadra con la de la semana pasada, Martín no lo sabe: no recuerda si borró los carritos abandonados.

Natalia Herrera, la ingeniera de datos que acaba de llegar, mira la hoja y ve un proceso que tiene nombre desde hace más de treinta años. Martín **extrae** los datos, los **transforma** y los **carga** en otro lugar. Solo que lo hace a mano, sin registro y una vez por semana.

> **Imagínalo así.** Una panadería no vende el trigo como sale del campo. Lo compra (extraer), lo muele, lo amasa y lo hornea (transformar) y deja el pan en la vitrina (cargar). El cliente que entra solo ve el pan; no necesita saber de molinos. Y si un día el pan sale crudo, el panadero quiere saber en qué paso falló, no tirar la panadería entera.

**ETL** (*Extract, Transform, Load*, extraer, transformar y cargar) es el patrón que lleva datos desde los sistemas donde nacen hasta un lugar preparado para analizarlos, en tres pasos:

- **Extraer**: leer los datos del origen. En la tienda, la base de Diego Paz con `pedidos`, `detalle_pedido`, `pagos` y `clientes`. La regla de oro del capítulo 02 sigue vigente: leer sin tumbar al origen, de forma incremental cuando se pueda.
- **Transformar**: convertir las filas crudas en lo que el negocio necesita. Filtrar los pedidos que no son venta, unir cada línea con su producto, calcular `cantidad × precio_unitario`, limpiar las ciudades mal escritas, agregar por día y categoría.
- **Cargar**: escribir el resultado en el destino, un **almacén de datos** (*data warehouse*) donde lo consultan el tablero de Elena y las consultas de Martín.

Al conjunto de pasos encadenados que hace esto de forma automática se le llama **pipeline** (*data pipeline*, tubería de datos). Un pipeline corre solo, deja un registro de cada corrida y hace siempre lo mismo, cosa que la hoja de Martín no puede prometer.

En el ETL clásico, el que dominó desde los años noventa, la transformación ocurre **fuera del almacén**, en un servidor propio del proceso. Había una buena razón: el almacén era caro, el espacio en disco también, y nadie quería guardar ahí datos crudos que no se iban a consultar. Al almacén llegaba solo la tabla final, limpia y resumida. A veces se usaba un **área de preparación** (*staging area*), un espacio intermedio donde se dejaban las filas extraídas mientras se transformaban, pero se vaciaba después de cada corrida.

> **Laboratorio interactivo: Un pipeline armado con bloques: conecta extracción, transformaciones y carga, y mira los datos en cada paso**
>
> Ocho pedidos reales del 14 de octubre, entre ellos el 59521 de Renata Ortiz. El pipeline inicial corre, pero le falta un paso de negocio: córrelo y mira la cifra. Agrega el bloque que falta y prueba a ponerlo después de «Agrupar»: mira qué columna desaparece. Haz clic en cada bloque para ver sus filas. Al final, corre dos veces seguidas con cada modo de carga.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/04-etl-y-elt.html#04-lab-1

El laboratorio muestra dos cosas que vuelven a lo largo del curso. La primera: el orden de los pasos importa, porque cada transformación borra información que el paso siguiente podría necesitar. Después de agrupar ya no existe el estado de cada pedido, y filtrar por estado se vuelve imposible. La segunda: un pipeline que corre bien una vez puede dañar los datos la segunda vez. Eso se resuelve en la sección de idempotencia.

## ELT: cargar primero y transformar dentro del almacén

Entre 2012 y 2016 cambió la economía del almacén. Los almacenes en la nube separaron el **almacenamiento** (*storage*) del **cómputo** (*compute*): guardar un terabyte se volvió barato y la potencia para procesarlo se alquila por minutos, con tantas máquinas como haga falta. Si guardar es barato y el almacén procesa más rápido que un servidor ETL, ¿por qué transformar afuera?

Así se popularizó **ELT** (*Extract, Load, Transform*, extraer, cargar y transformar): se extraen los datos y se cargan **tal cual** en el almacén, en un esquema que suele llamarse `crudo` (*raw*), y después se transforman ahí mismo con SQL. Las letras son las mismas; lo que cambia es dónde se hace el trabajo y qué se guarda.

> **Imagínalo así.** Es la diferencia entre un restaurante que compra las verduras ya picadas y uno que compra la caja entera y la guarda en su cámara fría. El primero ocupa menos espacio, pero si mañana el chef quiere un corte distinto, tiene que volver al mercado. El segundo tiene la materia prima a mano: cambia el corte cuando quiere, sin salir de la cocina.

*Diagrama: **ETL frente a ELT en Tienda Ejemplo.** Arriba, ETL: la base de la tienda (ámbar) entrega los datos a un servidor ETL (morado), que los transforma en su memoria y carga en el almacén (azul) solo la tabla final `ventas_diarias`. Abajo, ELT: los datos viajan tal cual (flecha verde de ingesta) a un esquema crudo dentro del almacén, y el propio almacén los transforma con SQL hasta la misma tabla final. En los dos casos el tablero (rosa) lee lo mismo; la diferencia es dónde se trabajó y qué quedó guardado.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/04-etl-y-elt.html#04-diagrama-1))

Lo que gana ELT:

- **El crudo queda guardado.** Si Elena cambia una regla («los devueltos no cuentan desde el día del pedido, sino desde el día de la devolución»), se vuelve a transformar la historia desde `crudo`, sin molestar de nuevo a la base de Diego.
- **Una sola herramienta para transformar.** SQL, el idioma que Martín ya habla. Las transformaciones se pueden versionar, revisar y probar como código, que es el tema del capítulo 10 con dbt.
- **Escala con el almacén.** Si los datos crecen, se le dan más nodos al almacén; no hay un servidor intermedio que se vuelva cuello de botella.

Lo que cuesta:

- **El cómputo del almacén se paga.** En los almacenes en la nube cada transformación consume créditos o minutos de procesamiento. Un SQL mal escrito que se corre cada quince minutos puede ser la factura más alta del mes.
- **Los datos sensibles llegan crudos.** Si el origen tiene correos o documentos de identidad, en ELT esos datos entran al almacén antes de cualquier limpieza. Hay que decidir desde el primer día quién puede ver el esquema `crudo` (capítulo 12).

ETL sigue teniendo su lugar: cuando el destino no tiene un motor para transformar (por ejemplo, cargar un archivo en un sistema contable), cuando la ley o una política exige que ciertos datos nunca lleguen al almacén sin anonimizar, o cuando los volúmenes son tan chicos que un script basta. En la práctica, muchos equipos hacen una mezcla: una limpieza mínima al extraer (quitar columnas sensibles, normalizar formatos) y el resto en el almacén.

> **Laboratorio interactivo: ETL frente a ELT: dónde se hace el trabajo y cuánto tarda cada uno**
>
> Mueve el volumen de pedidos, el número de transformaciones y los nodos del almacén, y compara las dos barras. Después pulsa «Cambió una regla: recalcula un año» y mira qué le pasa al ETL, que nunca guardó el crudo.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/04-etl-y-elt.html#04-lab-2

### Práctica (en la terminal): El mismo resultado con ETL y con ELT

Vas a calcular las ventas netas por día de dos maneras: con un programa que transforma en Python y carga solo el resultado (ETL), y copiando las tablas crudas al almacén para transformarlas ahí con SQL (ELT). Usa la carpeta `datos-tienda` y el entorno virtual de los capítulos 02 y 03, que ya tiene `duckdb`; la base `tienda.db` debe estar recién creada, sin `--avanzar` (si avanzaste días en el capítulo 02, vuelve a crearla con `generar_tienda.py`).

```
"""ETL: extrae de la base de la tienda, transforma en Python y carga solo el resultado."""
import sqlite3
import time
from collections import defaultdict

import duckdb

ESTADOS_VENTA = {"pagado", "enviado", "entregado"}

# E: extraer del origen (una consulta de solo lectura a la base de la tienda)
t0 = time.perf_counter()
origen = sqlite3.connect("file:tienda.db?mode=ro", uri=True)
filas = origen.execute("""
    SELECT p.pedido_id, substr(p.creado_en, 1, 10), p.estado, d.cantidad, d.precio_unitario
    FROM pedidos p JOIN detalle_pedido d ON d.pedido_id = p.pedido_id""").fetchall()
origen.close()
t1 = time.perf_counter()

# T: transformar fuera del almacén, en la memoria de este programa
monto = defaultdict(float)
pedidos = defaultdict(set)
for pedido_id, dia, estado, cantidad, precio in filas:
    if estado in ESTADOS_VENTA:
        monto[dia] += cantidad * precio
        pedidos[dia].add(pedido_id)
tabla = [(dia, round(monto[dia], 2), len(pedidos[dia])) for dia in sorted(monto)]
t2 = time.perf_counter()

# L: cargar en el almacén solo la tabla final
alm = duckdb.connect("almacen.duckdb")
alm.execute("CREATE OR REPLACE TABLE ventas_diarias_etl "
            "(dia DATE, ventas_netas DECIMAL(12,2), pedidos INTEGER)")
alm.executemany("INSERT INTO ventas_diarias_etl VALUES (?, ?, ?)", tabla)
t3 = time.perf_counter()

total, n = alm.execute("SELECT SUM(ventas_netas), SUM(pedidos) FROM ventas_diarias_etl "
                       "WHERE dia BETWEEN '2026-10-01' AND '2026-10-31'").fetchone()
print(f"Extraer {t1 - t0:.2f} s | transformar {t2 - t1:.2f} s | cargar {t3 - t2:.2f} s")
print(f"{len(filas)} filas leídas, {len(tabla)} filas cargadas")
print(f"Octubre: US$ {total} en {n} pedidos")
```

```
"""ELT: copia las tablas crudas al almacén y transforma ahí, con SQL."""
import time

import duckdb

alm = duckdb.connect("almacen.duckdb")
alm.execute("INSTALL sqlite; LOAD sqlite;")
alm.execute("ATTACH 'tienda.db' AS tienda (TYPE sqlite, READ_ONLY)")

# E + L: copiar las tablas tal como están en el origen, sin cambiarlas
t0 = time.perf_counter()
alm.execute("CREATE SCHEMA IF NOT EXISTS crudo")
for tabla in ("pedidos", "detalle_pedido", "productos", "clientes"):
    alm.execute(f"CREATE OR REPLACE TABLE crudo.{tabla} AS SELECT * FROM tienda.{tabla}")
alm.execute("DETACH tienda")
t1 = time.perf_counter()

# T: transformar dentro del almacén, con su propio motor
alm.execute("""
    CREATE OR REPLACE TABLE ventas_diarias_elt AS
    SELECT CAST(p.creado_en AS TIMESTAMP)::DATE AS dia,
           CAST(SUM(d.cantidad * d.precio_unitario) AS DECIMAL(12,2)) AS ventas_netas,
           COUNT(DISTINCT p.pedido_id) AS pedidos
    FROM crudo.pedidos p JOIN crudo.detalle_pedido d ON d.pedido_id = p.pedido_id
    WHERE p.estado IN ('pagado', 'enviado', 'entregado')
    GROUP BY 1""")
t2 = time.perf_counter()

total, n = alm.execute("SELECT SUM(ventas_netas), SUM(pedidos) FROM ventas_diarias_elt "
                       "WHERE dia BETWEEN '2026-10-01' AND '2026-10-31'").fetchone()
filas = alm.execute("SELECT COUNT(*) FROM crudo.detalle_pedido").fetchone()[0]
print(f"Extraer y cargar {t1 - t0:.2f} s | transformar {t2 - t1:.2f} s")
print(f"{filas} líneas crudas guardadas en el almacén")
print(f"Octubre: US$ {total} en {n} pedidos")
```

1. Guarda el primer script como `etl.py` y el segundo como `elt.py` en `datos-tienda`. Activa el entorno y córrelos:

```
# Windows
cd $HOME\datos-tienda
.venv\Scripts\activate
python etl.py
python elt.py

# macOS y Linux
cd ~/datos-tienda
source .venv/bin/activate
python3 etl.py
python3 elt.py
```

2. Elena pide ahora las ventas de octubre por canal. Con ELT no hace falta volver al origen: la pregunta se responde con el crudo que ya está en el almacén. Guarda esto como `por_canal.py` y córrelo igual que los anteriores (`python por_canal.py` en Windows, `python3 por_canal.py` en macOS y Linux):

```
"""Una pregunta nueva, respondida con el crudo que ya está en el almacén."""
import duckdb

duckdb.connect("almacen.duckdb").sql("""
    SELECT p.canal, CAST(SUM(d.cantidad * d.precio_unitario) AS DECIMAL(12,2)) AS ventas
    FROM crudo.pedidos p JOIN crudo.detalle_pedido d ON d.pedido_id = p.pedido_id
    WHERE p.estado IN ('pagado', 'enviado', 'entregado')
      AND p.creado_en >= '2026-10-01' AND p.creado_en < '2026-11-01'
    GROUP BY p.canal ORDER BY p.canal""").show()
```

3. Piensa cómo responderías la misma pregunta con la tabla `ventas_diarias_etl`.

**Qué observar:** los dos programas dan **US$ 782.785,77 en 8.376 pedidos**, la cifra del tablero. El ETL leyó 114.112 líneas y cargó solo 304 filas, una por día: es liviano, pero ya no sabe nada del canal, y responder la nueva pregunta exige cambiar el programa y volver a leer la base de Diego. El ELT guardó las 114.112 líneas en `crudo`, y la pregunta por canal se contesta en una línea (app US$ 356.264,09, web US$ 426.521,68). Mira también los tiempos: en tu equipo la carga del ETL probablemente sea el paso más lento, aunque inserta muchas menos filas que el ELT. Los segundos exactos varían con cada computadora.

## Por lotes frente a en streaming: latencia, costo y complejidad

La segunda decisión es cada cuánto corre el pipeline. Elena hoy ve el tablero del día anterior, y está conforme. Pero el equipo de marketing quiere saber, durante la semana de descuentos del 19 al 25 de octubre, cuánto se está vendiendo **ahora**, para subir o bajar la publicidad sobre la marcha.

> **Imagínalo así.** El correo postal pasa una vez al día: junta todas las cartas y las entrega juntas. Es barato y casi nunca falla, pero una carta escrita a las ocho de la mañana llega al día siguiente. Un mensaje de chat llega en un segundo, pero necesita una red encendida todo el tiempo y un sistema que sepa qué hacer si dos mensajes llegan desordenados.

- **Por lotes** (*batch*): el pipeline procesa de una vez todo lo que se acumuló desde la última corrida, típicamente cada noche. Es lo que hacen los scripts de la práctica.
- **Micro-lotes** (*micro-batch*): lotes pequeños y frecuentes, cada cinco o quince minutos. Es el mismo código por lotes, corriendo muchas veces.
- **En streaming** (flujo continuo): cada evento (un pedido creado, un pago aprobado) se procesa en cuanto llega, en segundos o menos. Exige otras herramientas, como Kafka y Flink, que son el tema del capítulo 08.

La medida que las separa es la **latencia** (*latency*): el tiempo entre que algo pasa en el negocio y que aparece en el tablero. Pero la latencia baja tiene precio.

*Diagrama: **El mismo día de pedidos, procesado de tres maneras.** Cada punto ámbar es un pedido; los bloques morados son las corridas del pipeline. Por lotes, el pedido 59521 de Renata, creado a las 19:32, espera al proceso de las 02:00 y llega al tablero al día siguiente. En micro-lotes llega en el siguiente corte de quince minutos. En streaming, la línea morada no se apaga nunca y el pedido aparece segundos después. La tabla de abajo resume lo que se gana y lo que se paga en cada caso.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/04-etl-y-elt.html#04-diagrama-3))

Tres preguntas para decidir:

1. **¿Qué decisión se toma con el dato, y cada cuánto?** Si Elena decide el presupuesto una vez por semana, un tablero al segundo no cambia nada. Si un sistema bloquea pagos sospechosos, un día de atraso es inaceptable.
2. **¿Cuánto cuesta tener algo siempre encendido?** Un lote nocturno usa cómputo media hora; un proceso de streaming lo usa las veinticuatro horas, y alguien tiene que atenderlo de madrugada si se cae.
3. **¿Qué tan difícil es corregir?** En un lote, si algo salió mal, se arregla y se vuelve a correr la noche. En streaming hay que pensar en eventos que llegan tarde, desordenados o repetidos, y en un estado que se mantiene en memoria.

Una regla práctica que usan muchos equipos: empezar por lotes, bajar a micro-lotes cuando el negocio lo pida con una decisión concreta en la mano, y llegar a streaming solo cuando los minutos de atraso cuestan dinero. Para la semana de descuentos, Natalia propone micro-lotes cada quince minutos, con el mismo código del lote nocturno.

## Pasos idempotentes y cargas que se pueden repetir

Un pipeline va a fallar. La red se corta en la mitad de una carga, el almacén rechaza una conexión, alguien lo vuelve a lanzar a mano «por las dudas». La pregunta no es si se va a correr dos veces, sino qué pasa cuando ocurra.

> **Imagínalo así.** Apretar el botón del ascensor tres veces no trae tres ascensores: el ascensor ya sabe que alguien espera en ese piso, y repetir el pedido no cambia nada. En cambio, apretar tres veces «pagar» en una tienda mal hecha puede cobrarte tres veces. El primer botón es idempotente; el segundo, no.

Un paso es **idempotente** (*idempotent*) cuando correrlo una vez o diez veces con la misma entrada deja el destino en el mismo estado. Es la propiedad más importante de un pipeline, porque permite reintentar sin miedo y reprocesar el pasado cuando se corrige un error. Ya la viste en la ingesta del capítulo 02; ahora se aplica a la transformación y a la carga.

Las formas más comunes de lograrlo:

- **Reemplazar en lugar de agregar.** `CREATE OR REPLACE TABLE` reconstruye la tabla entera en cada corrida. Es simple y perfecto para tablas chicas, como `ventas_diarias`.
- **Reemplazar la partición.** Cuando la tabla es grande y cada corrida procesa un día, se borra ese día y se vuelve a escribir: `DELETE` del día más `INSERT` del día, **dentro de una misma transacción**, para que nadie vea la tabla a medias. Una **partición** (*partition*) es el trozo de la tabla que corresponde a un valor de una columna, como un día o un mes.
- **Fusionar por clave.** `MERGE` o `INSERT ... ON CONFLICT DO UPDATE` actualiza la fila si la clave ya existe y la inserta si no. A esta operación se le llama **upsert** (actualizar o insertar). Sirve cuando cada fila tiene una clave natural, como `pedido_id`.

Lo que **no** es idempotente: un `INSERT` sin más, que agrega otra copia en cada corrida, y cualquier paso que dependa de «ahora» (`now()`, «los pedidos de las últimas 24 horas»). Si el pipeline del lunes falla y se vuelve a correr el martes, «las últimas 24 horas» ya son otras. Por eso un pipeline bien hecho recibe la fecha que procesa como parámetro (`--dia 2026-10-14`) y no la calcula.

### Práctica (en la terminal): Corre dos veces la misma carga

Vas a cargar las ventas por categoría del 14 de octubre, el día del pedido de Renata, primero con un `INSERT` simple y después borrando y reescribiendo el día. Necesitas el almacén con el esquema `crudo` de la práctica anterior.

```
"""Carga las ventas de un día por categoría. Prueba los dos modos y córrelo dos veces."""
import argparse

import duckdb

p = argparse.ArgumentParser()
p.add_argument("--dia", default="2026-10-14")
p.add_argument("--modo", choices=["agregar", "reemplazar"], default="reemplazar")
a = p.parse_args()

alm = duckdb.connect("almacen.duckdb")
alm.execute("CREATE TABLE IF NOT EXISTS ventas_categoria_dia "
            "(dia DATE, categoria VARCHAR, ventas_netas DECIMAL(12,2), cargado_en TIMESTAMP)")
lote = """
    SELECT CAST(p.creado_en AS TIMESTAMP)::DATE, pr.categoria,
           CAST(SUM(d.cantidad * d.precio_unitario) AS DECIMAL(12,2)), now()
    FROM crudo.pedidos p
    JOIN crudo.detalle_pedido d ON d.pedido_id = p.pedido_id
    JOIN crudo.productos pr ON pr.producto_id = d.producto_id
    WHERE p.estado IN ('pagado', 'enviado', 'entregado')
      AND CAST(p.creado_en AS TIMESTAMP)::DATE = CAST(? AS DATE)
    GROUP BY 1, 2"""

if a.modo == "agregar":
    # No idempotente: cada corrida suma otra copia del día
    alm.execute(f"INSERT INTO ventas_categoria_dia {lote}", [a.dia])
else:
    # Idempotente: borra la partición del día y la vuelve a escribir, todo o nada
    alm.execute("BEGIN TRANSACTION")
    alm.execute("DELETE FROM ventas_categoria_dia WHERE dia = CAST(? AS DATE)", [a.dia])
    alm.execute(f"INSERT INTO ventas_categoria_dia {lote}", [a.dia])
    alm.execute("COMMIT")

filas, total = alm.execute("SELECT COUNT(*), SUM(ventas_netas) FROM ventas_categoria_dia "
                           "WHERE dia = CAST(? AS DATE)", [a.dia]).fetchone()
print(f"Modo {a.modo}: el {a.dia} tiene {filas} filas y US$ {total}")
```

1. Guarda el script como `cargar_dia.py` y córrelo cuatro veces, en este orden:

```
# Windows
python cargar_dia.py --modo agregar
python cargar_dia.py --modo agregar
python cargar_dia.py --modo reemplazar
python cargar_dia.py --modo reemplazar

# macOS y Linux
python3 cargar_dia.py --modo agregar
python3 cargar_dia.py --modo agregar
python3 cargar_dia.py --modo reemplazar
python3 cargar_dia.py --modo reemplazar
```

2. Prueba con otro día, por ejemplo `--dia 2026-10-21`, y vuelve a correr el 14: los demás días no se tocan.

**Qué observar:** con `agregar`, la primera corrida deja 6 filas (una por categoría) y US$ 18.885,50; la segunda, 12 filas y US$ 37.771,00: el día de Renata se vendió el doble sin que nadie comprara nada. La primera corrida con `reemplazar` borra las dos copias y deja otra vez 6 filas y US$ 18.885,50, y la segunda no cambia nada. Ese es el arreglo de un pipeline no idempotente: una corrida idempotente sobre el mismo día. Fíjate en que la columna `cargado_en` usa `now()`: es útil para auditar, pero por eso nunca debe usarse para decidir qué filas procesar.

> **Un caso real.** **La venta que se duplicó en la madrugada.** Un caso que se repite en equipos de comercio electrónico: el pipeline nocturno carga las ventas del día con un `INSERT`, falla después de escribir la mitad de las filas por un corte de red, y el orquestador lo reintenta automáticamente, como debe. Por la mañana el tablero muestra una venta récord que no existió, y alguien la presenta en la reunión antes de que nadie la revise. El arreglo nunca es «no reintentar»: los reintentos son necesarios. El arreglo es que la carga sea idempotente (reemplazar la partición del día dentro de una transacción) y que una prueba compare el total con otra fuente antes de publicar.

## Herramientas del mercado: de los ETL gráficos a los conectores administrados

Las herramientas para mover datos acompañaron los cambios del patrón. A noviembre de 2026, el mercado se reparte, a grandes rasgos, en cuatro familias. Se nombran como ejemplos públicos, no como recomendación.

| Familia | Qué hace | Ejemplos públicos |
|---|---|---|
| **ETL gráficos** | El pipeline se dibuja arrastrando cajas (leer, filtrar, unir, escribir) en una aplicación de escritorio o web, y corre en el servidor de la herramienta | Informatica PowerCenter, IBM DataStage, Microsoft SSIS, Pentaho Data Integration, Talend |
| **Servicios ETL de las nubes** | Lo mismo, como servicio administrado de una nube, con cómputo que se enciende por corrida | AWS Glue, Azure Data Factory, Google Cloud Data Fusion |
| **Conectores administrados (la E y la L)** | Un catálogo de cientos de **conectores** (*connectors*) ya hechos para bases, APIs de aplicaciones SaaS y archivos, que copian los datos crudos al almacén de forma incremental | Fivetran, Airbyte (de código abierto), Stitch |
| **Transformación dentro del almacén (la T)** | Transformaciones en SQL, versionadas, probadas y ordenadas como un grafo | dbt, SQLMesh, Dataform |

Un **conector** sabe hablar con un origen concreto: conoce sus tablas o sus *endpoints*, su paginación, sus límites de uso y cómo pedir solo lo nuevo. Escribir y mantener cien conectores es mucho trabajo, y por eso existen empresas que solo hacen eso. La pila moderna de ELT combina, en general, un conector administrado para la E y la L, un almacén en la nube y dbt para la T.

Detrás de cualquier herramienta están las mismas preguntas: ¿la carga es incremental?, ¿se puede repetir sin duplicar?, ¿qué pasa si el origen cambia una columna?, ¿dónde queda el registro de cada corrida? Una herramienta gráfica con un `INSERT` no idempotente tiene el mismo problema que un script. En este curso todo se hace con Python y SQL sobre DuckDB, para ver cada paso; lo aprendido se traslada a cualquiera de estas herramientas.

## El primer pipeline de la tienda: de la base de pedidos a una tabla de ventas

Con las piezas anteriores, Natalia arma el primer pipeline de Tienda Ejemplo. Elige ELT (la tienda quiere guardar el crudo y Martín escribe SQL), por lotes (Elena decide una vez al día), con cargas idempotentes y una prueba antes de publicar. Hoy es un script; en el capítulo 09 lo tomará un orquestador y en el capítulo 10 sus transformaciones pasarán a dbt.

*Diagrama: **El primer pipeline de la tienda, paso a paso.** Los participantes están arriba y el tiempo corre hacia abajo. ① El pipeline programado se conecta a la base de la tienda en modo de solo lectura. ② Copia las tablas tal cual al esquema `crudo` del almacén (flechas verdes: ingesta). ③ Dentro de una transacción, borra y reescribe las ventas del día (flecha morada: transformación idempotente). ④ Comprueba que las ventas cuadren con los pagos aprobados menos los reembolsos; si no cuadran, el pipeline falla y no publica. ⑤ y ⑥ El tablero consulta solo la tabla final (flechas rosas) y nunca toca la base de Diego. A la derecha, las fases.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/04-etl-y-elt.html#04-diagrama-2))

Los pasos, leídos como un contrato que el pipeline cumple en cada corrida:

1. **Extrae sin molestar.** Lee la base con una conexión de solo lectura, en horario de poco uso. Diego no se entera de que corrió.
2. **Guarda el crudo como llegó.** Las tablas `crudo.*` son una copia fiel del origen: sin filtros, sin limpiezas. Si mañana cambia una regla, se recalcula desde aquí.
3. **Transforma de forma idempotente.** Cada tabla final se reconstruye entera o se reemplaza por partición dentro de una transacción. Correr el pipeline dos veces da el mismo resultado.
4. **Verifica antes de servir.** La regla de negocio de la tienda da una prueba gratuita: las ventas netas de un período deben ser iguales a los pagos `aprobado` menos los `reembolsado` de esos pedidos. Si no cuadran, algo se rompió en el camino.
5. **Sirve solo tablas finales.** El tablero y Martín leen `ventas_diarias` y `ventas_categoria_dia`, nunca `crudo`.

La definición de la cifra vive ahora en un solo lugar, en el SQL de la transformación, y no en la memoria de Martín: suma de `cantidad × precio_unitario` de los pedidos creados en el período con estado `pagado`, `enviado` o `entregado`. Las trampas del capítulo 01, como sumar los pagos rechazados o los reembolsos, quedan escritas en el código y no se repiten cada lunes.

> **En la práctica.** **Lo primero que cambió para Martín.** El primer lunes con el pipeline, Martín no abrió la hoja de cálculo: consultó `ventas_categoria_dia` y tuvo la tabla en un minuto. El segundo lunes encontró algo mejor que hacer con sus tres horas: preguntarse por qué Electrónica creció tanto en octubre. Natalia, por su parte, dejó escrita en el repositorio la regla que no se negocia: «ninguna tabla final se carga con un `INSERT` suelto; se reemplaza la partición o se fusiona por clave». La regla salió de la práctica de este capítulo, el día que vio duplicarse las ventas del 14 de octubre en su propia computadora.

## La idea clave

ETL transforma antes de cargar, en un servidor propio, y guarda solo el resultado; ELT carga el crudo en el almacén y transforma ahí, con SQL, para poder recalcular sin volver al origen. Por lotes es barato y fácil de corregir, el streaming da segundos de latencia a cambio de costo y complejidad, y la frecuencia se elige por la decisión que se toma con el dato. Y cualquiera sea el patrón, cada paso debe ser idempotente: correrlo dos veces no puede cambiar el resultado.

## Pruébate

### Pruébate

- **¿Qué cambia entre ETL y ELT, si las letras son las mismas?**
  Respuesta: Dónde se hace la transformación y qué se guarda. En ETL se transforma fuera del almacén y solo se carga el resultado; en ELT se carga el crudo en el almacén y se transforma ahí, de modo que el crudo queda disponible para recalcular.
- **Elena cambia la definición de venta y pide recalcular todo el año. ¿Por qué con ELT no hace falta volver a leer la base de Diego?**
  Respuesta: Porque el crudo ya está en el esquema `crudo` del almacén; basta volver a correr la transformación sobre él.
- **Un pipeline carga las ventas del día con `INSERT INTO ventas SELECT ...` y el orquestador lo reintenta tras un fallo. ¿Qué puede pasar y cómo se arregla?**
  Respuesta: Puede duplicar las ventas del día. Se arregla reemplazando la partición (borrar el día e insertarlo dentro de una transacción) o fusionando por clave con `MERGE`.
- **¿Por qué un pipeline debe recibir la fecha que procesa como parámetro en lugar de usar «las últimas 24 horas»?**
  Respuesta: Porque «las últimas 24 horas» depende del momento en que corre: un reintento o un reproceso al día siguiente procesaría otro intervalo. Con la fecha como parámetro, cada corrida sobre el mismo día da el mismo resultado.
- **El equipo de marketing quiere ver las ventas de la semana de descuentos «en tiempo real». ¿Qué le preguntarías antes de construir un pipeline en streaming?**
  Respuesta: Qué decisión van a tomar con el dato y cada cuánto la toman. Si ajustan la publicidad cada hora, micro-lotes de quince minutos bastan y cuestan mucho menos que un proceso siempre encendido.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué insertar fila por fila con `executemany` suele ser mucho más lento que una carga masiva, aunque se escriban menos filas?
   Pista: busca «bulk load» y compara cuántas idas y vueltas y cuántas transacciones hace cada forma.
2. ¿Qué es el *reverse ETL* y por qué algunas empresas llevan datos del almacén de vuelta al CRM o a la herramienta de correo?
3. ¿Qué prometen las integraciones «Zero-ETL» que anuncian algunas nubes, y qué parte del trabajo de un pipeline siguen dejando sin hacer?
4. ¿En qué se diferencian `MERGE` del estándar SQL e `INSERT ... ON CONFLICT` de PostgreSQL, y qué problema de concurrencia tuvo `MERGE` en algunos motores?
   Pista: busca «MERGE race condition» en la documentación de tu motor.
5. ¿Qué es el modelo *Data Vault* de Dan Linstedt (*hubs*, *links* y *satellites*) y en qué capa de un pipeline ELT lo ponen quienes lo usan?

## Para saber más

### Para saber más

- [The Subsystems of ETL Revisited](https://www.kimballgroup.com/2007/10/subsystems-of-etl-revisited/) · Kimball Group, los 34 subsistemas de un ETL completo, en inglés
- [SQLite Extension de DuckDB](https://duckdb.org/docs/stable/core_extensions/sqlite) · documentación oficial de cómo leer una base SQLite desde DuckDB, en inglés
- [INSERT en DuckDB](https://duckdb.org/docs/stable/sql/statements/insert) · incluye INSERT OR REPLACE y ON CONFLICT, en inglés
- [Documentación de Airbyte](https://docs.airbyte.com/) · conectores de código abierto para la E y la L, en inglés
