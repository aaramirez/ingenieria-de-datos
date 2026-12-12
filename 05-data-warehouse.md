---
titulo: "Data warehouse y modelado dimensional"
curso: "Ingeniería de datos"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/ingenieria-de-datos/05-data-warehouse.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Data warehouse y modelado dimensional

*El pipeline ya deja en el almacén las ventas por día, pero cada pregunta nueva de Elena obliga a escribir otra tabla. Este capítulo ordena el almacén de Tienda Ejemplo con el modelado dimensional: hechos y dimensiones, un esquema en estrella con su grano declarado y una dimensión que recuerda que Renata vivía en Quito cuando compró.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ingenieria-de-datos/05-data-warehouse.html.

## Para qué un almacén de datos: preguntas que cruzan toda la empresa

La primera semana con el pipeline, Elena Vargas hizo cuatro preguntas. ¿Cuánto vendió Electrónica en octubre? ¿Qué ciudades crecieron más durante la semana de descuentos? ¿Los clientes que compran por la app gastan más que los de la web? ¿Cuánto vendimos a clientes que se dieron de alta este año? Natalia Herrera respondió cada una con una tabla nueva: `ventas_categoria_mes`, `ventas_ciudad_semana`, `ventas_canal`… A la cuarta semana había once tablas, dos de ellas con cifras de octubre que no coincidían entre sí.

El problema no era el SQL. Era que el almacén no tenía forma: cada pregunta producía su propia tabla, con su propia versión de la verdad.

> **Imagínalo así.** Un supermercado no guarda la mercadería en el orden en que llegó el camión. La ordena por pasillos (lácteos, limpieza, panadería) y pone carteles. Así, cualquier cliente encuentra cualquier producto sin preguntarle al encargado, incluso una combinación que nadie había pensado: «todo lo que lleva mi receta». El modelado dimensional es poner pasillos y carteles en el almacén de datos.

Un **almacén de datos** (*data warehouse*) es una base pensada para analizar, no para operar. La base de la tienda, la de Diego Paz, es un sistema **OLTP** (*Online Transaction Processing*, procesamiento de transacciones en línea): miles de operaciones pequeñas por minuto, cada una sobre pocas filas, como crear un pedido o aprobar un pago. El almacén es un sistema **OLAP** (*Online Analytical Processing*, procesamiento analítico en línea): pocas consultas, cada una sobre millones de filas, como sumar todas las ventas de octubre por ciudad. El capítulo 01 presentó esta división; aquí se diseña el lado analítico.

Tres ideas definen un buen almacén:

- **Integra.** Junta datos de varias fuentes (la tienda, los pagos, la publicidad) con los mismos nombres y las mismas claves, para que una pregunta pueda cruzarlas.
- **Guarda historia.** La base de la tienda sabe dónde vive Renata hoy; el almacén debe saber dónde vivía el día que compró.
- **Es fácil de consultar.** Martín, y cualquier herramienta de tableros, debe poder responder una pregunta nueva sin pedirle una tabla a Natalia.

## Hechos y dimensiones: el método de Kimball

En 1996 Ralph Kimball publicó *The Data Warehouse Toolkit*, y su **modelado dimensional** (*dimensional modeling*) sigue siendo la forma más usada de dar estructura a un almacén. Parte de una observación: casi todas las preguntas de negocio tienen la misma forma, «cuánto (algo) por (algo)». Cuánto vendimos por ciudad. Cuántas unidades por producto. Cuánto por mes.

> **Imagínalo así.** Piensa en un ticket de caja. Las cifras (cantidad, precio, total) son lo que se mide. Todo lo demás es contexto: la fecha, la sucursal, el cajero, el producto. Los números se suman; el contexto sirve para filtrar y agrupar. Un ticket de caja ya es, casi, una fila de una tabla de hechos.

Esa forma da los dos tipos de tabla del modelo:

- La **tabla de hechos** (*fact table*) guarda las mediciones de un proceso de negocio: cada fila es un evento (una venta, un pago, una visita) con sus números, llamados **medidas** (*measures*), y con claves que apuntan al contexto. En la tienda, `fact_ventas` con `cantidad`, `precio_unitario` y `monto`.
- Las **tablas de dimensión** (*dimension tables*) guardan el contexto: quién, qué, cuándo, dónde. `dim_cliente` con el nombre y la ciudad, `dim_producto` con el nombre y la categoría, `dim_fecha` con el mes, el día de la semana y si era la semana de descuentos. Sus columnas son los **atributos** (*attributes*) por los que se filtra y se agrupa.

Kimball propone diseñar en cuatro pasos, en este orden:

1. **Elegir el proceso de negocio.** No «el área de ventas», sino un proceso que genera eventos: las ventas de la tienda.
2. **Declarar el grano.** Qué representa exactamente una fila de la tabla de hechos. Es la decisión más importante y tiene sección propia más abajo.
3. **Identificar las dimensiones.** Todo lo que describe el evento con el grano elegido: fecha, cliente, producto, canal.
4. **Identificar los hechos.** Los números que se miden con ese grano: cantidad y monto.

Dos detalles prácticos. Las dimensiones usan una **clave sustituta** (*surrogate key*), un número propio del almacén (`cliente_key`), en lugar de la clave del origen (`cliente_id`). Parece un capricho, pero es lo que permite guardar historia, como se verá con las mudanzas. Y no todas las medidas se pueden sumar: el `monto` es **aditivo** (se suma por cualquier dimensión), el saldo de una cuenta es **semiaditivo** (se suma entre cuentas, pero no entre días), y un porcentaje o un precio unitario **no es aditivo**: se recalcula a partir de sus partes.

*Diagrama: **El esquema en estrella de las ventas de Tienda Ejemplo.** Al centro, la tabla de hechos `fact_ventas` (borde azul grueso) con su grano escrito arriba: una línea de un pedido vendido. Arriba, sus claves hacia las dimensiones; abajo, las medidas que se suman. Alrededor, las tres dimensiones con su clave sustituta en negrita y la fila de Renata y del Parlante modelo D como ejemplo. Las líneas marcan relaciones de uno a muchos: un cliente, muchas líneas vendidas. En el recuadro rosa, la pregunta de Elena: una unión por dimensión.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/05-data-warehouse.html#05-diagrama-1))

## Esquema en estrella y copo de nieve

Con la tabla de hechos al centro y cada dimensión unida a ella por su clave, el dibujo parece una estrella, y así se llama: **esquema en estrella** (*star schema*). Responder «ventas de octubre por categoría y ciudad» es unir la tabla de hechos con tres dimensiones, filtrar y agrupar. Siempre es la misma forma de consulta, y por eso las herramientas de tableros la entienden sin ayuda.

Las dimensiones de una estrella están **desnormalizadas** a propósito: `dim_producto` repite «Electrónica» en cada uno de sus 33 productos de esa categoría. En una base operacional eso sería un error de diseño, porque cambiar el nombre de la categoría obliga a tocar 33 filas (la normalización está en el curso de [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html)). En un almacén se acepta: las dimensiones son chicas comparadas con los hechos, se escriben una vez por noche y se leen miles de veces.

Si las dimensiones se normalizan (la categoría en su propia tabla, la ciudad en otra, el país en otra) el dibujo se ramifica y se llama **esquema de copo de nieve** (*snowflake schema*). Ahorra repeticiones a cambio de más uniones en cada consulta.

*Diagrama: **Estrella frente a copo de nieve.** A la izquierda, la estrella: tres dimensiones anchas, cada una a un salto de la tabla de hechos. A la derecha, el mismo modelo normalizado: el mes, la categoría, la ciudad y el país salen a tablas propias, y preguntar «ventas por país» exige tres uniones en lugar de una. Abajo, lo que gana y lo que cuesta cada forma. La recomendación general es la estrella, salvo que una jerarquía sea enorme o la compartan muchas dimensiones.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/05-data-warehouse.html#05-diagrama-2))

### Práctica (en la terminal): Arma la estrella de la tienda en DuckDB

Vas a construir `dim_fecha`, `dim_cliente`, `dim_producto` y `fact_ventas` en `almacen.duckdb` y responder tres preguntas de Elena. Trabaja en `datos-tienda` con el entorno virtual activado. Antes, vuelve a crear la base desde cero (`python generar_tienda.py` en Windows, `python3 generar_tienda.py` en macOS y Linux) para que la clienta Renata siga en Quito.

```
"""Arma el esquema en estrella de las ventas en el almacén (DuckDB)."""
import duckdb

alm = duckdb.connect("almacen.duckdb")
alm.execute("INSTALL sqlite; LOAD sqlite;")
alm.execute("ATTACH 'tienda.db' AS tienda (TYPE sqlite, READ_ONLY)")

# Dimensión de fechas: una fila por día, con los atributos por los que se pregunta
alm.execute("""
    CREATE OR REPLACE TABLE dim_fecha AS
    SELECT CAST(strftime(f, '%Y%m%d') AS INTEGER) AS fecha_key, f::DATE AS fecha,
           year(f) AS anio, month(f) AS mes, strftime(f, '%Y-%m') AS anio_mes,
           isodow(f) AS dia_semana, isodow(f) >= 6 AS fin_de_semana,
           f BETWEEN DATE '2026-10-19' AND DATE '2026-10-25' AS semana_descuentos
    FROM range(DATE '2026-01-01', DATE '2027-01-01', INTERVAL 1 DAY) t(f)""")

# Dimensión de clientes (tipo 1: se sobrescribe), con la ciudad ya limpia
alm.execute("""
    CREATE OR REPLACE TABLE dim_cliente AS
    WITH canon(ciudad) AS (VALUES ('Lima'), ('Bogotá'), ('Ciudad de México'), ('Santiago'),
         ('Quito'), ('Guadalajara'), ('Medellín'), ('Guayaquil'), ('Santo Domingo'), ('Panamá'))
    SELECT row_number() OVER (ORDER BY c.cliente_id) AS cliente_key, c.cliente_id, c.nombre,
           coalesce(k.ciudad, trim(c.ciudad)) AS ciudad, c.fecha_alta::DATE AS fecha_alta
    FROM tienda.clientes c
    LEFT JOIN canon k ON strip_accents(lower(trim(c.ciudad))) = strip_accents(lower(k.ciudad))""")

alm.execute("""
    CREATE OR REPLACE TABLE dim_producto AS
    SELECT row_number() OVER (ORDER BY producto_id) AS producto_key, producto_id, sku, nombre,
           categoria, CAST(precio AS DECIMAL(10,2)) AS precio_lista
    FROM tienda.productos""")

# Tabla de hechos. Grano: una línea de un pedido vendido
alm.execute("""
    CREATE OR REPLACE TABLE fact_ventas AS
    SELECT CAST(strftime(CAST(p.creado_en AS TIMESTAMP), '%Y%m%d') AS INTEGER) AS fecha_key,
           dc.cliente_key, dp.producto_key, p.pedido_id, d.linea, p.canal,
           d.cantidad, CAST(d.precio_unitario AS DECIMAL(10,2)) AS precio_unitario,
           CAST(d.cantidad * d.precio_unitario AS DECIMAL(12,2)) AS monto
    FROM tienda.pedidos p
    JOIN tienda.detalle_pedido d ON d.pedido_id = p.pedido_id
    JOIN dim_cliente dc ON dc.cliente_id = p.cliente_id
    JOIN dim_producto dp ON dp.producto_id = d.producto_id
    WHERE p.estado IN ('pagado', 'enviado', 'entregado')""")

for t in ("dim_fecha", "dim_cliente", "dim_producto", "fact_ventas"):
    print(f"{t:<13}{alm.execute(f'SELECT COUNT(*) FROM {t}').fetchone()[0]:>8} filas")
```

```
"""Tres preguntas de Elena, respondidas con el esquema en estrella."""
import duckdb

alm = duckdb.connect("almacen.duckdb", read_only=True)

print("Ventas netas por mes")
alm.sql("""
    SELECT f.anio_mes, SUM(v.monto) AS ventas_netas, COUNT(DISTINCT v.pedido_id) AS pedidos
    FROM fact_ventas v JOIN dim_fecha f USING (fecha_key)
    GROUP BY f.anio_mes ORDER BY f.anio_mes""").show()

print("Octubre: las cinco combinaciones de ciudad y categoría que más venden")
alm.sql("""
    SELECT c.ciudad, p.categoria, SUM(v.monto) AS ventas
    FROM fact_ventas v
    JOIN dim_fecha f USING (fecha_key)
    JOIN dim_cliente c USING (cliente_key)
    JOIN dim_producto p USING (producto_key)
    WHERE f.anio_mes = '2026-10'
    GROUP BY ALL ORDER BY ventas DESC LIMIT 5""").show()

print("Octubre: venta promedio por día, con y sin semana de descuentos")
alm.sql("""
    SELECT f.semana_descuentos, round(SUM(v.monto) / COUNT(DISTINCT f.fecha), 2) AS ventas_por_dia
    FROM fact_ventas v JOIN dim_fecha f USING (fecha_key)
    WHERE f.anio_mes = '2026-10' GROUP BY ALL""").show()
```

1. Guarda el primer script como `estrella.py` y el segundo como `preguntas.py`, y córrelos:

```
# Windows
python estrella.py
python preguntas.py

# macOS y Linux
python3 estrella.py
python3 preguntas.py
```

2. Cuenta las uniones de la segunda pregunta. Después escribe tú una cuarta: ventas de octubre por canal y día de la semana. No hace falta tocar `estrella.py`.

**Qué observar:** la tabla de hechos tiene 102.232 filas y las dimensiones, 365, 5.000 y 200. La serie mensual coincide con las barras del tablero y octubre da **US$ 782.785,77 en 8.376 pedidos**. Lima y Electrónica encabezan la segunda tabla con US$ 72.026,16, y sin ciudades repetidas por mayúsculas o espacios: la limpieza se hizo una vez, en la dimensión, y la heredan todas las consultas. Durante la semana de descuentos se vendió en promedio US$ 33.159,94 por día, contra US$ 22.944,42 el resto de octubre. Las tres preguntas usan la misma forma (hechos, uniones a dimensiones, filtro, agrupación), y la cuarta también.

## El grano de una tabla de hechos

El **grano** (*grain*) es la respuesta a «¿qué representa una fila de esta tabla?». No se deduce de las columnas: se declara antes de diseñar, por escrito, en una frase. Para `fact_ventas`: «una fila por cada línea de un pedido vendido (pagado, enviado o entregado)».

> **Imagínalo así.** Una foto se puede tomar con una cámara de alta resolución y achicar después; al revés no se puede: de una foto pixelada no sale la cara de nadie. El grano fino es la foto en alta resolución: siempre puedes resumir. El grano grueso es la foto ya achicada: lo que no quedó, no vuelve.

El grano decide qué preguntas se pueden responder. Con una fila por línea de pedido se puede sumar por producto, por pedido, por cliente o por día. Con una fila por pedido se pierde el producto, porque un pedido mezcla varios. Con una fila por día y categoría se pierde quién compró. Kimball recomienda empezar por el **grano atómico**, el más fino que entrega el proceso, porque las preguntas que el negocio todavía no hizo son las que más cuestan después.

Dos errores frecuentes:

- **Mezclar granos en una misma tabla.** Una tabla con filas por línea y, debajo, filas de «total del pedido» suma todo dos veces.
- **Agregar medidas que no se pueden agregar.** En una tabla por día y categoría, la columna «pedidos» no se puede sumar entre categorías: un pedido con un Parlante y un Reloj de pared cuenta una vez en Electrónica y otra en Hogar.

> **Laboratorio interactivo: Construye la tabla de hechos de ventas: elige el grano y mira cómo cambian las respuestas**
>
> Once líneas vendidas del 14 de octubre, entre ellas las del pedido 59521 de Renata. Elige el grano de `fact_ventas` y mira cuántas filas tiene la tabla y cuáles de las seis preguntas de Elena y Martín puede responder. Fíjate en la pregunta del ticket promedio con el grano «un día por categoría»: se puede calcular, pero da mal.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/05-data-warehouse.html#05-lab-1

El laboratorio muestra el trato: 304 filas por día alcanzan para una sola pregunta, y las 102.232 líneas responden todas. En un almacén columnar (capítulo 03) cien mil filas no pesan; ni siquiera cien millones. Si una consulta frecuente se vuelve lenta, se agrega una tabla resumida **además** de la atómica, nunca en su lugar.

## *Slowly changing dimensions*: tipos 1, 2 y 3

El 1 de noviembre, Renata Ortiz se mudó de Quito a Lima, y la base de la tienda lo registró como cualquier sistema operacional: sobrescribió la ciudad. Para la tienda está bien, porque necesita saber adónde mandar el próximo pedido. Para el almacén es un problema: si `dim_cliente` también sobrescribe, las compras que Renata hizo en Quito en octubre aparecen de golpe como ventas de Lima, y el informe de octubre que Elena presentó la semana pasada ya no da lo mismo.

> **Imagínalo así.** Un pasaporte se renueva con la dirección nueva, pero los sellos de los viajes anteriores no se borran ni se cambian de país. Si en 2025 entraste a Chile, eso queda escrito aunque hoy vivas en otro lado. Una dimensión con historia funciona como ese pasaporte: el dato actual cambia, lo que pasó antes queda como pasó.

Las dimensiones cuyos atributos cambian de vez en cuando se llaman ***slowly changing dimensions*** (SCD, dimensiones de cambio lento). Kimball numeró las formas de tratarlas; las tres clásicas son:

- **Tipo 1: sobrescribir.** Se reemplaza el valor viejo por el nuevo. No guarda historia. Es lo correcto para correcciones: si la ciudad de un cliente estaba escrita «quito » con minúscula y un espacio, nadie quiere conservar ese error.
- **Tipo 2: agregar una fila.** Se cierra la fila vigente (con una fecha `valido_hasta` y la marca `es_actual = false`) y se agrega otra con el valor nuevo, **con una clave sustituta nueva**. Cada compra queda unida a la clave que estaba vigente el día en que ocurrió. Es la forma de guardar historia completa, y la más usada para atributos que alteran los informes.
- **Tipo 3: agregar una columna.** Se guarda el valor actual y el anterior en dos columnas (`ciudad_actual`, `ciudad_anterior`). Sirve para un cambio único y planeado, como una reorganización de zonas de venta que se quiere comparar «con la regla vieja y con la nueva». No dice cuándo cambió, ni recuerda más de un cambio.

*Diagrama: **Las tres respuestas a la mudanza de Renata.** Arriba, el cambio tal como llega del origen (ámbar). Debajo, la fila o las filas de Renata en `dim_cliente` con cada tipo: en amarillo lo sobrescrito, en verde la fila nueva. El recuadro de abajo de cada columna dice cómo queda el informe de las compras de octubre de Renata (US$ 192,31): tipo 1 las muda a Lima, tipo 2 las deja en Quito y tipo 3 deja elegir entre la ciudad actual y la anterior. La franja azul resume cuándo conviene cada uno.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/05-data-warehouse.html#05-diagrama-3))

La clave sustituta es la que hace funcionar al tipo 2. La tabla de hechos no guarda `cliente_id = 1042`, que es el mismo antes y después de la mudanza, sino `cliente_key`: 42 para las compras de Renata cuando vivía en Quito y 5001 para las que haga desde Lima. Al cargar cada venta, el pipeline busca la fila de la dimensión vigente ese día y guarda su clave. Así, «ventas por ciudad» sigue siendo una unión simple, sin fechas en la consulta.

> **Laboratorio interactivo: Un cliente cambia de ciudad: la misma dimensión con SCD tipo 1 y tipo 2**
>
> Mueve la línea del tiempo de Renata: el 1 de noviembre se muda a Lima, el 20 compra desde allí (un pedido de ejemplo) y en febrero se muda otra vez. Con cada tipo de dimensión mira sus filas en `dim_cliente`, la clave que guarda cada compra y si el informe de ventas por ciudad coincide con lo que de verdad pasó.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/05-data-warehouse.html#05-lab-2

### Práctica (en la terminal): Una dimensión tipo 2 que recuerda la mudanza de Renata

Vas a crear `dim_cliente_historia` como SCD tipo 2, avanzar la tienda un día (el 1 de noviembre Renata se muda a Lima) y comparar el informe con la dimensión tipo 1 de la práctica anterior. Necesitas el almacén de la práctica anterior, hecho con la base recién creada.

```
"""Mantiene dim_cliente_historia como SCD tipo 2: cada cambio de ciudad abre una fila nueva."""
import duckdb

alm = duckdb.connect("almacen.duckdb")
alm.execute("INSTALL sqlite; LOAD sqlite;")
alm.execute("ATTACH 'tienda.db' AS tienda (TYPE sqlite, READ_ONLY)")
alm.execute("CREATE SEQUENCE IF NOT EXISTS sec_cliente START 1")
alm.execute("""
    CREATE TABLE IF NOT EXISTS dim_cliente_historia (
        cliente_key INTEGER DEFAULT nextval('sec_cliente'), cliente_id INTEGER,
        nombre VARCHAR, ciudad VARCHAR, valido_desde TIMESTAMP, valido_hasta TIMESTAMP,
        es_actual BOOLEAN)""")
# Foto de hoy del origen, con la ciudad limpia como en estrella.py
alm.execute("""
    CREATE OR REPLACE TEMP TABLE origen AS
    WITH canon(ciudad) AS (VALUES ('Lima'), ('Bogotá'), ('Ciudad de México'), ('Santiago'),
         ('Quito'), ('Guadalajara'), ('Medellín'), ('Guayaquil'), ('Santo Domingo'), ('Panamá'))
    SELECT c.cliente_id, c.nombre, coalesce(k.ciudad, trim(c.ciudad)) AS ciudad,
           CAST(c.actualizado_en AS TIMESTAMP) AS actualizado_en
    FROM tienda.clientes c
    LEFT JOIN canon k ON strip_accents(lower(trim(c.ciudad))) = strip_accents(lower(k.ciudad))""")

alm.execute("BEGIN TRANSACTION")
# 1. Cerrar la versión vigente de quien cambió de ciudad
cerradas = alm.execute("""
    UPDATE dim_cliente_historia h SET valido_hasta = o.actualizado_en, es_actual = false
    FROM origen o
    WHERE h.cliente_id = o.cliente_id AND h.es_actual AND h.ciudad <> o.ciudad""").fetchone()[0]
# 2. Abrir una versión nueva para los cambiados y para los clientes que no estaban
nuevas = alm.execute("""
    INSERT INTO dim_cliente_historia (cliente_id, nombre, ciudad, valido_desde, valido_hasta, es_actual)
    SELECT o.cliente_id, o.nombre, o.ciudad,
           CASE WHEN EXISTS (SELECT 1 FROM dim_cliente_historia x WHERE x.cliente_id = o.cliente_id)
                THEN o.actualizado_en ELSE TIMESTAMP '1900-01-01' END,
           TIMESTAMP '9999-12-31', true
    FROM origen o
    WHERE NOT EXISTS (SELECT 1 FROM dim_cliente_historia h
                      WHERE h.cliente_id = o.cliente_id AND h.es_actual)
    ORDER BY o.cliente_id""").fetchone()[0]
alm.execute("COMMIT")
print(f"{cerradas} versiones cerradas, {nuevas} versiones nuevas")
```

```
"""Las ventas de Renata Ortiz por ciudad, con la dimensión tipo 1 y con la tipo 2."""
import duckdb

alm = duckdb.connect("almacen.duckdb")
alm.sql("SELECT * FROM dim_cliente_historia WHERE cliente_id = 1042 ORDER BY valido_desde").show()
print("Tipo 1 (dim_cliente): la ciudad de hoy para toda la historia")
alm.sql("""
    SELECT c.ciudad, SUM(v.monto) AS ventas FROM fact_ventas v
    JOIN dim_cliente c USING (cliente_key) WHERE c.cliente_id = 1042 GROUP BY ALL""").show()
print("Tipo 2 (dim_cliente_historia): la ciudad que tenía el día de cada compra")
alm.sql("""
    SELECT h.ciudad, SUM(v.monto) AS ventas FROM fact_ventas v
    JOIN dim_fecha f USING (fecha_key)
    JOIN dim_cliente c USING (cliente_key)
    JOIN dim_cliente_historia h ON h.cliente_id = c.cliente_id
     AND f.fecha >= h.valido_desde AND f.fecha < h.valido_hasta
    WHERE c.cliente_id = 1042 GROUP BY ALL""").show()
```

1. Guarda los scripts como `scd2.py` y `renata.py`. Corre la carga inicial de la dimensión, avanza la tienda un día, vuelve a cargar la dimensión, reconstruye la estrella (que sobrescribe `dim_cliente`, tipo 1) y compara:

```
# Windows
python scd2.py
python generar_tienda.py --avanzar
python scd2.py
python estrella.py
python renata.py

# macOS y Linux
python3 scd2.py
python3 generar_tienda.py --avanzar
python3 scd2.py
python3 estrella.py
python3 renata.py
```

2. Vuelve a correr `python preguntas.py` (o `python3`) y mira la fila de octubre.

**Qué observar:** la primera carga abre 5.000 versiones; después de avanzar, la segunda cierra 3 y abre 3: las tres mudanzas del día. Renata tiene ahora dos filas, Quito hasta el 1 de noviembre a las 06:35:32 y Lima desde entonces, con claves distintas. Con la dimensión tipo 1, sus US$ 300,71 de compras de todo el año aparecen en Lima; con la tipo 2, en Quito, donde de verdad vivía. Para ver el ejemplo con pocas líneas, `renata.py` une por fecha y `cliente_id`; en un almacén en producción, cada fila de `fact_ventas` guardaría directamente la clave vigente el día de la venta. Y mira la fila de octubre en `preguntas.py`: ahora dice US$ 782.625,71 en 8.374 pedidos, porque dos pedidos de octubre se devolvieron el 1 de noviembre. No es un error: el estado del pedido cambió y la definición lo excluye. Cómo se anuncia y se versiona un cambio así es tema del capítulo 12.

> **Un caso real.** **El vendedor que cambió de zona.** Un caso clásico en empresas con fuerza de ventas: una vendedora pasa de la zona Norte a la zona Sur a mitad de año y la dimensión de vendedores se actualiza con tipo 1. Al día siguiente, el informe de cumplimiento muestra que la zona Norte nunca llegó a su meta del primer semestre y que la Sur la superó con creces, porque todas las ventas de la vendedora se mudaron con ella. Las comisiones del semestre, ya pagadas, dejan de cuadrar con el informe. La corrección fue la de este capítulo: el atributo «zona» pasó a tipo 2, y la regla quedó escrita en el diccionario del almacén para cada atributo de cada dimensión.

## Almacenes del mercado: BigQuery, Snowflake, Redshift y DuckDB para empezar

El modelado dimensional no depende del motor: una estrella es una estrella en cualquier base. Lo que cambia entre los almacenes del mercado es cómo guardan y procesan los datos y cómo se pagan. A noviembre de 2026, algunos ejemplos públicos, sin orden de preferencia:

| Almacén | Qué lo caracteriza |
|---|---|
| **Google BigQuery** | Sin servidores que administrar: se cargan tablas y se consulta; se paga por los datos que lee cada consulta o por capacidad reservada |
| **Snowflake** | Separa el almacenamiento de los «almacenes virtuales» de cómputo, que se encienden, se apagan y se agrandan por separado; corre sobre varias nubes |
| **Amazon Redshift** | El almacén de AWS, en clúster o en modo sin servidor, integrado con el resto de esa nube |
| **DuckDB** | Gratuito y de código abierto, corre dentro de tu programa o en tu computadora, sin servidor; ideal para aprender, para equipos chicos y para procesar archivos |

Otros nombres que aparecen en el mismo espacio son Azure Synapse y Microsoft Fabric, Databricks SQL y ClickHouse. Todos comparten lo esencial que viste en el capítulo 03: guardan por columnas, comprimen y leen solo las columnas que pide la consulta. Por eso una estrella con columnas anchas y cien millones de filas en la tabla de hechos sigue respondiendo en segundos.

Para Tienda Ejemplo, Natalia eligió empezar con DuckDB: los datos caben de sobra en una máquina, no hay cuentas que pagar y todo lo que construya (las tablas, el SQL, las pruebas) se traslada casi sin cambios a cualquiera de los otros si la tienda crece. La decisión de cambiar de motor se toma cuando lo pida el volumen o el número de personas consultando a la vez, no antes.

> **En la práctica.** **El diccionario de una sola página.** Natalia dejó junto al almacén una tabla que se lee en un minuto: para cada tabla de hechos, su grano en una frase; para cada dimensión, sus atributos y el tipo de SCD de cada uno. `dim_cliente`: nombre tipo 1 (las correcciones no necesitan historia), ciudad tipo 2, correo tipo 1. Cuando Irene Castro, la científica de datos, preguntó si podía usar la ciudad para su modelo de demanda, la respuesta estaba escrita: sí, y con la ciudad que el cliente tenía el día de cada compra.

## La idea clave

Un almacén ordenado se modela por procesos de negocio: una tabla de hechos con medidas y un grano escrito en una frase, y dimensiones anchas a un salto, en estrella. El grano más fino responde las preguntas que todavía nadie hizo, y las dimensiones que cambian se tratan a propósito: tipo 1 para corregir, tipo 2 para guardar historia con una clave sustituta nueva, tipo 3 para un cambio único que se quiere comparar.

## Pruébate

### Pruébate

- **En `fact_ventas`, ¿qué columnas son medidas y cuáles son claves a dimensiones?**
  Respuesta: Medidas: `cantidad`, `precio_unitario` y `monto` (solo `cantidad` y `monto` se suman). Claves: `fecha_key`, `cliente_key` y `producto_key`; `pedido_id` y `linea` son datos del evento que no apuntan a ninguna dimensión.
- **¿Por qué el precio unitario no se suma, aunque sea un número de la tabla de hechos?**
  Respuesta: Porque no es aditivo: sumar precios de distintas líneas no significa nada. Se suman `monto` y `cantidad`, y el precio promedio se recalcula como uno dividido por el otro.
- **Una tabla tiene una fila por día y categoría con la columna `pedidos`. ¿Por qué no se puede obtener el total de pedidos del día sumando esa columna?**
  Respuesta: Porque un pedido con productos de dos categorías aparece en las dos filas; la suma lo cuenta dos veces. Con el grano de línea se cuentan los `pedido_id` distintos.
- **Un cliente escribió mal su correo y lo corrige. ¿Qué tipo de SCD usarías para el correo y por qué?**
  Respuesta: Tipo 1: es una corrección, no un cambio de la realidad, y nadie necesita conservar el correo equivocado.
- **Con SCD tipo 2, ¿por qué la tabla de hechos guarda `cliente_key` y no `cliente_id`?**
  Respuesta: Porque `cliente_id` es el mismo antes y después del cambio; la clave sustituta distingue cada versión del cliente, y así cada venta queda unida a la versión vigente el día en que ocurrió.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los tipos 4, 6 y 7 de *slowly changing dimensions* y qué problema de los tipos 1, 2 y 3 intenta resolver cada uno?
   Pista: busca la lista de técnicas del Kimball Group.
2. ¿Qué es una tabla de hechos sin hechos (*factless fact table*) y qué pregunta respondería en la tienda?
3. ¿Qué es una dimensión «basura» (*junk dimension*) y cuándo conviene juntar varios indicadores pequeños en ella?
4. ¿Cómo maneja una tabla de hechos los eventos que llegan tarde, por ejemplo un pedido de octubre que se carga en diciembre, cuando la dimensión del cliente ya tiene una versión más nueva?
5. ¿Qué es una dimensión que cumple varios roles (*role-playing dimension*) y cómo usarías `dim_fecha` a la vez para la fecha del pedido y la de entrega?

## Para saber más

### Para saber más

- [Dimensional Modeling Techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/) · el catálogo de técnicas del Kimball Group, en inglés
- [Type 2: Add New Row](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/type-2/) · la SCD tipo 2 explicada por el Kimball Group, en inglés
- [SQLite Extension de DuckDB](https://duckdb.org/docs/stable/core_extensions/sqlite) · cómo leer la base de la tienda desde DuckDB, en inglés
