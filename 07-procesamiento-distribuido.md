---
titulo: "Procesamiento distribuido: de MapReduce a Spark"
curso: "Ingeniería de datos"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/ingenieria-de-datos/07-procesamiento-distribuido.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Procesamiento distribuido: de MapReduce a Spark

*Cuando los datos no caben en una máquina, el trabajo se reparte entre muchas. Este capítulo explica cómo se reparte (de la idea de MapReduce de 2004 a Spark), por qué mover datos por la red es lo que cuesta y cuándo una sola máquina con DuckDB o Polars hace el mismo trabajo más rápido y más barato.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ingenieria-de-datos/07-procesamiento-distribuido.html.

Irene Castro, la científica de datos de Tienda Ejemplo, quiere pronosticar la demanda por categoría para la próxima temporada. Para entrenar necesita algo que el tablero no tiene: cada línea de cada pedido, de todos los meses, cruzada con el producto y el cliente. Y quiere probarlo con un escenario de crecimiento: diez veces más clientes y pedidos que hoy.

Un proveedor le recomendó «montar un clúster de Spark, que es lo que usan las empresas grandes». Natalia Herrera, antes de pedir presupuesto, hizo dos preguntas: ¿cuántos datos son de verdad? y ¿cuánto tarda hoy en una sola máquina? Este capítulo recorre las dos respuestas. La primera lleva a entender cómo se reparte un cálculo entre muchas computadoras. La segunda, a descubrir que muchas veces no hace falta.

## Cuándo una máquina no alcanza (y cuándo sí alcanza)

Un cálculo se queda corto en una máquina por una de tres razones: los datos no caben en su disco, el resultado intermedio no cabe en su memoria, o el cálculo tarda más de lo que el negocio puede esperar. Cuando pasa alguna de las tres, hay dos salidas.

> **Imagínalo así.** Una panadería que recibe un pedido diez veces más grande puede comprar un horno más grande o contratar diez panaderos con diez hornos. El horno grande es simple: una sola persona, una sola receta. Los diez panaderos pueden hacer mucho más, pero alguien tiene que repartir la masa, coordinar los tiempos y juntar el pan al final, y si uno se atrasa, el pedido entero espera.

- **Escalar verticalmente** (*scale up*): una máquina más grande, con más memoria, más núcleos y discos más rápidos. Sin cambios en el código.
- **Escalar horizontalmente** (*scale out*): muchas máquinas comunes trabajando juntas en un **clúster** (*cluster*, grupo de computadores que actúan como uno). Es lo que se llama **procesamiento distribuido** (*distributed processing*).

El procesamiento distribuido no es gratis. Los datos tienen que viajar por la red entre máquinas, que es cientos de veces más lenta que leer de la memoria. Alguna máquina va a fallar en la mitad del trabajo y hay que repetir su parte. Y alguien tiene que mantener el clúster encendido, actualizado y pagado.

Por eso la primera pregunta es de tamaño. La base completa de Tienda Ejemplo pesa unos 16 MB; con diez veces más pedidos, unos 160 MB, y en Parquet bastante menos. Una laptop actual tiene 16 GB de memoria: cien veces más. Mucho antes de que haga falta un clúster, el cuello de botella suele ser una consulta mal escrita o un formato de archivo que obliga a leerlo todo, temas de los capítulos 03 y 05.

Una regla práctica: si los datos que una consulta necesita de verdad (las columnas y filas que lee, no el tamaño total del lago) caben en el disco local de una máquina grande y el resultado intermedio cabe en su memoria o puede volcarse a disco, una sola máquina con un motor columnar suele ganar. El clúster se justifica con decenas de terabytes, con muchos trabajos en paralelo de muchos equipos, o cuando los datos ya viven repartidos en un lago y moverlos a una máquina cuesta más que procesarlos donde están.

## MapReduce y Hadoop: la idea de Google (2004)

A comienzos de los 2000, Google tenía que construir su índice de búsqueda con la web entera: miles de millones de páginas que no cabían en ninguna máquina. En 2004, Jeffrey Dean y Sanjay Ghemawat publicaron el artículo de **MapReduce**, un modelo de programación que reparte un cálculo entre miles de computadores baratos y se encarga solo de lo difícil: repartir, mover datos, reintentar lo que falla.

La idea es que casi cualquier cálculo sobre muchos datos se puede escribir con dos funciones:

- **Mapa** (*map*): se aplica a cada registro por separado y emite pares **clave y valor** (*key-value*). Para contar líneas de pedido por categoría, el mapa recibe una línea y emite `(Hogar, 1)`.
- **Reducción** (*reduce*): recibe todos los valores de una misma clave y los combina. La reducción de `Hogar` recibe `[1, 1, 1]` y emite `(Hogar, 3)`.

Como el mapa trata cada registro por su cuenta, puede correr en mil máquinas a la vez, cada una sobre su trozo de datos, sin hablar con las demás. Como la reducción trata cada clave por su cuenta, también. El problema está en el medio: los pares `(Hogar, 1)` salieron de todas las máquinas, y la reducción de `Hogar` necesita tenerlos juntos.

Esa fase del medio se llama **shuffle** (*barajar*, redistribución): cada máquina ordena sus pares por clave, los escribe en disco y los envía por la red a la máquina que reduce esa clave. Es la única fase que necesita la red, y por eso es la cara.

*Diagrama: **Un trabajo MapReduce que cuenta líneas por categoría.** De izquierda a derecha: tres bloques de la entrada (azul, almacenamiento), tres tareas de mapa que emiten pares `(categoría, 1)` en su propio nodo, la fase de shuffle en el recuadro rojo punteado, donde cada par cruza la red hacia el nodo que reduce su clave según el hash de la clave, dos tareas de reducción que suman y los archivos de salida. Fíjate en que solo las flechas rojas cruzan entre máquinas: mapa y reducción trabajan en local.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/07-procesamiento-distribuido.html#07-diagrama-1))

Para que la máquina que reduce sepa qué claves le tocan, se usa una **función hash** (*hash function*): convierte la clave en un número, y el resto de dividirlo por el número de reductores dice a cuál va. Todas las filas de `Hogar` dan el mismo número, así que todas llegan al mismo lugar.

La versión de código abierto llegó en 2006 con **Hadoop**, impulsado por Yahoo: un sistema de archivos distribuido (HDFS) para guardar los bloques en muchas máquinas, el motor MapReduce para procesarlos y, desde 2013, un administrador de recursos del clúster (YARN). Durante una década, «big data» fue casi sinónimo de Hadoop.

MapReduce tenía dos límites. Escribía en disco al final de cada fase, así que un cálculo de diez pasos leía y escribía el disco diez veces. Y escribir cualquier cosa, hasta un simple `GROUP BY`, exigía programar las funciones en Java. Hive (2010) agregó SQL sobre Hadoop, pero cada consulta seguía siendo una cadena de trabajos MapReduce con el disco de por medio.

## Spark: DataFrames, evaluación perezosa y el plan de ejecución

**Apache Spark** nació en 2009 en el laboratorio AMPLab de la Universidad de California en Berkeley, con una idea: guardar los resultados intermedios en la memoria de las máquinas en lugar de en disco. En 2014 salió su primera versión estable y se volvió el motor de procesamiento distribuido más usado; a noviembre de 2026 sigue siéndolo, con servicios administrados en todas las nubes y en plataformas como Databricks.

Spark se programa en Python (PySpark), Scala, Java, R o SQL, sobre una estructura llamada **DataFrame**: una tabla con columnas con nombre y tipo, como la de pandas, pero repartida en trozos entre las máquinas del clúster. Cada trozo es una **partición** (*partition*).

### La evaluación perezosa

Lo que más sorprende al empezar con Spark es que la mayoría de las líneas no hacen nada. Cuando escribes `pedidos.filter(...)` o `detalle.join(productos, ...)`, Spark no lee ni filtra ni une: anota la operación en un plan. Esas operaciones se llaman **transformaciones** (*transformations*). Solo cuando pides un resultado (escribir un archivo, contar filas, mostrar las primeras diez) se ejecuta todo junto. Esas operaciones se llaman **acciones** (*actions*). A esta forma de trabajar se le llama **evaluación perezosa** (*lazy evaluation*).

> **Imagínalo así.** Es como dictarle a un mesero el pedido de toda la mesa antes de que vaya a la cocina, en lugar de mandarlo plato por plato. Con el pedido completo en la mano, la cocina puede organizarse: hacer las dos ensaladas juntas, no encender la parrilla si nadie pidió carne y sacar los platos en el orden que conviene.

Con el plan completo, el **optimizador** de Spark (se llama Catalyst) lo reescribe antes de ejecutarlo. Algunas de sus reglas:

- **Leer solo las columnas que se usan** (*projection pushdown*): si la consulta usa cuatro columnas de un Parquet de cinco, lee cuatro.
- **Filtrar en la lectura** (*predicate pushdown*): el filtro `estado IN ('pagado', 'enviado', 'entregado')` baja hasta el lector de archivos, que se salta los grupos de filas cuyas estadísticas dicen que no hay nada que buscar (lo viste en el capítulo 03).
- **Elegir cómo unir**: por difusión o por partición, según el tamaño de cada tabla (más abajo).

### Del plan a las etapas y las tareas

El plan optimizado se convierte en un **plan físico** (*physical plan*), que Spark corta en **etapas** (*stages*) en cada punto donde hace falta un shuffle. Dentro de una etapa todo corre en paralelo sin red: leer, filtrar, sumar dentro de cada partición. Entre etapas, los datos se redistribuyen. Cada etapa se divide en **tareas** (*tasks*), una por partición.

Las transformaciones que no necesitan datos de otras particiones (filtrar, calcular una columna) se llaman **estrechas** (*narrow*); las que sí los necesitan (agrupar, unir, ordenar) se llaman **anchas** (*wide*) y son las que provocan un shuffle.

Quien reparte el trabajo es el **driver** (conductor), el proceso que guarda el plan, reparte las tareas y reintenta las que fallan. Quienes trabajan son los **ejecutores** (*executors*), procesos en cada máquina del clúster que corren varias tareas a la vez, una por núcleo.

*Diagrama: **Cómo Spark convierte el código en trabajo.** Arriba, las cuatro transformaciones solo se anotan; la acción, en rosa, dispara la ejecución. En el medio, el plan físico del optimizador, cortado en dos etapas moradas por el shuffle (flecha roja): la primera lee solo las columnas necesarias, filtra en la lectura y suma dentro de cada partición; la segunda recibe las sumas parciales y escribe el total. Abajo, el clúster: el driver, que planifica, y tres ejecutores, cada uno con dos particiones y dos tareas a la vez.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/07-procesamiento-distribuido.html#07-diagrama-2))

Si un ejecutor se cae a la mitad, el driver vuelve a lanzar sus tareas en otro. Puede hacerlo porque cada partición se puede recalcular desde su origen siguiendo el plan: Spark guarda la receta, no solo el resultado.

### Práctica (en la terminal): El plan antes de correr, en una sola máquina

Vas a crear una versión diez veces más grande de la tienda, pasarla a Parquet y calcular las ventas netas por mes y categoría con tres herramientas: pandas, que ejecuta cada línea en el momento, y Polars y DuckDB, que arman un plan primero. Usa la carpeta `datos-tienda` y su entorno virtual, y agrega `pandas` y `polars`:

```
# Windows
cd $HOME\datos-tienda
.venv\Scripts\activate
pip install duckdb pyarrow pandas polars
python generar_tienda.py --escala 10 --carpeta grande

# macOS y Linux
cd ~/datos-tienda
source .venv/bin/activate
pip install duckdb pyarrow pandas polars
python3 generar_tienda.py --escala 10 --carpeta grande
```

El último comando tarda cerca de un minuto y crea `grande/tienda.db` con unos 650.000 pedidos, sin tocar tu `tienda.db` de siempre. Guarda este programa como `una_maquina.py`:

```
"""Una máquina contra 1,1 millones de líneas.

Exporta la tienda grande a Parquet y calcula las ventas netas por mes y categoría
con pandas, Polars y DuckDB. Muestra el plan de Polars y de DuckDB antes de correr.
"""
import sys
import time
from pathlib import Path
import duckdb
import pandas as pd
import polars as pl

sys.stdout.reconfigure(encoding="utf-8")  # para que la consola de Windows muestre los símbolos del plan
LAGO = Path("grande/lago")
ESTADOS = ["pagado", "enviado", "entregado"]

if not (LAGO / "detalle_pedido.parquet").exists():
    LAGO.mkdir(parents=True, exist_ok=True)
    con = duckdb.connect()
    con.sql("INSTALL sqlite; LOAD sqlite; ATTACH 'grande/tienda.db' AS t (TYPE sqlite, READ_ONLY)")
    for tabla in ["pedidos", "detalle_pedido", "productos"]:
        con.sql(f"COPY t.{tabla} TO '{LAGO / tabla}.parquet' (FORMAT parquet)")
    con.close()

def medir(nombre, funcion):
    inicio = time.perf_counter()
    resultado = funcion()
    cifra = f"{resultado:,.2f}".replace(",", " ").replace(".", ",").replace(" ", ".")
    print(f"{nombre:8} {time.perf_counter() - inicio:6.2f} s   ventas netas de octubre: US$ {cifra}")

def con_pandas():
    p = pd.read_parquet(LAGO / "pedidos.parquet")
    d = pd.read_parquet(LAGO / "detalle_pedido.parquet")
    pr = pd.read_parquet(LAGO / "productos.parquet")
    t = d.merge(p, on="pedido_id").merge(pr, on="producto_id")
    t = t[t.estado.isin(ESTADOS)]
    t["mes"] = t.creado_en.str[:7]
    t["venta"] = t.cantidad * t.precio_unitario.astype(float)
    tabla = t.groupby(["mes", "categoria"]).venta.sum()
    return tabla.loc["2026-10"].sum()

def consulta_polars():
    p = pl.scan_parquet(LAGO / "pedidos.parquet")
    d = pl.scan_parquet(LAGO / "detalle_pedido.parquet")
    pr = pl.scan_parquet(LAGO / "productos.parquet")
    return (d.join(p, on="pedido_id").join(pr, on="producto_id")
            .filter(pl.col("estado").is_in(ESTADOS))
            .with_columns(mes=pl.col("creado_en").str.slice(0, 7),
                          venta=pl.col("cantidad") * pl.col("precio_unitario").cast(pl.Float64))
            .group_by("mes", "categoria").agg(pl.col("venta").sum()))

def con_polars():
    tabla = consulta_polars().collect()
    return tabla.filter(pl.col("mes") == "2026-10")["venta"].sum()

SQL = f"""
SELECT substr(p.creado_en, 1, 7) AS mes, pr.categoria,
       SUM(d.cantidad * d.precio_unitario) AS venta
FROM '{LAGO}/detalle_pedido.parquet' d
JOIN '{LAGO}/pedidos.parquet' p USING (pedido_id)
JOIN '{LAGO}/productos.parquet' pr USING (producto_id)
WHERE p.estado IN ('pagado', 'enviado', 'entregado')
GROUP BY ALL"""

def con_duckdb():
    tabla = duckdb.sql(SQL)
    return float(duckdb.sql("SELECT SUM(venta) FROM tabla WHERE mes = '2026-10'").fetchall()[0][0])

print("PLAN DE POLARS (perezoso: todavía no leyó nada)")
print(consulta_polars().explain())
print("\nPLAN DE DUCKDB")
print(duckdb.sql("EXPLAIN " + SQL).fetchall()[0][1])
print()
for nombre, f in [("pandas", con_pandas), ("Polars", con_polars), ("DuckDB", con_duckdb)]:
    medir(nombre, f)
```

```
# Windows
python una_maquina.py

# macOS y Linux
python3 una_maquina.py
```

1. En el plan de Polars, busca las líneas `PROJECT 3/6 COLUMNS` y `SELECTION` debajo de `pedidos.parquet`.
2. En el plan de DuckDB, busca el recuadro `Parquet Scan` de pedidos y su línea `Filters`.
3. Compara los tres tiempos y las tres cifras. Corre el programa una segunda vez: ya no exporta el Parquet.

**Qué observar:** las dos herramientas perezosas muestran su plan sin haber leído un solo dato, y los dos planes hicieron lo mismo que Catalyst en Spark: de `pedidos` leen solo 3 de sus 6 columnas y el filtro de estado bajó hasta la lectura del archivo. Las tres herramientas dan la misma cifra (unos US$ 8,1 millones para octubre en la tienda diez veces más grande) sobre 1,1 millones de líneas, y las tres tardan menos de un par de segundos en una laptop; Polars y DuckDB, varias veces menos que pandas. Tus tiempos serán otros según tu equipo; el orden suele repetirse. Esa es la respuesta a la pregunta de Natalia: para estos datos no hace falta un clúster.

## Particiones, *shuffle* y datos desbalanceados

En un trabajo distribuido, cada partición la procesa una tarea, y las tareas corren en paralelo. De ahí salen las dos reglas que explican casi todos los problemas de rendimiento de Spark: el trabajo dura lo que dura la tarea más lenta, y el shuffle es lo que más cuesta.

> **Laboratorio interactivo: Un trabajo repartido entre nodos: mapa, shuffle y reducción**
>
> Cada punto es una línea de `detalle_pedido`, con el color de la categoría de su producto. Elige cuántos nodos tiene el clúster y pulsa «Correr el trabajo» o avanza «Paso a paso»: mira qué filas cruzan la red en el shuffle y cuáles se quedan en su nodo. Después activa «Combinar en el mapa» y compara cuántas cosas viajan. Prueba con 6 nodos: ¿todos reciben una categoría?
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/07-procesamiento-distribuido.html#07-lab-1

El laboratorio muestra una optimización que Spark aplica sola en las agregaciones: **combinar en el mapa** (*map-side combine*). Antes de enviar nada, cada nodo suma sus propias filas de `Hogar` y manda una sola cifra parcial. El resultado es el mismo y por la red viaja una cifra por categoría y por nodo en lugar de miles de filas. Por eso un `SUM` o un `COUNT` distribuidos son baratos, y un `COUNT(DISTINCT cliente_id)` o una unión, que no se pueden resumir antes de mover, son caros.

El número de particiones también importa. Muy pocas, y algunos núcleos se quedan sin trabajo. Demasiadas, y el costo de crear y coordinar miles de tareas diminutas supera al trabajo útil. Spark usa por defecto 200 particiones después de un shuffle, un valor que casi nunca es el correcto para un trabajo concreto; las versiones recientes lo ajustan en tiempo de ejecución, como verás enseguida.

### La clave desbalanceada

Todas las filas de una misma clave van a la misma partición. Si una clave tiene muchas más filas que las demás, su partición es enorme y su tarea tarda mucho más que el resto. Es el **desbalance de datos** (*data skew*), el problema más común y más frustrante del procesamiento distribuido: el trabajo va al 99 % durante una hora, esperando a una sola tarea.

> **Imagínalo así.** Es la fila del supermercado donde una sola persona trae tres carritos llenos. Las otras cajas terminaron y sus cajeros esperan con los brazos cruzados, y abrir más cajas no ayuda: los tres carritos siguen en una sola caja.

En Tienda Ejemplo, Natalia lo vería al unir los pedidos con los eventos de la app: los visitantes que navegan sin iniciar sesión llegan con `cliente_id = 0`, y en una semana de descuentos pueden ser la mitad de los eventos. Otros desbalances típicos son los valores nulos (todos los `NULL` van juntos), un cliente corporativo con miles de pedidos o la ciudad más grande del país.

> **Laboratorio interactivo: Una clave desbalanceada retrasa a todos**
>
> Seis nodos agrupan seis millones de eventos de la app por `cliente_id`. Sube el porcentaje de eventos con `cliente_id = 0` y pulsa «Correr la agregación»: mira cuánto tarda el nodo que los recibe y cuánto esperan los demás. Después prueba los dos remedios, salar la clave o dejar que la ejecución adaptativa parta la partición grande, y compara la duración y el tiempo ocioso del clúster.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/07-procesamiento-distribuido.html#07-lab-2

Los remedios, de más simple a más trabajoso:

- **Filtrar o tratar aparte la clave problemática.** Si los eventos sin sesión no sirven para la unión con clientes, se filtran antes; si sirven, se procesan por separado y se juntan al final.
- **Ejecución adaptativa** (*Adaptive Query Execution*, AQE): desde Spark 3, el motor mide el tamaño real de las particiones después de cada shuffle y, si una es mucho más grande que la mediana, la parte en trozos. Está activada por defecto desde Spark 3.2 y resuelve muchos casos sin tocar el código.
- **Salar la clave** (*salting*): se le agrega a la clave un número al azar del 0 al N−1 (`0-3`, `0-5`), la agregación se hace por la clave salada, repartida en N particiones, y un segundo paso pequeño suma los N resultados parciales de cada clave original.

### Práctica (en la terminal): ¿Cómo quedaría repartido? Particiones, desbalance y sal

Vas a simular el shuffle de Spark con DuckDB: cada línea de la tienda grande va a la partición `hash(clave) % 8`, y el programa cuenta cuántas líneas recibe cada una de las 8 particiones según la clave elegida. Necesitas los archivos Parquet de la práctica anterior en `grande/lago`. Guarda esto como `particiones.py` en `datos-tienda`:

```
"""¿Cómo quedarían repartidas las filas en 8 particiones?

Simula el shuffle de Spark: cada línea va a la partición hash(clave) % 8.
"""
import duckdb

LINEAS = """(SELECT d.*, p.canal, p.cliente_id, pr.categoria
  FROM 'grande/lago/detalle_pedido.parquet' d
  JOIN 'grande/lago/pedidos.parquet' p USING (pedido_id)
  JOIN 'grande/lago/productos.parquet' pr USING (producto_id))"""

def repartir(nombre, clave):
    filas = duckdb.sql(f"""
        SELECT hash({clave}) % 8 AS particion, COUNT(*) AS n
        FROM {LINEAS} GROUP BY 1 ORDER BY 1""").fetchall()
    n = dict(filas)
    cuentas = [n.get(i, 0) for i in range(8)]
    vacias = cuentas.count(0)
    print(f"{nombre:28} máx {max(cuentas):>9,}  mín {min(cuentas):>9,}  vacías {vacias}"
          .replace(",", "."))
    print("   " + " ".join(f"{c // 10_000:>3}" for c in cuentas), " (decenas de miles por partición)")

repartir("por pedido_id", "pedido_id")
repartir("por cliente_id", "cliente_id")
repartir("por categoria (6 valores)", "categoria")
repartir("por canal (2 valores)", "canal")
repartir("por canal con sal de 0 a 7", "canal || '-' || (pedido_id % 8)")
```

```
# Windows
python particiones.py

# macOS y Linux
python3 particiones.py
```

1. Compara la línea de `pedido_id` con la de `categoria`: el máximo, el mínimo y las particiones vacías.
2. Mira la de `canal`: solo hay dos valores, `web` y `app`.
3. Mira la última, con la sal: el canal sigue siendo la clave, pero ahora con 16 sub-claves.

**Qué observar:** con claves de muchos valores (`pedido_id`, `cliente_id`) las 8 particiones quedan casi iguales, unas 143.000 líneas cada una. Con `categoria`, solo 6 valores, el hash deja varias particiones vacías y una con cientos de miles de líneas: dos o tres categorías cayeron en la misma. Con `canal`, 6 de las 8 quedan vacías: un clúster de 8 nodos trabajaría como uno de 2. La sal reparte mucho mejor, aunque no perfecto: con pocas sub-claves el hash todavía puede juntar dos en la misma partición. Los números exactos pueden cambiar con otra versión de DuckDB, porque cada motor usa su propia función hash; el patrón no cambia.

## Uniones distribuidas: por difusión o por partición

Unir dos tablas en un clúster plantea un problema: la línea de un pedido y la fila de su producto pueden estar en máquinas distintas. Para unirlas, tienen que encontrarse en la misma. Hay dos maneras de lograrlo.

> **Imagínalo así.** Para que cada mesero de un salón grande sepa el precio de los platos, puedes darle a cada uno una copia de la carta, que es una hoja. Pero si lo que necesitan es cruzar dos listas largas, la de reservas y la de pedidos especiales, no puedes fotocopiar ninguna para todos: hay que repartirlas por número de mesa, para que cada mesero reciba solo las de sus mesas.

- **Unión por difusión** (*broadcast join*): si una de las tablas es pequeña, como `productos` con sus 200 filas, se copia entera a todos los ejecutores. La tabla grande no se mueve: cada ejecutor une sus propias particiones con su copia. Por la red viaja la tabla pequeña multiplicada por el número de ejecutores, casi nada.
- **Unión por partición** (*shuffle join*, y en su versión más común *sort-merge join*): si las dos tablas son grandes, como `pedidos` y `detalle_pedido` con diez veces más datos, las dos se reparten por la clave de unión (`pedido_id`), de modo que las filas del mismo pedido terminen en la misma máquina; ahí se ordenan y se cruzan. Por la red viajan casi las dos tablas completas.

*Diagrama: **Dos formas de unir en un clúster.** A la izquierda, por difusión: la tabla `productos` (azul, arriba) se copia a los tres nodos y cada uno une su parte de `detalle_pedido` en local, sin mover la tabla grande. A la derecha, por partición: `pedidos` y `detalle_pedido` se reparten por `pedido_id` (flechas rojas, la red) y cada nodo recibe un tramo de claves de las dos tablas, lo ordena y lo cruza. Abajo de cada panel, cuánto viaja por la red y cuándo conviene.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/07-procesamiento-distribuido.html#07-diagrama-3))

Spark elige la difusión de forma automática cuando estima que una tabla pesa menos de un umbral, que por defecto es de 10 MB (la opción `spark.sql.autoBroadcastJoinThreshold`). Dos errores son comunes. Uno: una dimensión de 50 MB que cabría holgada en memoria se une por partición porque supera el umbral, y la tabla grande viaja entera sin necesidad; una pista en la consulta (`/*+ BROADCAST(clientes) */`) lo corrige. El otro: forzar la difusión de una tabla que no es tan pequeña, que se copia a cada ejecutor y lo deja sin memoria.

> **Laboratorio interactivo: ¿Difusión o partición?**
>
> Mueve el tamaño de la tabla pequeña, de un catálogo como `productos` a una tabla de varios gigabytes, y el de la tabla grande. Mira cuántos datos viajan por la red con cada estrategia, cuál elige el optimizador con su umbral de 10 MB y qué pasa si fuerzas la difusión de una tabla que no cabe en memoria.
>
> Clúster de ejemplo: 20 ejecutores con 4 GB de memoria disponible para la unión cada uno. Umbral de difusión automática: 10 MB, el valor por defecto de Spark.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/07-procesamiento-distribuido.html#07-lab-3

## Alternativas de una sola máquina: DuckDB y Polars

La práctica de este capítulo dio una pista: muchas consultas que hace diez años exigían un clúster hoy corren en una laptop. Lo que cambió no fue solo el hardware (memorias de decenas de gigabytes y discos de estado sólido), sino los motores.

- **DuckDB**: una base de datos analítica que corre dentro de tu programa, sin servidor, como SQLite pero pensada para consultas analíticas. Guarda y procesa por columnas, ejecuta las operaciones sobre bloques de miles de valores a la vez (**ejecución vectorizada**, *vectorized execution*) usando todos los núcleos, lee Parquet, CSV y bases SQLite o PostgreSQL directamente y, si un resultado intermedio no cabe en la memoria, lo vuelca a disco en lugar de fallar.
- **Polars**: una biblioteca de DataFrames escrita en Rust, con una API en Python parecida a la de pandas pero con evaluación perezosa y un optimizador como el de Spark. Usa el formato de memoria de Apache Arrow y también procesa en paralelo con todos los núcleos.

Los dos aplican, en una sola máquina, las mismas ideas de este capítulo: un plan que se optimiza antes de correr, leer solo las columnas necesarias, filtrar en la lectura, dividir los datos en trozos y procesarlos en paralelo. Lo que se ahorran es la parte cara del procesamiento distribuido: no hay red, no hay shuffle entre máquinas, no hay un clúster que mantener ni un driver que coordine.

|  | Una máquina (DuckDB, Polars) | Clúster (Spark) |
|---|---|---|
| Datos cómodos | hasta cientos de GB, más si la consulta lee poco | de cientos de GB a petabytes |
| Arranque | milisegundos | de segundos a minutos (pedir ejecutores) |
| Fallas | si se cae, se repite todo | reintenta solo las tareas perdidas |
| Operación | una biblioteca de Python | un clúster o un servicio administrado |
| Costo | la máquina que ya tienes | máquinas por hora, aunque estén ociosas |

La decisión no es de moda sino de números. Mide el tamaño de lo que tus consultas leen y el tiempo que tardan en una máquina buena; si no alcanza, el procesamiento distribuido es la herramienta correcta, y ya sabes qué vigilar: el shuffle, el desbalance y las uniones.

> **Un caso real.** **El clúster que se apagó.** Un equipo de datos de una empresa de comercio electrónico de tamaño medio mantenía un clúster de Spark para sus transformaciones nocturnas. Al revisar los registros de un trimestre, notaron que la tabla más grande que leía cualquier trabajo, ya filtrada por fecha y columnas, tenía unos 40 GB, y que la mayor parte del tiempo de cada trabajo se iba en pedir y arrancar ejecutores. Movieron las transformaciones a DuckDB en una sola máquina grande, programadas por el mismo orquestador: la corrida nocturna pasó de cerca de una hora a unos minutos y el costo mensual bajó a una fracción. Dejaron Spark para el único trabajo que sí lo necesitaba: el reproceso anual de todo el historial de eventos de la app, decenas de terabytes. Casos parecidos se cuentan con frecuencia en conferencias y blogs técnicos desde 2023; la lección no es «Spark sobra», sino medir antes de elegir.

> **En la práctica.** **La respuesta a Irene.** Natalia le mostró a Irene la práctica de este capítulo: las ventas por mes y categoría de la tienda diez veces más grande, en menos de un segundo con Polars. Irene armó su conjunto de entrenamiento con DuckDB sobre los Parquet del lago, sin pedir presupuesto. Natalia dejó escrita una regla para la plataforma: «antes de proponer un clúster, se mide el tamaño de lo que lee la consulta y el tiempo en una máquina». Y anotó cuándo volvería a preguntar: si los eventos de la app, que todavía no entran a la plataforma, llegan como se espera con el streaming del capítulo 08, en un año serán varios terabytes al mes. Ese día, el capítulo 07 vuelve a servir.

## La idea clave

Para procesar más datos de los que caben en una máquina, el trabajo se divide en particiones que se procesan en paralelo, y los datos se redistribuyen solo cuando una operación necesita juntar las filas de una misma clave: ese shuffle es lo que cuesta. Por eso las agregaciones se combinan antes de mover, las tablas pequeñas se difunden en lugar de repartirse y las claves desbalanceadas se salan o se tratan aparte. Y antes de todo eso, se mide: con DuckDB o Polars, una sola máquina hace hoy mucho de lo que antes exigía un clúster.

## Pruébate

### Pruébate

- **¿Por qué un `SUM(venta)` por categoría distribuido es barato y un `COUNT(DISTINCT cliente_id)` es caro?**
  Respuesta: Porque la suma se puede combinar en el mapa: cada nodo suma sus filas y por la red viaja una cifra por clave. Para contar valores distintos hay que mover los valores mismos, porque dos nodos pueden tener el mismo cliente.
- **En Spark, escribes cinco líneas de transformaciones sobre un DataFrame y el programa termina en un milisegundo. ¿Qué pasó?**
  Respuesta: Nada se ejecutó: las transformaciones son perezosas y solo se anotan en el plan. El trabajo corre recién cuando una acción (escribir, contar, mostrar) pide un resultado.
- **Un trabajo de 200 tareas lleva una hora en 199 de 200. ¿Qué sospechas y qué haces?**
  Respuesta: Una clave desbalanceada: una partición mucho más grande que las demás. Se revisa la distribución de la clave y se filtra o trata aparte el valor dominante (nulos, un cliente genérico), se activa la ejecución adaptativa o se sala la clave.
- **¿Qué estrategia de unión conviene para unir `detalle_pedido` con `productos`, y cuál para unir `pedidos` con `detalle_pedido` en la tienda diez veces más grande en un clúster?**
  Respuesta: Con `productos`, por difusión: es una tabla pequeña que se copia a cada ejecutor. Entre `pedidos` y `detalle_pedido`, por partición: las dos son grandes y se reparten por `pedido_id`.
- **¿Por qué agregar más nodos no acelera una agregación por `canal` en la tienda?**
  Respuesta: Porque `canal` tiene solo dos valores: todas las filas van a lo sumo a dos particiones y el resto de los nodos se queda sin trabajo. El paralelismo útil está limitado por el número de claves.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es HDFS y por qué guarda cada bloque en tres máquinas distintas?
   Pista: busca «HDFS replication factor» y «rack awareness».
2. ¿Qué es Apache Arrow y por qué Polars, DuckDB y Spark lo usan para pasarse datos sin copiarlos?
   Pista: busca «Arrow columnar format zero-copy».
3. ¿Qué es la ejecución especulativa de Spark y qué problema de las tareas lentas intenta resolver?
   Pista: busca «spark.speculation straggler».
4. ¿Cómo funciona por dentro una unión por hash (*hash join*) y en qué se diferencia de la unión por ordenamiento y mezcla?
5. ¿Por qué Spark corre sobre la máquina virtual de Java y qué problemas trae el recolector de basura (*garbage collector*) en trabajos con mucha memoria?
   Pista: busca «Project Tungsten off-heap memory».

## Para saber más

### Para saber más

- [MapReduce: Simplified Data Processing on Large Clusters](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/) · el artículo de Dean y Ghemawat (2004), en inglés
- [Spark SQL: ajuste de rendimiento](https://spark.apache.org/docs/latest/sql-performance-tuning.html) · documentación oficial: difusión, AQE y desbalance, en inglés
- [Polars: la API perezosa](https://docs.pola.rs/user-guide/lazy/) · documentación oficial, en inglés
- [DuckDB: guía de rendimiento](https://duckdb.org/docs/stable/guides/performance/overview) · documentación oficial, en inglés
