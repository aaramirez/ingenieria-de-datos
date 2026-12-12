---
titulo: "Formatos: CSV, JSON, Parquet y Avro"
curso: "Ingeniería de datos"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/ingenieria-de-datos/03-formatos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Formatos: CSV, JSON, Parquet y Avro

*Los mismos pedidos de Tienda Ejemplo pueden ocupar 24 MB o menos de 1 MB, y una consulta puede tardar 150 milisegundos o 9, según cómo se escriban en el disco. Este capítulo compara CSV, JSON, Parquet y Avro, explica por qué guardar por columnas cambia todo y muestra cómo los grupos de filas, la codificación y las particiones permiten leer solo lo que la consulta necesita.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ingenieria-de-datos/03-formatos.html.

## CSV y JSON: fáciles de leer, caros de consultar

La ingesta del capítulo 02 dejó la copia cruda de la tienda en archivos JSON, una fila por línea. Martín Salas, el analista, quiere responder una pregunta simple: ¿cuánto se vendió en octubre por categoría? Natalia Herrera prueba la consulta sobre los archivos y tarda más de lo esperado. Hace la cuenta: para sumar dos columnas de octubre, el motor tiene que leer todos los pedidos de diez meses, con todas sus columnas, y convertir cada número de texto a número. El problema no es la consulta, es el formato.

Un **formato de archivo** (*file format*) es la regla con que los datos se escriben en el disco: en qué orden van, cómo se separan, cómo se representa un número o una fecha y qué información extra acompaña a los datos. Elegirlo parece un detalle, pero decide cuánto ocupa la plataforma, cuánto cuesta cada consulta y qué pasa cuando cambian las columnas.

> **Imagínalo así.** Una agenda de papel escrita a mano se lee sin ninguna herramienta, pero para saber cuántos cumpleaños hay en octubre tienes que hojearla entera. Una planilla con una columna «mes» te deja mirar solo esa columna. Y si además las fichas de cada mes están en carpetas separadas, abres solo la de octubre. Los datos son los mismos; lo que cambia es cuánto tienes que leer.

**CSV** (*Comma-Separated Values*, valores separados por comas) es el formato más simple: una fila por línea, los campos separados por comas y, con suerte, una primera línea con los nombres de las columnas. **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript) escribe cada registro como un objeto con nombres y valores, y admite datos anidados. Su variante **JSON Lines** (un objeto por línea) es la que usa la zona de aterrizaje.

Los dos tienen virtudes enormes: se abren con cualquier editor, cualquier lenguaje los lee y un humano los entiende. Por eso son el idioma para intercambiar datos entre sistemas. Pero como formato para analizar son caros:

- **Todo es texto.** El monto `173.70` se guarda como seis caracteres que hay que convertir a número cada vez que se lee. Una fecha, como diecinueve caracteres.
- **No tienen tipos ni esquema.** El CSV no dice si `cliente_id` es un número o un texto, ni si una celda vacía es cero o desconocido. Cada lector adivina, y no todos adivinan igual.
- **Se leen enteros.** Para sumar una columna hay que recorrer todas las filas y todos los caracteres de cada fila.
- **Repiten.** JSON escribe el nombre de cada columna en cada registro: `"estado": "entregado"` 114.000 veces.
- **Tienen casos raros.** Comas dentro de un nombre, saltos de línea dentro de un texto, separadores que cambian según el país (punto y coma donde la coma es el decimal). Existe una norma, la [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180), que casi nadie sigue entera.

## Por filas o por columnas: cómo se ordena el mismo dato en el disco

Un disco guarda bytes en fila, uno detrás de otro. Una tabla tiene dos dimensiones. Alguien tiene que decidir en qué orden se aplanan, y hay dos respuestas.

En un **formato orientado a filas** (*row-oriented*), cada fila se escribe completa y después viene la siguiente: `59521, 1042, 2026-10-14…, entregado, 173,70`, luego `59522, …`. Es lo que hacen CSV, JSON, Avro y las bases transaccionales. Es ideal para el trabajo OLTP del capítulo 01: traer o escribir el pedido 59521 completo es leer un solo tramo del disco.

En un **formato orientado a columnas** (*columnar*), se escriben juntos todos los valores de una columna, después todos los de la siguiente: todos los `pedido_id`, luego todos los `cliente_id`, luego todos los `estado`. Es lo que hacen Parquet, ORC y los almacenes de datos. Es ideal para el trabajo OLAP: sumar `cantidad × precio_unitario` es leer solo esas dos columnas y saltarse el resto.

> **Imagínalo así.** Una encuesta en papel tiene una hoja por persona con todas sus respuestas: perfecto para ver qué contestó Renata, terrible para contar cuántos dijeron «sí» a la pregunta 7, porque hay que pasar todas las hojas. Si en cambio recortas las respuestas y haces una pila por pregunta, contar los «sí» de la 7 es tomar una pila. Ver todo lo de Renata, en cambio, obliga a buscar en todas las pilas.

Guardar por columnas trae un segundo regalo: valores del mismo tipo y parecidos quedan juntos, y eso se comprime mucho mejor. Una columna `estado` es una larga sucesión de `entregado, entregado, enviado, entregado…`, casi siempre lo mismo. Una fila mezcla números, fechas y textos que no se parecen entre sí.

*Diagrama: **La misma tabla, aplanada de dos formas.** Arriba, cuatro pedidos de la tienda con cinco columnas, cada columna con su color. Al medio, cómo quedan en el disco por filas: los colores se alternan, porque cada pedido va completo. Abajo, por columnas: cada color forma un tramo continuo. Las llaves marcan lo que lee cada consulta: el pedido 59521 completo es un tramo en la versión por filas y cinco pedacitos en la versión por columnas; la suma de montos es un tramo en la versión por columnas y obliga a recorrer todo en la versión por filas.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/03-formatos.html#03-diagrama-1))

## Parquet: grupos de filas, estadísticas y compresión por columna

**Apache Parquet** es el formato por columnas más usado para analítica. Nació en 2013 entre Twitter y Cloudera, inspirado en el sistema Dremel de Google, y hoy lo leen y escriben DuckDB, Polars, pandas, Spark, los almacenes en la nube y los formatos de tabla del capítulo 06. Un archivo Parquet no es una sola tira de columnas: tiene una estructura en capas pensada para leer lo menos posible.

- El archivo se divide en **grupos de filas** (*row groups*): bloques de decenas o cientos de miles de filas. Dentro de cada grupo, los datos están por columnas.
- Cada columna dentro de un grupo es un **tramo de columna** (*column chunk*), dividido a su vez en **páginas** (*pages*) de alrededor de un megabyte, la unidad que se comprime y se lee.
- Al final del archivo va el **pie** (*footer*) con los **metadatos** (*metadata*): el esquema con el tipo de cada columna, dónde empieza cada tramo y, sobre todo, las **estadísticas** (*statistics*) de cada columna en cada grupo: su mínimo, su máximo y cuántos nulos tiene.

*Diagrama: **Por dentro de un archivo Parquet.** El archivo, de arriba abajo: la marca de inicio, seis grupos de filas y el pie. Cada grupo tiene un tramo por columna (los colores son las columnas) y cada tramo, sus páginas comprimidas. A la derecha, el pie ampliado: el esquema y, para cada grupo, el mínimo y el máximo de `creado_en`. Son los números reales del archivo de la práctica. Con un filtro «octubre», el lector mira el pie y descarta los grupos 0 a 3 sin abrirlos.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/03-formatos.html#03-diagrama-2))

El lector de Parquet empieza siempre por el pie, y eso le permite tres atajos:

1. **Leer solo las columnas pedidas** (*column pruning*, poda de columnas). Si la consulta usa `cantidad` y `precio_unitario`, ignora los tramos de las demás.
2. **Saltarse grupos enteros** (*predicate pushdown*, empujar el filtro hacia el lector). Si el filtro es `creado_en >= '2026-10-01'` y el máximo de un grupo es el 9 de marzo, ese grupo no puede tener filas de octubre: no se lee.
3. **Leer números como números.** Cada columna tiene su tipo (entero, decimal, fecha y hora, texto), así que no hay que convertir nada.

El segundo atajo tiene una condición que muchos olvidan: **solo sirve si los datos están ordenados** por la columna del filtro, o al menos agrupados. Si los pedidos se escribieran en desorden, cada grupo tendría fechas de enero a octubre, el mínimo y el máximo de todos serían los mismos y no se podría descartar ninguno. Ordenar al escribir es parte del diseño.

> **Laboratorio interactivo: El mismo dataset en CSV y en Parquet, medido en la página**
>
> Elige cuántas líneas de pedido generar y si el formato por columnas usa las estadísticas de sus grupos de filas. La página fabrica los datos, los escribe como CSV y como columnas codificadas, mide el tamaño de cada uno y cronometra la suma de octubre en tu propio navegador.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/03-formatos.html#03-lab-1

> **Laboratorio interactivo: Visualizador de un archivo Parquet: qué grupos de filas se saltan**
>
> El archivo tiene seis grupos de filas con sus estadísticas en el pie. Elige un filtro por fecha, por categoría o por monto y mira qué grupos se leen y cuáles se descartan sin abrir. Después desordena el archivo y repite.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/03-formatos.html#03-lab-2

## Avro y los esquemas que evolucionan

Parquet es excelente para leer, pero no tanto para escribir de a un registro: está pensado para lotes grandes que se escriben una vez. Para los eventos que viajan uno por uno, como los del CDC del capítulo 02, se usa otro formato.

**Apache Avro** es un formato binario orientado a filas, creado en 2009 dentro del ecosistema Hadoop. Sus registros son compactos (no repiten nombres de columnas como JSON) y siempre van acompañados de un **esquema** (*schema*): una descripción en JSON de los campos y sus tipos. El esquema viaja en la cabecera del archivo o, en Kafka, se guarda en un **registro de esquemas** (*schema registry*) y cada mensaje lleva solo su número.

```
{
  "type": "record", "name": "Pedido", "namespace": "tienda",
  "fields": [
    {"name": "pedido_id",  "type": "long"},
    {"name": "cliente_id", "type": "long"},
    {"name": "creado_en",  "type": {"type": "long", "logicalType": "timestamp-millis"}},
    {"name": "estado",     "type": "string"},
    {"name": "canal",      "type": "string", "default": "web"}
  ]
}
```

La gracia de Avro es la **evolución de esquemas** (*schema evolution*). Los sistemas cambian: un día la tienda agrega la columna `canal` porque lanzó la app. Los productores empiezan a escribir con el esquema nuevo, pero los consumidores, y los archivos viejos, siguen con el anterior. Avro resuelve la diferencia comparando el **esquema del escritor** (*writer schema*) con el **del lector** (*reader schema*): un campo nuevo con valor por omisión se rellena al leer datos viejos, y un campo que el lector no conoce se ignora.

> **Imagínalo así.** Un formulario impreso agrega una casilla nueva, «¿cómo nos conociste?». Los formularios viejos que siguen en la carpeta no la tienen, y nadie los tira: al cargarlos se anota «no informado». Y si un formulario trae una casilla que la persona que carga no conoce, simplemente la salta. Mientras las reglas estén claras, los dos formularios conviven.

Las reglas se resumen en dos palabras. Un cambio es **compatible hacia atrás** (*backward compatible*) si el lector nuevo puede leer datos viejos: agregar un campo con valor por omisión lo es. Es **compatible hacia adelante** (*forward compatible*) si un lector viejo puede leer datos nuevos: borrar un campo que tenía valor por omisión lo es. Cambiar el tipo de un campo de texto a número, o renombrarlo sin alias, rompe a alguien. Los registros de esquemas pueden rechazar un esquema nuevo que rompa la compatibilidad antes de que llegue a producción; el capítulo 10 vuelve sobre esto con los contratos de datos.

|  | CSV | JSON | Avro | Parquet |
|---|---|---|---|---|
| Orientación | Filas | Filas | Filas | Columnas |
| Legible por humanos | Sí | Sí | No (binario) | No (binario) |
| Tipos y esquema | No | No (salvo convención) | Sí, obligatorio | Sí, en el pie |
| Evolución de esquema | Frágil | Libre, sin control | Reglas explícitas | Agregar columnas |
| Escribir de a un registro | Fácil | Fácil | Fácil | No conviene |
| Analizar pocas columnas | Lento | Lento | Lento | Rápido |
| Uso típico | Intercambio, planillas | APIs, aterrizaje | Eventos y mensajes | Lago y analítica |

## Compresión y codificación: diccionario y *run-length*

Parquet no se limita a comprimir. Antes de pasar los datos por un compresor, los **codifica** (*encoding*): los reescribe de una forma más corta que aprovecha cómo es cada columna. Las dos codificaciones más importantes son fáciles de entender.

La **codificación por diccionario** (*dictionary encoding*) reemplaza los valores repetidos por un número. La columna `estado` tiene solo seis valores distintos. En lugar de escribir `entregado` 100.000 veces, Parquet guarda una vez el diccionario (`0 = entregado, 1 = enviado, 2 = pagado…`) y después solo los números, que caben en tres bits cada uno. Una columna de texto de un megabyte queda en unas decenas de kilobytes.

La **codificación por longitud de corrida** (*run-length encoding*, RLE) reemplaza una racha de valores iguales por el valor y cuántas veces se repite. Si los pedidos están ordenados por fecha, la columna `mes` es `2026-01` repetido 9.168 veces, luego `2026-02` repetido 8.561 veces. Con RLE, cada mes ocupa un par de números.

> **Imagínalo así.** Para dictar una lista de colores por teléfono no dices «rojo, rojo, rojo, rojo, rojo, azul, azul»: dices «cinco rojos y dos azules» (corrida). Y si la lista es larga y solo hay tres colores, acuerdas antes que rojo es 1, azul es 2 y verde es 3, y dictas números (diccionario). Las dos ideas juntas dejan una lista de mil palabras en unas pocas cifras.

Las dos se combinan: Parquet aplica el diccionario y después codifica los números resultantes con RLE y empaquetado de bits. Recién entonces cada página pasa por un **códec de compresión** (*compression codec*) general: Snappy, rápido y muy usado como opción por omisión; ZSTD, que comprime más a un costo similar de lectura; o GZIP, más lento. Por eso el orden de las filas importa también para el tamaño: un archivo ordenado por fecha tiene corridas largas y comprime mejor que el mismo archivo en desorden.

*Diagrama: **Diccionario y corridas sobre la columna `estado`.** A la izquierda, doce valores de la columna tal como llegan, en texto (98 bytes). Al centro, el diccionario: cada estado distinto recibe un número y la columna pasa a ser una lista de números de 3 bits. A la derecha, las corridas: los números iguales seguidos se escriben como «valor × veces». Abajo, el tamaño de cada paso. Con millones de filas, la proporción es parecida y el diccionario se escribe una sola vez por tramo.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/03-formatos.html#03-diagrama-3))

## Particionar los archivos por fecha y por clave

Las estadísticas de Parquet permiten saltarse grupos dentro de un archivo. La **partición** (*partitioning*) lleva la misma idea un nivel más arriba: reparte los datos en carpetas según el valor de una columna, para no abrir siquiera los archivos que no interesan.

La convención más usada es la de Hive: cada carpeta lleva en su nombre la columna y el valor, como `lineas_por_mes/mes=2026-10/`. Un motor que recibe el filtro `mes = '2026-10'` mira los nombres de las carpetas y lee solo una, sin abrir las otras nueve. A esto se le llama **poda de particiones** (*partition pruning*).

> **Imagínalo así.** Un archivador con un cajón por año y una carpeta por mes. Para buscar una factura de octubre de 2026 abres un cajón y una carpeta; no revisas las otras 119. Pero si alguien hiciera una carpeta por día y por cliente, el archivador tendría millones de carpetas casi vacías y buscar cualquier cosa sería más lento que antes.

Elegir la columna de partición es un equilibrio:

- **Particiona por lo que más se filtra.** En analítica casi siempre es la fecha: día, mes o año según el volumen. A veces se agrega una clave de negocio con pocos valores, como el país.
- **Evita columnas con demasiados valores.** Particionar por `cliente_id` crearía 5.000 carpetas con archivos diminutos. Muchos archivos pequeños son el enemigo: cada uno tiene su pie y cada apertura cuesta. Una regla práctica es apuntar a archivos de decenas a cientos de megabytes.
- **No particiones datos chicos.** Los 114.000 registros de la tienda caben en un archivo de menos de un megabyte: las particiones por mes sirven para aprender y empiezan a valer la pena con mucho más volumen.
- **La partición es parte del contrato.** Cambiarla después obliga a reescribir todo; los formatos de tabla del capítulo 06 hacen ese cambio más llevadero.

*Diagrama: **Tres niveles para leer menos.** A la izquierda, la carpeta del lago particionada por mes: con el filtro «octubre», nueve carpetas quedan grises sin abrirse (poda de particiones). Al centro, el archivo de octubre: sus grupos de filas con mínimo y máximo, y los que el filtro descarta (salto de grupos). A la derecha, el grupo que se lee: solo las columnas que la consulta pide (poda de columnas). Abajo, cuánto se lee en cada nivel.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/03-formatos.html#03-diagrama-4))

### Práctica (en la terminal): El mismo dataset en CSV, JSON y Parquet, medido en tu computadora

Vas a usar DuckDB, un motor de análisis que corre dentro de Python, para escribir las líneas de pedido de la tienda en tres formatos, comparar tamaños y tiempos, mirar por dentro el archivo Parquet y particionarlo por mes. Necesitas la carpeta `datos-tienda` del capítulo 01. La instalación pesa unos 100 MB y crea el entorno virtual que usa el resto del curso.

```
# Windows
cd $HOME\datos-tienda
python -m venv .venv
.venv\Scripts\activate
pip install duckdb pyarrow

# macOS y Linux
cd ~/datos-tienda
python3 -m venv .venv
source .venv/bin/activate
pip install duckdb pyarrow
```

1. Guarda este script como `formatos.py` en la carpeta `datos-tienda`. La primera vez, DuckDB descarga su extensión para leer SQLite.

```
"""El mismo dataset de Tienda Ejemplo en CSV, JSON y Parquet: tamaño y tiempo de una consulta."""
import time
from pathlib import Path

import duckdb

CARPETA = Path.home() / "datos-tienda"
LAGO = CARPETA / "lago"
LAGO.mkdir(exist_ok=True)
con = duckdb.connect()
con.execute("INSTALL sqlite; LOAD sqlite;")
con.execute(f"ATTACH '{CARPETA / 'tienda.db'}' AS tienda (TYPE sqlite, READ_ONLY)")

# Una tabla ancha: cada línea de pedido con los datos del pedido y del producto
con.execute("""
    CREATE TABLE lineas AS
    SELECT p.pedido_id, p.cliente_id, CAST(p.creado_en AS TIMESTAMP) AS creado_en,
           strftime(CAST(p.creado_en AS TIMESTAMP), '%Y-%m') AS mes, p.estado, p.canal,
           d.linea, d.producto_id, pr.categoria, d.cantidad,
           CAST(d.precio_unitario AS DECIMAL(10, 2)) AS precio_unitario
    FROM tienda.pedidos p
    JOIN tienda.detalle_pedido d ON d.pedido_id = p.pedido_id
    JOIN tienda.productos pr ON pr.producto_id = d.producto_id
    ORDER BY p.creado_en""")

archivos = {
    "CSV": (LAGO / "lineas.csv", "(FORMAT csv, HEADER)"),
    "JSON": (LAGO / "lineas.json", "(FORMAT json)"),
    "Parquet": (LAGO / "lineas.parquet", "(FORMAT parquet, COMPRESSION zstd, ROW_GROUP_SIZE 20000)"),
}
lectores = {"CSV": "read_csv('{}')", "JSON": "read_json('{}')", "Parquet": "read_parquet('{}')"}
consulta = """SELECT SUM(cantidad * precio_unitario) FROM {}
              WHERE creado_en >= '2026-10-01' AND estado IN ('pagado', 'enviado', 'entregado')"""

print(f"{'formato':<9}{'tamaño':>10}{'consulta':>12}   resultado")
for nombre, (ruta, opciones) in archivos.items():
    con.execute(f"COPY lineas TO '{ruta}' {opciones}")
    fuente = lectores[nombre].format(ruta.as_posix())
    inicio = time.perf_counter()
    for _ in range(5):
        total = con.execute(consulta.format(fuente)).fetchone()[0]
    ms = (time.perf_counter() - inicio) / 5 * 1000
    mb = ruta.stat().st_size / 1e6
    texto = f"{float(total):,.2f}".replace(",", "_").replace(".", ",").replace("_", ".")
    print(f"{nombre:<9}{mb:>8.1f} MB{ms:>9.1f} ms   US$ {texto}")

# Por dentro del Parquet: grupos de filas y estadísticas mínimas y máximas por columna
print("\nGrupos de filas de lineas.parquet (columna creado_en):")
for fila in con.execute(f"""
    SELECT row_group_id AS grupo, row_group_num_rows AS filas,
           stats_min AS minimo, stats_max AS maximo, compression
    FROM parquet_metadata('{(LAGO / 'lineas.parquet').as_posix()}')
    WHERE path_in_schema = 'creado_en'""").fetchall():
    print("  grupo {} · {} filas · de {} a {} · {}".format(*fila))

# Particionar por mes: una carpeta por valor de la columna
con.execute(f"COPY lineas TO '{(LAGO / 'lineas_por_mes').as_posix()}' "
            "(FORMAT parquet, PARTITION_BY (mes), OVERWRITE_OR_IGNORE)")
print("\nCarpetas:", sorted(p.name for p in (LAGO / "lineas_por_mes").iterdir()))
plan = con.execute(f"""EXPLAIN ANALYZE SELECT COUNT(*) FROM read_parquet(
    '{(LAGO / 'lineas_por_mes').as_posix()}/*/*.parquet', hive_partitioning = true)
    WHERE mes = '2026-10'""").fetchall()[0][1]
for linea in plan.splitlines():
    if "Files" in linea:
        print("  " + linea.strip("│ "))
```

2. Con el entorno activado, córrelo:

```
# Windows
python formatos.py

# macOS y Linux
python3 formatos.py
```

3. Anota el tamaño y el tiempo de cada formato, y en qué grupos de filas cae octubre según el mínimo y el máximo.
4. Abre `lago/lineas.csv` y `lago/lineas.json` con un editor de texto. Intenta abrir `lago/lineas.parquet`.
5. Opcional: crea una tienda diez veces más grande con `python generar_tienda.py --escala 10` (tarda uno o dos minutos), repite el paso 2 y, al terminar, vuelve a la base del curso con `python generar_tienda.py`.

**Qué observar:** los tres formatos dan la misma cifra, US$ 782.785,77, la del tablero. Con la base del curso, el CSV ocupa cerca de 9 MB, el JSON cerca de 24 MB (repite cada nombre de columna) y el Parquet menos de 1 MB. La consulta sobre Parquet es entre diez y veinte veces más rápida, porque lee solo cuatro columnas ya tipadas y salta grupos. Los seis grupos de filas están ordenados por fecha y octubre empieza en el grupo 4: los grupos 0 a 3 no se leen. La consulta particionada abre 1 de 10 archivos. El CSV y el JSON se leen en el editor; el Parquet es binario. Los tiempos dependen de tu equipo; las proporciones se mantienen, y con la escala 10 la diferencia crece.

> **En la práctica.** **La primera decisión de formato de Natalia.** La zona de aterrizaje siguió en JSON Lines: es lo que entregan la ingesta y la API, y conviene guardar el dato tal como llegó. Pero desde ahí, todo lo que se analiza pasó a Parquet con compresión ZSTD, ordenado por `creado_en` y particionado por mes. Para los eventos de la app, que viajan uno por uno, eligió Avro con un registro de esquemas, y una regla: ningún cambio de esquema que no sea compatible hacia atrás. Martín notó la diferencia el primer lunes: el informe que tardaba un minuto en cargar ahora tardaba dos segundos.

## La idea clave

El formato decide cuánto se lee. CSV y JSON son el idioma del intercambio, pero analizarlos obliga a leer todo y a convertir texto. Los formatos por columnas como Parquet leen solo las columnas pedidas, saltan grupos de filas con las estadísticas del pie y comprimen mucho más gracias al diccionario y a las corridas, sobre todo si los datos están ordenados. Avro, por filas y con esquema obligatorio, sirve para los eventos y deja que los esquemas evolucionen con reglas. Y las particiones por fecha evitan abrir los archivos que la consulta no necesita.

## Pruébate

### Pruébate

- **¿Por qué un formato por columnas acelera una suma de montos pero no la lectura de un pedido completo?**
  Respuesta: Porque la suma lee solo la columna de montos, que está en un tramo continuo; el pedido completo necesita un valor de cada columna, repartidos en tramos distintos del archivo.
- **Un archivo Parquet tiene seis grupos de filas pero los pedidos se escribieron en desorden. ¿Cuántos grupos se saltan con el filtro «octubre»?**
  Respuesta: Probablemente ninguno: cada grupo tiene fechas de todo el año, así que el mínimo y el máximo de todos cubren octubre y el lector no puede descartar nada.
- **¿Por qué la codificación por diccionario funciona tan bien en la columna `estado` y tan mal en `pedido_id`?**
  Respuesta: Porque `estado` tiene seis valores distintos que se repiten miles de veces; `pedido_id` tiene un valor distinto en cada pedido, así que el diccionario sería tan grande como la columna.
- **La tienda agrega el campo `canal` al esquema Avro de los pedidos, con valor por omisión `"web"`. ¿Puede el lector nuevo leer los mensajes viejos?**
  Respuesta: Sí: es un cambio compatible hacia atrás. Al leer un mensaje viejo sin `canal`, el lector usa el valor por omisión.
- **¿Por qué no conviene particionar los pedidos por `cliente_id`?**
  Respuesta: Porque hay miles de clientes: se crearían miles de carpetas con archivos diminutos, y abrir muchos archivos pequeños cuesta más de lo que ahorra la poda.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es ORC y en qué se diferencia de Parquet? ¿Y Apache Arrow, que también es por columnas pero vive en memoria?
   Pista: busca «Arrow vs Parquet in-memory on-disk».
2. ¿Cómo guarda Parquet las columnas anidadas (listas y estructuras) con niveles de repetición y de definición?
   Pista: busca el artículo de Dremel de Google (2010).
3. ¿Qué son los filtros de Bloom que Parquet puede guardar por columna y cuándo ayudan más que el mínimo y el máximo?
4. ¿Qué diferencia hay entre los códecs Snappy, ZSTD, LZ4 y GZIP en velocidad y tasa de compresión?
   Pista: busca una comparación reciente con el mismo conjunto de datos.
5. ¿Qué es el problema de los archivos pequeños (*small files problem*) en un lago de datos y qué es la compactación?

## Para saber más

### Para saber más

- [Apache Parquet: documentación](https://parquet.apache.org/docs/) · formato, codificaciones y metadatos, en inglés
- [Apache Avro: especificación](https://avro.apache.org/docs/1.12.0/specification/) · esquemas y reglas de resolución entre escritor y lector, en inglés
- [DuckDB: lectura y escritura de Parquet](https://duckdb.org/docs/stable/data/parquet/overview) · con particiones y metadatos, en inglés
- [Dremel: Interactive Analysis of Web-Scale Datasets](https://research.google/pubs/dremel-interactive-analysis-of-web-scale-datasets-2/) · el artículo de Google que inspiró Parquet (2010), en inglés
