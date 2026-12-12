---
titulo: "Data lake, lakehouse y arquitectura medallón"
curso: "Ingeniería de datos"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/ingenieria-de-datos/06-data-lake-y-lakehouse.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Data lake, lakehouse y arquitectura medallón

*Irene quiere los clics de la app y las fotos de los productos para su modelo de demanda, y nada de eso cabe en la estrella del almacén. Este capítulo arma el lago de Tienda Ejemplo en archivos baratos, lo ordena en capas bronce, plata y oro para que no se vuelva un pantano, y le suma transacciones y viaje en el tiempo con los formatos de tabla.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ingenieria-de-datos/06-data-lake-y-lakehouse.html.

## El *data lake*: almacenamiento de objetos y esquema al leer

Irene Castro, la científica de datos de la tienda, le pidió a Natalia Herrera tres cosas para pronosticar la demanda por categoría: todos los pedidos con su detalle, los eventos de la app (qué productos mira cada cliente antes de comprar) y las fotos de los productos. El almacén del capítulo 05 tiene lo primero, bien ordenado. Los eventos de la app son millones de filas por mes con campos que cambian en cada versión de la app. Y las fotos no son filas de nada.

> **Imagínalo así.** Un almacén de datos es una biblioteca: cada libro se cataloga antes de entrar, tiene su estante y su ficha, y por eso cualquiera lo encuentra. Un lago de datos es un depósito de mudanzas: entra cualquier caja, sin abrirla, a un costo bajísimo por metro cúbico. Es perfecto para guardar todo lo que algún día puede servir. El problema aparece el día que alguien busca algo y nadie anotó qué había en cada caja.

Un **lago de datos** (*data lake*) es un repositorio central que guarda datos de cualquier tipo, estructurados o no, en archivos abiertos y en un almacenamiento barato. El término se popularizó hacia 2010, y hoy casi todos los lagos viven en un **almacenamiento de objetos** (*object storage*): Amazon S3, Google Cloud Storage, Azure Blob Storage o alternativas compatibles como MinIO. Un almacenamiento de objetos no es un disco: guarda **objetos** (un archivo con sus metadatos) bajo una **clave** (*key*) larga, como `plata/pedidos/mes=2026-10/data_0.parquet`. Las barras parecen carpetas, pero solo sirven para listar por prefijo. Y ofrece pocas operaciones: subir un objeto entero, leerlo, listarlos y borrarlos. No se puede cambiar una fila dentro de un archivo.

La idea central del lago es el **esquema al leer** (*schema-on-read*). En un almacén manda el **esquema al escribir** (*schema-on-write*): primero se crea la tabla con sus columnas y tipos, y la fila que no cumple se rechaza. En el lago se guarda el archivo tal como llegó, y cada programa que lo lee decide cómo interpretarlo: qué columnas espera, de qué tipo, qué hacer con lo que falta.

*Diagrama: **Un lago de datos y el esquema al leer.** A la izquierda, en azul (almacenamiento), las claves de algunos objetos del lago de la tienda: JSON de la zona de aterrizaje, Parquet particionado por mes, una foto y un registro comprimido. Debajo, las únicas cuatro operaciones del almacenamiento de objetos. A la derecha, tres lectores (morado, transformación) leen los mismos archivos y cada uno aplica su propio esquema: DuckDB infiere tipos, Spark los declara, un script los lee como texto. Abajo, lo que gana y lo que cuesta cada forma de imponer el esquema.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/06-data-lake-y-lakehouse.html#06-diagrama-1))

Lo que el lago le da a Irene es exactamente lo que el almacén no le daba: guardar los eventos de la app aunque su forma cambie cada mes, guardar las fotos junto a los datos, y leer todo con su herramienta favorita (Spark, Python, DuckDB) sin pasar por un motor único. El precio es que la estructura ya no la garantiza nadie. En la práctica del capítulo 03 ya escribiste Parquet en `datos-tienda/lago`: ese directorio es, en pequeño, un lago.

## Cómo un lago se vuelve pantano

La promesa del lago («guarda todo, decide después») tiene una trampa: si nadie decide después, el lago se llena de archivos que nadie entiende. La industria le puso nombre: **pantano de datos** (*data swamp*), un lago donde hay muchos datos y poca confianza.

> **Imagínalo así.** Un trastero de la casa empieza ordenado: «lo pongo aquí un momento». Dos años después hay tres cajas con la etiqueta «varios», dos impresoras rotas y nadie se atreve a tirar nada porque no sabe qué es. Todo está guardado y nada se puede usar.

Los síntomas son siempre parecidos:

- **Nadie sabe qué hay.** Carpetas como `pedidos_final/`, `pedidos_final_v2/` y `copia_martin/`, sin dueño ni descripción. Falta un **catálogo** (*data catalog*) que diga qué tabla es cuál y quién responde por ella (capítulo 12).
- **No se sabe cuál es la versión buena.** Dos pipelines escriben la misma carpeta, uno a medias, y un lector toma archivos de los dos.
- **Lecturas a medias.** Mientras un proceso reescribe una partición, otro la lee y obtiene la mitad de los archivos viejos y la mitad de los nuevos. El almacenamiento de objetos no tiene transacciones.
- **El esquema se mueve en silencio.** La app empezó a mandar `total` como texto en vez de número, y los informes que lo leen lo interpretan cada uno a su manera.
- **Miles de archivos diminutos.** Cada carga escribe archivos de pocos kilobytes y las lecturas se vuelven lentas.
- **Datos personales sin control.** Correos y nombres copiados en diez carpetas, sin saber quién puede verlos ni cuándo se borran (capítulos 11 y 12).

Ninguno de estos problemas es técnico en origen: son de orden y de responsabilidad. Pero dos de ellos, las lecturas a medias y el esquema que se mueve, sí tienen una solución técnica, y es la que cambió el lago en la última década.

> **Un caso real.** **El lago que nadie quería usar.** La historia se repite en empresas de muchos sectores: entre 2012 y 2016, con la ola del *big data*, se montaron grandes lagos sobre Hadoop con la idea de guardar todo. Pocos años después, los analistas seguían pidiendo extractos al almacén, porque en el lago no sabían qué carpeta era la confiable, las consultas tardaban horas y un mismo número salía distinto según quién lo calculara. Varios de esos proyectos se cerraron o se migraron. La lección no fue «los lagos no sirven», sino que un lago necesita lo mismo que un almacén: tablas con dueño, esquemas, capas de calidad y transacciones. De ahí salen el resto de este capítulo y los capítulos 10 y 12.

## Formatos de tabla: Delta Lake, Apache Iceberg y Hudi

Un archivo Parquet es un archivo, no una tabla. Una tabla, para un motor de base de datos, es algo más: un esquema conocido, un conjunto exacto de filas en cada momento, y la garantía de que una escritura se ve entera o no se ve. Los **formatos de tabla abiertos** (*open table formats*) agregan eso sobre los mismos archivos del lago, con una idea simple: además de los archivos de datos, guardan **metadatos** que dicen qué archivos forman la tabla en cada versión.

> **Imagínalo así.** Un libro de contabilidad no se corrige con borrador. Cada movimiento es un asiento nuevo, numerado, que dice qué se agrega y qué se anula. Para saber el saldo de hoy se leen todos los asientos en orden; para saber el saldo del 31 de octubre, se leen hasta ese día. Los formatos de tabla llevan un libro así, pero sus asientos dicen qué archivos entran y salen de la tabla.

Los tres formatos abiertos más usados, a noviembre de 2026:

| Formato | Origen | Cómo guarda la historia | En qué se destaca |
|---|---|---|---|
| **Delta Lake** | Databricks, abierto en 2019, hoy en la Linux Foundation | Una carpeta `_delta_log/` con un archivo JSON numerado por cada commit: qué archivos se agregan (`add`) y cuáles se quitan (`remove`) | Muy integrado con Spark y Databricks; bibliotecas sin Spark como `delta-rs`, que usa la práctica |
| **Apache Iceberg** | Netflix, donado a Apache en 2018 | Un árbol de metadatos: un archivo de metadatos por versión que apunta a listas de manifiestos, que apuntan a los archivos de datos; un **catálogo** guarda cuál es el archivo de metadatos vigente | Pensado para muchos motores a la vez; lo leen y escriben Spark, Flink, Trino, DuckDB y varios almacenes en la nube |
| **Apache Hudi** | Uber, donado a Apache en 2019 | Una línea de tiempo de acciones en la carpeta `.hoodie/` | Actualizaciones frecuentes por clave (*upserts*) y lecturas incrementales, al estilo de un CDC sobre el lago |

Los tres resuelven lo mismo y se parecen cada vez más; hay incluso proyectos para que una misma tabla se lea con los metadatos de otro formato. Lo que conviene mirar al elegir es qué motores de tu plataforma leen y escriben cada uno y qué catálogo vas a usar. Para Tienda Ejemplo, Natalia elige Delta Lake con la biblioteca `deltalake` de Python, porque funciona sin Spark ni servidores; la misma tabla la puede leer DuckDB.

## Transacciones, versiones y viaje en el tiempo sobre archivos

El registro de metadatos es lo que convierte una carpeta en una tabla con **transacciones ACID**: atómicas (una escritura se ve entera o nada), consistentes (la tabla siempre cumple su esquema), aisladas (dos escritores no se pisan) y durables (lo confirmado no se pierde). La forma de lograrlo en Delta se ve en el flujo de una escritura.

*Diagrama: **Cómo se escribe y se lee una tabla Delta.** Los participantes están arriba y el tiempo corre hacia abajo. ① El escritor sube un archivo Parquet nuevo, que todavía ningún lector ve. ② Confirma creando el archivo de la versión siguiente del registro «solo si no existe»: ese archivo es el commit. ③ Si otro escritor ya creó esa versión, el segundo pierde, revisa si hay conflicto y reintenta con el número siguiente (flecha roja punteada). ④ El lector lee el registro, toma la última versión y arma la lista de archivos que la forman; ⑤ lee solo esos archivos. ⑥ Para viajar en el tiempo, reproduce el registro hasta una versión anterior.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/06-data-lake-y-lakehouse.html#06-diagrama-2))

Tres consecuencias prácticas:

- **No hay lecturas a medias.** Un lector usa la lista de archivos de una versión confirmada. Los archivos que un escritor está subiendo, o que dejó un proceso caído, no están en ninguna lista y se ignoran.
- **Se puede actualizar y borrar.** Como un archivo no se modifica, un `UPDATE` o un `DELETE` escribe archivos nuevos con las filas cambiadas y anota en el registro cuáles reemplazan a cuáles. Se pueden hacer `MERGE` por clave, como en el capítulo 04.
- **La historia queda.** Cada versión sigue descrita en el registro, y mientras sus archivos existan se puede leer la tabla «como estaba». Es el **viaje en el tiempo** (*time travel*): en SQL, `SELECT ... VERSION AS OF 1` o `TIMESTAMP AS OF '2026-11-02 08:00'`, según el motor.

El viaje en el tiempo tiene un límite que conviene conocer. Los archivos que ninguna versión reciente usa siguen ocupando espacio, y una operación de limpieza, `VACUUM` en Delta o `expire_snapshots` en Iceberg, los borra pasado un plazo de retención (en Delta, siete días por omisión). Después de esa limpieza, las versiones viejas siguen anotadas pero ya no se pueden leer. Esto importa mucho cuando un cliente pide que borren sus datos: borrar la fila no basta mientras las versiones anteriores la sigan teniendo, y ese es tema del capítulo 11.

La regla para escribir en el almacenamiento de objetos también importa: el commit funciona solo si crear el archivo del registro «solo si no existe» es una operación atómica. Algunos almacenamientos la ofrecen de forma nativa y otros necesitan un servicio de coordinación aparte; las bibliotecas de cada formato documentan cuál usar en cada nube.

> **Laboratorio interactivo: Viaje en el tiempo: consulta la tabla como estaba antes de una carga mala**
>
> La tabla `oro/ventas_diarias` tiene tres versiones: la carga de octubre, la del 1 de noviembre y una recarga a mano de la semana de descuentos que la duplicó. Haz clic en cada versión para leer la tabla como estaba y mira qué archivos la forman. Después restaura la versión 1, vuelve a leer la 2 y aplica VACUUM.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/06-data-lake-y-lakehouse.html#06-lab-2

### Práctica (en la terminal): Una carga mala, el viaje en el tiempo y la restauración con Delta Lake

Vas a guardar las ventas netas por día como una tabla Delta en el lago, simular una recarga que duplica la semana de descuentos, leer la versión anterior y restaurarla. Trabaja en `datos-tienda` con el entorno activado; instala la biblioteca `deltalake` (ocupa unos 170 MB instalada y no necesita Spark ni Java). La base debe estar recién creada, sin `--avanzar` (si la avanzaste en el capítulo 05, vuelve a crearla con `generar_tienda.py`).

```
"""Una tabla Delta en el lago: una carga mala, viaje en el tiempo y restauración."""
import shutil

import duckdb
from deltalake import DeltaTable, write_deltalake

RUTA = "lago/oro/ventas_diarias"
shutil.rmtree(RUTA, ignore_errors=True)

def usd(x):
    return "US$ " + f"{x:,.2f}".replace(",", " ").replace(".", ",").replace(" ", ".")

def ventas(tabla):
    """Ventas netas de octubre según la tabla Delta, en la versión que se le pase."""
    datos = tabla.to_pyarrow_dataset()
    total = duckdb.sql("""SELECT SUM(ventas_netas) FROM datos
        WHERE dia BETWEEN DATE '2026-10-01' AND DATE '2026-10-31'""").fetchall()[0][0]
    return usd(total)

# Versión 0: la tabla buena, ventas netas por día calculadas desde la base de la tienda
con = duckdb.connect()
con.execute("INSTALL sqlite; LOAD sqlite;")
con.execute("ATTACH 'tienda.db' AS tienda (TYPE sqlite, READ_ONLY)")
buena = con.sql("""
    SELECT CAST(CAST(p.creado_en AS TIMESTAMP) AS DATE) AS dia,
           CAST(SUM(d.cantidad * d.precio_unitario) AS DOUBLE) AS ventas_netas
    FROM tienda.pedidos p JOIN tienda.detalle_pedido d ON d.pedido_id = p.pedido_id
    WHERE p.estado IN ('pagado', 'enviado', 'entregado')
    GROUP BY 1""").to_arrow_table()
write_deltalake(RUTA, buena)
print(f"v0  octubre = {ventas(DeltaTable(RUTA))}")

# Versión 1: alguien vuelve a cargar la semana de descuentos con modo «agregar»
mala = duckdb.sql("""SELECT * FROM buena
    WHERE dia BETWEEN DATE '2026-10-19' AND DATE '2026-10-25'""").to_arrow_table()
write_deltalake(RUTA, mala, mode="append")
print(f"v1  octubre = {ventas(DeltaTable(RUTA))}   <- la carga mala")

# Viaje en el tiempo: leer la tabla como estaba en la versión 0
print(f"Viaje a v0: {ventas(DeltaTable(RUTA, version=0))}")
for h in DeltaTable(RUTA).history():
    print(f"  versión {h['version']}: {h['operation']} {h.get('operationParameters')}")

# Restaurar: una versión nueva (v2) que vuelve al contenido de la v0
DeltaTable(RUTA).restore(0)
tabla = DeltaTable(RUTA)
print(f"v{tabla.version()}  octubre = {ventas(tabla)}   <- restaurada")
```

1. Guarda el script como `delta.py`, instala la biblioteca, córrelo y mira el registro de transacciones:

```
# Windows
pip install deltalake
python delta.py
dir lago\oro\ventas_diarias
dir lago\oro\ventas_diarias\_delta_log
type lago\oro\ventas_diarias\_delta_log\00000000000000000001.json

# macOS y Linux
pip install deltalake
python3 delta.py
ls lago/oro/ventas_diarias
ls lago/oro/ventas_diarias/_delta_log
cat lago/oro/ventas_diarias/_delta_log/00000000000000000001.json
```

2. En el JSON de la versión 1, busca la línea `add` y el nombre del archivo Parquet que agregó. Después abre el de la versión 2 y busca el `remove`.

**Qué observar:** la versión 0 da **US$ 782.785,77**, la cifra del tablero. La recarga de la versión 1 la sube a US$ 1.014.905,34: la semana de descuentos (US$ 232.119,57) quedó contada dos veces. Leer la versión 0 devuelve la cifra correcta sin tocar nada, y `restore(0)` escribe una versión 2 que vuelve a dar US$ 782.785,77. En la carpeta hay dos archivos Parquet: la restauración no borró el de la carga mala, solo anotó en `00000000000000000002.json` que ya no forma parte de la tabla. Por eso la versión 1 se puede seguir leyendo, hasta que una limpieza borre ese archivo.

## La arquitectura medallón: bronce, plata y oro

Con tablas confiables sobre el lago falta un orden. La **arquitectura medallón** (*medallion architecture*), un nombre que popularizó Databricks, organiza los datos en tres capas según cuánto trabajo tienen encima y cuánto se les puede creer:

> **Imagínalo así.** Una planta de tratamiento de agua recibe el agua del río tal como viene, con barro y hojas, y la guarda así en un estanque. Después la filtra y la potabiliza, y la analiza antes de dejarla pasar. Al final la embotella en el formato que pide cada cliente. Si algo sale mal en el filtrado, el agua del estanque sigue ahí: se vuelve a filtrar sin volver al río.

- **Bronce** (*bronze*): la copia fiel de lo que llegó de las fuentes, sin limpiar, con la fecha de carga y el archivo de origen. Solo se agrega, nunca se corrige. Si cambia una regla de negocio o aparece un error, todo lo demás se reconstruye desde aquí. Es el esquema `crudo` del ELT del capítulo 04, ahora en el lago.
- **Plata** (*silver*): los mismos datos limpios y confiables. Un registro por entidad (la última versión de cada pedido), tipos correctos, ciudades normalizadas, las mismas claves en todas las tablas. Las filas que no cumplen las reglas no se borran: van a una **cuarentena** para revisarlas. Todavía con el detalle de cada evento.
- **Oro** (*gold*): tablas pensadas para el negocio. La estrella del capítulo 05, las ventas netas ya definidas, los agregados que lee el tablero. Es lo que consume Elena sin preguntarse de dónde salió.

*Diagrama: **La arquitectura medallón de Tienda Ejemplo.** Las fuentes (ámbar) entran por la ingesta (flecha verde) a bronce, la copia fiel de lo que llegó. Las transformaciones (flechas moradas) suben los datos a plata, limpia y con tipos, y de ahí a oro, en rosa porque es lo que se consume. Las filas que no cumplen las reglas de plata caen a la cuarentena, con borde rojo punteado. Debajo, quién usa cada capa, y la franja de confianza que crece de izquierda a derecha.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/06-data-lake-y-lakehouse.html#06-diagrama-3))

Las capas no son una regla rígida. Hay equipos con una capa más (una zona de aterrizaje antes de bronce, como la del capítulo 02) y equipos que llaman `raw`, `staging` y `marts` a lo mismo, como hace dbt en el capítulo 10. Lo que importa son tres principios: lo crudo se conserva, la limpieza se hace una vez y en un solo lugar, y el consumo lee solo de la capa final.

> **Laboratorio interactivo: Sube los datos de la tienda de bronce a plata y a oro, con lo que cambia en cada capa**
>
> Nueve filas de pedidos del 14 de octubre tal como llegaron a bronce, con errores a propósito: el pedido 59521 de Renata llegó dos veces, un total trae coma decimal y hay ciudades mal escritas. Mira cada capa. Después apaga, de a una, las reglas de plata y mira cómo se equivoca el oro que lee el tablero.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/06-data-lake-y-lakehouse.html#06-lab-1

### Práctica (en la terminal): Bronce, plata y oro en el lago de la tienda

Vas a subir los datos de la tienda por las tres capas: JSON en bronce, Parquet particionado por mes en plata y una tabla de ventas mensuales en oro, y a consultarlas directamente sobre los archivos. Sigue en `datos-tienda` con el entorno activado; solo necesitas `duckdb`.

```
"""Sube los datos de la tienda por las capas del lago: bronce (JSON), plata y oro (Parquet)."""
import datetime as dt
import shutil
from pathlib import Path

import duckdb

LAGO = Path("lago")
hoy = dt.date.today().isoformat()
con = duckdb.connect()
con.execute("INSTALL sqlite; LOAD sqlite;")
con.execute("ATTACH 'tienda.db' AS tienda (TYPE sqlite, READ_ONLY)")

# BRONCE: copia fiel del origen en JSON, sin tipos declarados, una carpeta por fecha de carga
for tabla in ("pedidos", "detalle_pedido", "clientes", "productos"):
    destino = LAGO / "bronce" / tabla / f"fecha_carga={hoy}"
    destino.mkdir(parents=True, exist_ok=True)
    con.execute(f"COPY (SELECT * FROM tienda.{tabla}) TO '{destino}/datos.json' (FORMAT json)")

# PLATA: tipos correctos, sin duplicados, ciudades limpias; Parquet particionado por mes
for carpeta in ("plata", "oro"):
    shutil.rmtree(LAGO / carpeta, ignore_errors=True)
    (LAGO / carpeta).mkdir(parents=True)
bronce = lambda t: f"read_json_auto('{LAGO}/bronce/{t}/*/*.json', hive_partitioning = true)"
con.execute(f"""
    COPY (
        SELECT pedido_id, cliente_id, CAST(creado_en AS TIMESTAMP) AS creado_en, estado, canal,
               CAST(actualizado_en AS TIMESTAMP) AS actualizado_en,
               strftime(CAST(creado_en AS TIMESTAMP), '%Y-%m') AS mes
        FROM {bronce('pedidos')}
        QUALIFY row_number() OVER (PARTITION BY pedido_id ORDER BY actualizado_en DESC) = 1
    ) TO '{LAGO}/plata/pedidos' (FORMAT parquet, PARTITION_BY (mes))""")
con.execute(f"""
    COPY (SELECT DISTINCT pedido_id, linea, producto_id, cantidad,
                 CAST(precio_unitario AS DECIMAL(10,2)) AS precio_unitario
          FROM {bronce('detalle_pedido')})
    TO '{LAGO}/plata/detalle_pedido.parquet' (FORMAT parquet)""")
con.execute(f"""
    COPY (
        WITH canon(ciudad) AS (VALUES ('Lima'), ('Bogotá'), ('Ciudad de México'), ('Santiago'),
             ('Quito'), ('Guadalajara'), ('Medellín'), ('Guayaquil'), ('Santo Domingo'), ('Panamá'))
        SELECT b.cliente_id, b.nombre, b.email, coalesce(k.ciudad, trim(b.ciudad)) AS ciudad
        FROM {bronce('clientes')} b
        LEFT JOIN canon k ON strip_accents(lower(trim(b.ciudad))) = strip_accents(lower(k.ciudad))
        QUALIFY row_number() OVER (PARTITION BY b.cliente_id ORDER BY b.fecha_carga DESC) = 1
    ) TO '{LAGO}/plata/clientes.parquet' (FORMAT parquet)""")

# ORO: la tabla que lee el tablero, ya agregada
con.execute(f"""
    COPY (
        SELECT p.mes, SUM(d.cantidad * d.precio_unitario) AS ventas_netas,
               COUNT(DISTINCT p.pedido_id) AS pedidos
        FROM read_parquet('{LAGO}/plata/pedidos/*/*.parquet', hive_partitioning = true) p
        JOIN '{LAGO}/plata/detalle_pedido.parquet' d USING (pedido_id)
        WHERE p.estado IN ('pagado', 'enviado', 'entregado')
        GROUP BY p.mes ORDER BY p.mes
    ) TO '{LAGO}/oro/ventas_mensuales.parquet' (FORMAT parquet)""")

for capa in ("bronce", "plata", "oro"):
    archivos = [f for f in (LAGO / capa).rglob("*") if f.is_file()]
    mb = sum(f.stat().st_size for f in archivos) / 1e6
    print(f"{capa:<7}{len(archivos):>4} archivos {mb:>8.1f} MB")
```

```
"""Consulta las tres capas del lago directamente sobre los archivos."""
import duckdb

print("Bronce: el esquema lo adivina quien lee")
duckdb.sql("""DESCRIBE SELECT * FROM read_json_auto('lago/bronce/pedidos/*/*.json',
                                                   hive_partitioning = true)""").show()

print("Plata: solo se lee la carpeta del mes que pide el filtro")
duckdb.sql("""
    SELECT estado, COUNT(*) AS pedidos
    FROM read_parquet('lago/plata/pedidos/*/*.parquet', hive_partitioning = true)
    WHERE mes = '2026-10' GROUP BY estado ORDER BY pedidos DESC""").show()

print("Oro: lo que lee el tablero")
duckdb.sql("SELECT * FROM 'lago/oro/ventas_mensuales.parquet' ORDER BY mes").show()
```

1. Guarda los scripts como `medallon.py` y `consultar_lago.py` y córrelos:

```
# Windows
python medallon.py
python consultar_lago.py
dir lago\plata\pedidos

# macOS y Linux
python3 medallon.py
python3 consultar_lago.py
ls lago/plata/pedidos
```

2. Corre `medallon.py` una segunda vez el mismo día y mira si cambia el número de archivos de bronce.

**Qué observar:** bronce ocupa unos 20 MB en 4 archivos JSON; plata, unos 2 MB en 12 archivos Parquet, con una carpeta `mes=2026-01` … `mes=2026-10` para los pedidos; el tamaño exacto puede variar un poco. Al describir bronce, DuckDB adivinó que `creado_en` es un `TIMESTAMP` y agregó la columna `fecha_carga` desde el nombre de la carpeta: ese es el esquema al leer, y otro lector podría adivinar distinto. Plata es la que fija los tipos para todos. El conteo de octubre en plata da los estados del tablero (entregado 7.122, enviado 912, pagado 342…) y el oro repite la serie mensual con **US$ 782.785,77 en 8.376 pedidos** en octubre. La segunda corrida del mismo día no agrega archivos: bronce se escribe en la carpeta de la fecha de carga y plata y oro se reconstruyen enteros, así que el script es idempotente dentro de un día.

## El *lakehouse*: el almacén y el lago en una sola plataforma

Durante una década, muchas empresas mantuvieron las dos cosas: un lago para guardar todo y para los científicos de datos, y un almacén para los tableros, con un pipeline que copiaba del uno al otro. Dos copias, dos costos, dos versiones de cada número. En 2021, un artículo académico de investigadores de Databricks, Berkeley y Stanford propuso el nombre ***lakehouse*** para la alternativa: una sola plataforma sobre el lago, con las garantías del almacén.

> **Imagínalo así.** Antes, una ciudad tenía la bodega del puerto, enorme y barata, donde llegaba todo, y un supermercado ordenado en el centro, adonde se llevaban en camión solo algunas cosas. El *lakehouse* es poner pasillos, etiquetas y cajas registradoras dentro de la bodega del puerto: se compra ahí mismo, sin camiones de por medio.

Un *lakehouse* se arma con piezas que ya conoces:

1. **Almacenamiento de objetos** barato, como en el lago.
2. **Archivos abiertos por columnas**, Parquet, del capítulo 03.
3. **Un formato de tabla** con registro de transacciones (Delta Lake, Iceberg o Hudi): esquema, ACID, versiones y viaje en el tiempo.
4. **Un catálogo** que dice qué tablas existen, dónde están y quién puede leerlas.
5. **Varios motores** encima de los mismos datos: SQL para los tableros, Spark para el procesamiento grande (capítulo 07), Python para Irene, y también los almacenes del capítulo 05, que a noviembre de 2026 pueden leer tablas Iceberg o Delta guardadas fuera de ellos.

*Diagrama: **Almacén, lago y *lakehouse*, por capas.** Cada columna es una arquitectura, con el consumo arriba (rosa) y el almacenamiento abajo (azul). El almacén es un solo producto cerrado: transacciones y rapidez, pero caro para guardar todo y un solo motor. El lago pone archivos abiertos sobre objetos baratos, con muchos motores pero sin transacciones (recuadro rojo punteado). El *lakehouse* agrega una sola capa al lago, el formato de tabla (borde azul grueso), y con eso sirve a tableros, SQL y aprendizaje automático desde los mismos datos.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/06-data-lake-y-lakehouse.html#06-diagrama-4))

El *lakehouse* no hace desaparecer al almacén ni al modelado dimensional: la capa oro de un *lakehouse* suele ser, justamente, una estrella. Lo que cambia es dónde viven los datos y cuántas copias hay. A noviembre de 2026, ejemplos públicos de plataformas que se describen así son Databricks, Microsoft Fabric con OneLake, y combinaciones abiertas como Iceberg con un catálogo y motores como Trino, Spark o DuckDB. Los almacenes en la nube (Snowflake, BigQuery, Redshift) ofrecen a su vez tablas Iceberg administradas, y la frontera entre unos y otros es cada vez más borrosa.

Para Tienda Ejemplo, el plan de Natalia queda así: el esquema `crudo` del almacén pasa a ser bronce en el lago, plata y oro se escriben como tablas Delta, y el tablero sigue leyendo la estrella, ahora en oro. Mientras los datos quepan en una máquina, DuckDB lee todas las capas; si la tienda multiplica su tamaño, Spark puede leer las mismas tablas sin migrar nada.

> **En la práctica.** **La recarga del 2 de noviembre.** Una tarde, Martín volvió a cargar a mano la semana de descuentos para corregir un dato y lo hizo en modo «agregar». A las cinco, Elena llamó: el tablero decía que octubre había vendido más de un millón de dólares. Antes del lakehouse, eso habría significado una noche reconstruyendo tablas. Natalia leyó la tabla con `VERSION AS OF` la versión anterior a la recarga, confirmó la cifra de siempre, la restauró en dos minutos y dejó el registro con la versión mala a la vista para revisarla con Martín al día siguiente. Esa semana, la carga manual pasó a ser una tarea del orquestador con reemplazo de partición, como manda el capítulo 04.

## La idea clave

El lago guarda todo, barato y en archivos abiertos, con el esquema al leer; sin orden se vuelve pantano. Los formatos de tabla (Delta Lake, Iceberg, Hudi) le agregan un registro de transacciones que da ACID, versiones y viaje en el tiempo sobre los mismos archivos, y la arquitectura medallón ordena los datos en bronce (lo que llegó), plata (lo limpio) y oro (lo que consume el negocio). Juntas, esas piezas son el *lakehouse*: el almacén y el lago en una sola plataforma.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre esquema al escribir y esquema al leer?**
  Respuesta: Con esquema al escribir, la tabla y sus tipos se definen antes de guardar y lo que no cumple se rechaza (almacén). Con esquema al leer, se guarda el archivo tal como llegó y cada lector aplica su estructura al consultarlo (lago).
- **¿Por qué un lector de una tabla Delta nunca ve una escritura a medias?**
  Respuesta: Porque solo lee los archivos que figuran en la lista de una versión confirmada del registro, y una escritura solo queda confirmada cuando se crea, de una vez, el archivo de esa versión en `_delta_log`.
- **Después de un `RESTORE` a la versión 0, ¿por qué todavía se puede leer la versión 1 con la carga mala?**
  Respuesta: Porque la restauración no borra archivos: escribe una versión nueva que deja de usar el archivo malo. El archivo sigue en la carpeta y la versión 1 sigue en el registro, hasta que una limpieza como `VACUUM` lo borre.
- **En la capa plata, un pedido trae el total «68,60» con coma. ¿Qué debería pasar con esa fila y por qué no conviene leerla como 68?**
  Respuesta: Debe ir a cuarentena para revisarla. Leerla como 68 cambia el número sin avisar a nadie; la cuarentena deja la fila visible y fuera del oro hasta que se corrija.
- **¿Por qué la capa bronce no se corrige nunca, aunque tenga duplicados y errores?**
  Respuesta: Porque es la copia fiel de lo que llegó: si cambia una regla o se descubre un error en plata, se reconstruye todo desde bronce sin volver a pedir los datos a las fuentes.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un *checkpoint* en el `_delta_log` de Delta Lake y por qué el lector no necesita leer todos los JSON desde la versión 0?
   Pista: busca «Delta checkpoint Parquet» en el protocolo de Delta.
2. ¿Qué son los vectores de borrado (*deletion vectors*) y en qué se diferencian las estrategias *copy-on-write* y *merge-on-read* al borrar una fila?
3. ¿Qué especifica el catálogo REST de Apache Iceberg y por qué varios motores pueden escribir la misma tabla a través de él?
4. ¿Por qué un lago con miles de archivos pequeños se lee más lento que uno con pocos archivos grandes, y qué hace una operación de compactación como `OPTIMIZE`?
5. ¿Qué garantías de consistencia da hoy Amazon S3 al leer después de escribir, y desde cuándo ofrece escrituras condicionales?
   Pista: busca los anuncios oficiales de AWS sobre «strong consistency» y «conditional writes».

## Para saber más

### Para saber más

- [Protocolo de Delta Lake](https://github.com/delta-io/delta/blob/master/PROTOCOL.md) · cómo se escriben el registro y los commits, en inglés
- [Especificación de Apache Iceberg](https://iceberg.apache.org/spec/) · metadatos, manifiestos y snapshots, en inglés
- [Documentación de delta-rs](https://delta-io.github.io/delta-rs/) · la biblioteca deltalake de Python que usa la práctica, en inglés
- [Particiones Hive en DuckDB](https://duckdb.org/docs/stable/data/partitioning/hive_partitioning) · leer y escribir carpetas mes=…, en inglés
