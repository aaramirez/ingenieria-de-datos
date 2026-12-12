---
titulo: "Streaming: Kafka como plataforma de datos"
curso: "Ingeniería de datos"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/ingenieria-de-datos/08-streaming.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Streaming: Kafka como plataforma de datos

*Algunos datos no pueden esperar a la carga de la noche. Este capítulo muestra cómo funciona un flujo de eventos que no se detiene: el registro de Kafka con sus temas, particiones y desplazamientos, las ventanas de tiempo, los pedidos que llegan tarde, las garantías de entrega y las arquitecturas Lambda y Kappa.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ingenieria-de-datos/08-streaming.html.

La semana de descuentos del 19 al 25 de octubre fue la mejor de la historia de Tienda Ejemplo: 60 % más pedidos que una semana normal. También fue la más nerviosa. Elena Vargas quería saber, mientras pasaba, cuántos pedidos entraban cada cinco minutos, para decidir si alargaba una oferta relámpago o la cortaba antes. El tablero se actualizaba cada quince minutos, con los micro-lotes que Natalia montó en el capítulo 04, y Elena miraba el reloj.

Para el próximo evento, Natalia quiere algo distinto: que cada pedido llegue al tablero segundos después del clic. Eso no es un lote más frecuente; es otra forma de pensar los datos, como un flujo que no se termina nunca. Este capítulo arma esa pieza: el registro de eventos en el centro, las ventanas que cortan el flujo en trozos que se pueden contar, los pedidos que llegan tarde y la promesa de que cada pago se cuente una sola vez.

## El registro como estructura central: temas, particiones y desplazamientos

En un lote, los datos están quietos: una tabla, un archivo, algo que tiene principio y fin. En **streaming** (*procesamiento de flujos*), los datos son **eventos** (*events*): registros de algo que pasó, con su hora, que llegan uno detrás de otro y no paran. «Renata creó el pedido 59521 a las 19:32:05». «El pago 61561 se aprobó a las 19:35:05».

La estructura que ordena ese flujo es sorprendentemente simple: un **registro** (*log*), una lista a la que solo se le agregan cosas al final y que nunca se modifica.

> **Imagínalo así.** Piensa en el libro de actas de un edificio. Cada novedad se anota en la línea siguiente, con fecha, y nadie borra ni corrige una línea vieja: si hubo un error, se anota otra línea que lo corrige. Cualquier vecino puede leer el libro desde donde se quedó la última vez, y dos vecinos pueden leerlo al mismo tiempo, cada uno por su página, sin molestarse.

**Apache Kafka**, creado en LinkedIn y publicado como código abierto en 2011, es la implementación más usada de esa idea. Sus piezas:

- **Tema** (*topic*): un registro con nombre, como `pedidos` o `pagos`. Es el equivalente a una tabla, pero de eventos.
- **Partición** (*partition*): cada tema se divide en varios registros independientes que viven en distintos servidores, para repartir la carga. Dentro de una partición, el orden está garantizado; entre particiones, no.
- **Desplazamiento** (*offset*): el número de posición de cada mensaje dentro de su partición: 0, 1, 2… Es la dirección exacta de un evento.
- **Productor** (*producer*): el programa que escribe eventos en un tema. Elige la partición con un hash de la **clave** del mensaje: si la clave es `pedido_id`, todos los eventos del pedido 59521 caen en la misma partición y se leen en orden.
- **Consumidor** (*consumer*): el programa que lee. Los consumidores se organizan en **grupos de consumidores** (*consumer groups*): dentro de un grupo, cada partición la lee un solo consumidor, y así el grupo se reparte el trabajo; grupos distintos leen el mismo tema por separado, cada uno con sus propios desplazamientos.
- **Retención** (*retention*): cuánto tiempo se guardan los mensajes, por defecto siete días, aunque ya los hayan leído todos. Leer no borra.

Los servidores que guardan las particiones se llaman **brokers**, y cada partición tiene copias en varios de ellos por si uno se cae.

*Diagrama: **El tema `pedidos` de Tienda Ejemplo, con tres particiones.** A la izquierda, dos productores (ámbar, fuentes): la app de la tienda y el conector de CDC, que escriben al final de cada partición según el hash de `pedido_id`. En el centro, las tres particiones como filas de celdas verdes (ingesta), numeradas por su desplazamiento; la celda gris del 0 ya caducó por la retención. A la derecha, dos grupos de consumidores que leen a su ritmo: las rayas moradas debajo de las celdas marcan hasta dónde llegó el conteo en vivo, casi al final, y las azules, hasta dónde llegó la carga al lago, que va más atrás. La franja de abajo resume la retención: leer no borra.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/08-streaming.html#08-diagrama-1))

Dos consecuencias de este diseño explican por qué el registro está en el centro de tantas plataformas. Primera: el productor no sabe quién lo lee, así que se pueden agregar consumidores nuevos sin tocar la app. Segunda: como los mensajes se guardan días o semanas y cada grupo controla su desplazamiento, un consumidor puede volver atrás y **reprocesar** (*replay*) lo que ya leyó, por ejemplo después de corregir un error en su código.

## Kafka como plataforma de datos

Kafka nació para mover eventos entre los servicios de una aplicación, y ese uso, la **mensajería entre servicios**, se estudia en [Backend y APIs](https://aaramirez.github.io/backend/temario.html). Aquí interesa otro: Kafka como la tubería central de la plataforma de datos, por donde entran los cambios de todas las fuentes y de donde salen hacia el lago, el almacén y los procesos en vivo.

Para eso, alrededor de los brokers hay un ecosistema:

- **Kafka Connect**: un marco para mover datos entre Kafka y otros sistemas sin escribir código, con **conectores de origen** (*source connectors*), que leen de una base o una API y escriben en un tema, y **conectores de destino** (*sink connectors*), que leen un tema y escriben en almacenamiento de objetos, un almacén o un buscador.
- **Debezium**, el conector de CDC del capítulo 02, es un conector de origen de Kafka Connect: lee el registro de la base de Diego y publica cada INSERT, UPDATE y DELETE como un evento en un tema por tabla.
- Un **registro de esquemas** (*schema registry*) guarda el esquema de los mensajes, normalmente en Avro, Protobuf o JSON Schema, y rechaza los cambios que romperían a los consumidores. Es la versión en flujo de la evolución de esquemas del capítulo 03.

Con esas piezas, la plataforma de la tienda cambia de forma: Debezium publica los cambios de `pedidos`, `pagos` y `clientes` en temas de Kafka; un conector de destino los escribe cada pocos minutos en el lago, como capa de bronce; y un proceso de streaming los cuenta en vivo para el tablero de la oferta relámpago.

A noviembre de 2026, además de Kafka (de código abierto, con servicios administrados de varios proveedores) hay alternativas compatibles con su protocolo, como Redpanda, y servicios propios de cada nube con ideas parecidas, como Amazon Kinesis o Google Pub/Sub. Apache Pulsar es otra opción de código abierto. Desde Kafka 4.0, publicado en 2025, los brokers se coordinan solos con un protocolo propio (KRaft) y ya no necesitan el sistema aparte (ZooKeeper) que exigían las versiones anteriores.

## Tiempo del evento frente a tiempo de proceso, y los datos que llegan tarde

En streaming, cada evento tiene dos horas, y confundirlas es el error más común.

- El **tiempo del evento** (*event time*): cuándo pasó en el mundo. El pedido 59521 se creó a las 19:32:05; esa hora viaja dentro del mensaje.
- El **tiempo de proceso** (*processing time*): cuándo lo vio el sistema que lo procesa. Puede ser un segundo después o, si el celular de la clienta estaba sin señal, varios minutos después.

> **Imagínalo así.** Las postales de un viaje llegan a casa en desorden: la de Cusco, enviada el lunes, llega el viernes; la de Lima, enviada el miércoles, llega el jueves. Si ordenas el álbum por el día en que llegaron, el viaje queda al revés. Para contar el viaje bien, hay que mirar la fecha del matasellos, no la del buzón. Y alguien tiene que decidir cuánto esperar antes de cerrar el álbum, por si todavía falta una postal.

Los eventos llegan tarde y desordenados por razones comunes: una app que guarda los eventos mientras el celular no tiene red y los envía al recuperar la señal, un reintento después de un error, una partición de Kafka que se atrasó o un servidor con el reloj desfasado. Si el tablero cuenta por tiempo de proceso, un corte de red de dos minutos hace aparecer una caída de ventas falsa y luego un pico falso. Por eso, para preguntas de negocio («¿cuántos pedidos hubo entre las 20:00 y las 20:05?»), se cuenta por tiempo del evento.

Eso crea un problema: ¿cuándo se sabe que ya llegaron todos los pedidos de las 20:00 a las 20:05? Nunca con certeza. Los motores de streaming lo resuelven con una **marca de agua** (*watermark*): una afirmación del tipo «ya no espero eventos con hora anterior a X». La forma más común de calcularla es tomar la mayor hora de evento vista hasta ahora y restarle una tolerancia: si la tolerancia es de dos minutos y ya llegó un pedido de las 20:07:30, la marca de agua está en las 20:05:30, y la ventana de 20:00 a 20:05 se puede cerrar y publicar.

Es la misma palabra del capítulo 02, con otro sentido. Allá, la marca de agua era la última `actualizado_en` leída del origen, para saber desde dónde seguir la carga incremental. Aquí, es el punto del tiempo del evento hasta el cual el motor considera que la información está completa.

Un evento que llega cuando la marca de agua ya pasó el final de su ventana es un **evento tardío** (*late event*). El motor puede descartarlo, enviarlo a una salida aparte para revisarlo o, si se configuró una **tolerancia adicional** (*allowed lateness*), corregir la ventana ya publicada y emitir el conteo nuevo.

*Diagrama: **Dos relojes y tres tipos de ventana.** Arriba, cinco pedidos: cada punto azul está en su hora del evento, y la flecha baja hasta su hora de proceso. Casi todas las flechas bajan rectas (llegaron en segundos); la roja llegó cuatro minutos tarde, después de un pedido que ocurrió más tarde que él. Abajo, la misma línea de tiempo cortada de tres maneras, siempre sobre la hora del evento: ventanas fijas de cinco minutos, deslizantes de diez minutos que empiezan cada cinco, y de sesión, que agrupan pedidos mientras no pasen cinco minutos sin actividad.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/08-streaming.html#08-diagrama-2))

## Ventanas fijas, deslizantes y de sesión

Un flujo no termina, así que no se puede «sumar todo». Se suma por **ventanas** (*windows*): trozos de tiempo que se cierran, se cuentan y se publican. Hay tres tipos básicos:

- **Ventanas fijas** (*tumbling windows*): de tamaño fijo, una detrás de otra, sin solaparse. Cada evento cae en exactamente una. Sirven para «pedidos cada cinco minutos».
- **Ventanas deslizantes** (*sliding* o *hopping windows*): de tamaño fijo, pero empiezan cada cierto intervalo más corto que su tamaño, así que se solapan y cada evento cuenta en varias. Sirven para «pedidos de los últimos 30 minutos, actualizado cada 5», una curva suave que no salta en cada corte.
- **Ventanas de sesión** (*session windows*): no tienen tamaño fijo. Se abren con un evento y se cierran cuando pasa cierto tiempo sin eventos de esa clave. Sirven para agrupar la actividad de cada cliente en la app: una sesión de compras termina cuando deja de tocar la pantalla por media hora.

> **Laboratorio interactivo: Conteo de pedidos por ventanas en vivo**
>
> Treinta minutos de pedidos de una noche de la semana de descuentos, con una ráfaga y un hueco. Elige el tipo de ventana y su tamaño, y pulsa «Reproducir en vivo»: mira cómo se abren las ventanas (punteadas), cuándo se cierran y publican su conteo, y compara la suma de los conteos con el total de pedidos en cada tipo.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/08-streaming.html#08-lab-1

Cada ventana abierta es **estado** (*state*) que el motor guarda en memoria: el conteo parcial de cada ventana de cada clave. Con ventanas de sesión por cliente y cien mil clientes activos, son cien mil conteos vivos. Ese estado se respalda periódicamente en disco o en almacenamiento de objetos para que, si el proceso se cae, retome sin perder la cuenta.

> **Laboratorio interactivo: Eventos que llegan tarde: mueve la marca de agua**
>
> Cada punto es un pedido: a lo ancho, cuándo ocurrió; a lo alto, cuánto tardó en llegar. Las ventanas son fijas de cinco minutos. Mueve la tolerancia de la marca de agua y mira qué pedidos quedan sobre la línea punteada (llegaron cuando su ventana ya se había cerrado y se descartan), cómo cambian los conteos publicados frente a los reales y cuánto tarda en publicarse cada ventana.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/08-streaming.html#08-lab-2

La decisión que muestra el laboratorio no es técnica, es de negocio: más tolerancia da conteos más completos y un tablero más atrasado; menos tolerancia, un tablero al instante con algunos pedidos de menos. Para la oferta relámpago, Elena prefiere ver la tendencia al minuto aunque falte algún pedido; para el cierre contable, la cifra exacta llega al día siguiente por el lote.

### Práctica (en la terminal): Ventanas de cinco minutos con marca de agua

Vas a simular lo que hace un motor de streaming con los pedidos reales de tu base: toma los del 19 de octubre entre las 18:00 y las 22:00, les inventa un retraso de llegada con semilla (la mayoría unos segundos, algunos minutos, unos pocos más de cinco) y los procesa en el orden en que llegan, con ventanas fijas de cinco minutos. Solo usa la biblioteca estándar de Python. Guarda esto como `ventanas.py` en `datos-tienda`:

```
"""Ventanas de 5 minutos con marca de agua, como lo haría un motor de streaming.

Toma los pedidos del 19 de octubre de 2026 entre las 18:00 y las 22:00, les inventa
un retraso de llegada (con semilla) y los procesa en el orden en que llegan.
Uso: python ventanas.py <segundos de tolerancia de la marca de agua>
"""
import random
import sqlite3
import sys
from collections import Counter
from datetime import datetime, timedelta

TOLERANCIA = timedelta(seconds=int(sys.argv[1]) if len(sys.argv) > 1 else 0)
VENTANA = timedelta(minutes=5)
azar = random.Random(42)

con = sqlite3.connect("tienda.db")
eventos = []
for (creado,) in con.execute("""SELECT creado_en FROM pedidos
        WHERE creado_en >= '2026-10-19 18:00:00' AND creado_en < '2026-10-19 22:00:00'"""):
    t = datetime.fromisoformat(creado)
    u = azar.random()
    retraso = azar.uniform(0, 20) if u < 0.85 else azar.uniform(30, 180) if u < 0.97 else azar.uniform(300, 720)
    eventos.append((t + timedelta(seconds=retraso), t))   # (llegada, hora del evento)

def inicio_de_ventana(t):
    return t - timedelta(minutes=t.minute % 5, seconds=t.second)

reales, contados, descartados = Counter(), Counter(), []
max_visto = datetime(2026, 10, 19)
for llegada, t in sorted(eventos):                       # en orden de llegada
    v = inicio_de_ventana(t)
    reales[v] += 1
    marca_de_agua = max_visto - TOLERANCIA
    if marca_de_agua >= v + VENTANA:                      # su ventana ya se cerró
        descartados.append((t, llegada))
    else:
        contados[v] += 1
    max_visto = max(max_visto, t)

print(f"tolerancia {TOLERANCIA}  ·  {len(eventos)} pedidos  ·  descartados por tarde: {len(descartados)}")
print(f"ventanas: {len(reales)}  ·  con el conteo incompleto: {sum(contados[v] < reales[v] for v in reales)}")
for v in sorted(reales):
    if contados[v] < reales[v]:
        print(f"  {v:%H:%M}-{v + VENTANA:%H:%M}  real {reales[v]:2}  publicado {contados[v]:2}")
for t, llegada in descartados[:5]:
    print(f"  tarde: ocurrió {t:%H:%M:%S}, llegó {llegada:%H:%M:%S}")
```

```
# Windows
python ventanas.py 0
python ventanas.py 60
python ventanas.py 600

# macOS y Linux
python3 ventanas.py 0
python3 ventanas.py 60
python3 ventanas.py 600
```

1. Con tolerancia 0, anota cuántos pedidos se descartan y en qué ventanas falta alguno.
2. Mira las líneas «tarde»: compara la hora en que ocurrió cada pedido con la hora en que llegó.
3. Repite con 60 y con 600 segundos.

**Qué observar:** con tu base recién creada son 104 pedidos en esas cuatro horas. Sin tolerancia se descartan 7 y seis ventanas publican un conteo menor que el real: basta que llegue un pedido más nuevo para que la ventana anterior se cierre. Con un minuto se recuperan los retrasos cortos y quedan 5 descartados, los que tardaron entre cinco y doce minutos. Con diez minutos no se pierde ninguno, pero cada ventana se publica diez minutos después de terminar. Es el mismo equilibrio del laboratorio, con tus datos.

## Garantías de entrega: al menos una vez y exactamente una vez

Entre el registro y el resultado hay un consumidor que lee un mensaje, lo procesa y anota su nuevo desplazamiento, lo que se llama **confirmar** (*commit*). Si se cae en el medio, al volver retoma desde el último desplazamiento confirmado. Lo que pasa con los mensajes del medio depende de en qué orden hizo las dos cosas.

> **Imagínalo así.** Un cajero que lleva la cuenta de los billetes de un fajo puede marcar «contado hasta el 40» antes de contar o después. Si marca antes y lo interrumpen, al volver salta billetes que nunca contó. Si marca después y lo interrumpen, vuelve a contar algunos que ya había sumado. Para no hacer ninguna de las dos cosas, tiene que anotar la suma y la marca en el mismo gesto.

- **A lo sumo una vez** (*at-most-once*): confirma antes de procesar. Si se cae, pierde mensajes; nunca los duplica. Sirve para métricas donde perder un evento de vez en cuando no importa.
- **Al menos una vez** (*at-least-once*): confirma después de procesar. Si se cae, repite algunos mensajes; nunca los pierde. Es la garantía por defecto y la más común.
- **Exactamente una vez** (*exactly-once*): cada mensaje afecta el resultado una sola vez, aunque haya caídas. Kafka la ofrece desde 2017 dentro de su propio mundo: un productor **idempotente** (que no duplica al reintentar) y **transacciones** que escriben el resultado y confirman el desplazamiento juntos. Hacia un destino externo, como una base o el lago, se consigue con al menos una vez más una escritura idempotente en el destino (un `MERGE` por `pago_id`, como en los capítulos 02 y 04) o guardando el desplazamiento en el mismo destino, en la misma transacción.

> **Laboratorio interactivo: Garantías de entrega: el consumidor se cae**
>
> Diez pagos de una partición del tema `pagos`. Elige cuándo confirma el consumidor su desplazamiento (antes de procesar, después o en la misma transacción), en qué mensaje se cae y cada cuántos mensajes confirma. Mira cuáles se procesan una vez, cuáles dos y cuáles se pierden.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/08-streaming.html#08-lab-3

En la práctica, «exactamente una vez» casi siempre significa «al menos una vez, con destinos que toleran duplicados». Es la idempotencia de siempre, aplicada a un flujo.

## Flink, Spark Structured Streaming y Kafka Streams

Kafka guarda y reparte los eventos; quien cuenta por ventanas, maneja marcas de agua y guarda el estado es un **motor de procesamiento de flujos** (*stream processor*). Tres ejemplos públicos, a noviembre de 2026:

- **Apache Flink**: diseñado para streaming desde el principio. Procesa evento por evento con latencias de milisegundos, tiene el manejo más completo de tiempo del evento, marcas de agua y ventanas, y respalda su estado con **puntos de control** (*checkpoints*) periódicos que permiten retomar con exactamente una vez. Se programa en Java, Python o SQL.
- **Spark Structured Streaming**: el streaming de Spark, del capítulo 07. Usa la misma API de DataFrames que los lotes y, por defecto, procesa en micro-lotes de pocos segundos. Es la opción natural si el equipo ya usa Spark: el mismo código sirve para el lote y para el flujo.
- **Kafka Streams**: una biblioteca de Java que corre dentro de una aplicación, sin clúster aparte. Lee de Kafka, procesa y escribe en Kafka. Sirve para transformaciones y agregaciones dentro del ecosistema de Kafka.

|  | Flink | Spark Structured Streaming | Kafka Streams |
|---|---|---|---|
| Modelo | evento por evento | micro-lotes (o continuo, experimental) | evento por evento |
| Latencia típica | milisegundos | segundos | milisegundos |
| Dónde corre | su propio clúster | un clúster de Spark | dentro de tu aplicación |
| Fuentes y destinos | muchos | muchos | Kafka |
| Mejor cuando | streaming es el centro | ya usas Spark para lotes | todo vive en Kafka |

También hay bases de datos de streaming que mantienen vistas materializadas actualizadas con SQL, y almacenes que ingieren flujos directamente; la idea de fondo es la misma.

## Arquitecturas Lambda y Kappa

Un problema práctico: el streaming da resultados al instante, pero aproximados (eventos tardíos descartados, duplicados posibles, errores de código que se descubren una semana después). El lote da resultados exactos, pero tarde. ¿Cómo se tienen los dos?

En 2011, Nathan Marz propuso la **arquitectura Lambda**: dos caminos en paralelo. Una **capa por lotes** (*batch layer*) recalcula todo desde el historial completo cada noche, exacta. Una **capa de velocidad** (*speed layer*) calcula en streaming lo que pasó desde el último lote, aproximada. Una **capa de servicio** (*serving layer*) junta las dos: lo de ayer viene del lote; lo de hoy, del streaming.

El problema de Lambda es que la misma regla de negocio («ventas netas = pedidos pagados, enviados o entregados») vive en dos códigos distintos, uno en Spark y otro en Flink, y tarde o temprano dan cifras distintas. En 2014, Jay Kreps, uno de los creadores de Kafka, propuso la **arquitectura Kappa**: un solo camino en streaming. Si hay que corregir o recalcular, no se usa otro sistema: se lanza una versión nueva del trabajo que relee el registro desde el principio (por eso la retención debe ser larga o el historial debe estar guardado en el lago), y cuando alcanza al presente, se reemplaza la versión vieja.

*Diagrama: **Lambda y Kappa.** Arriba, Lambda: los eventos (ámbar) se bifurcan hacia el historial en el lago (azul), que procesa la capa por lotes cada noche, y hacia la capa de velocidad en vivo (las dos moradas, transformación); la capa de servicio (rosa) junta las dos vistas. La nota roja señala el costo: dos códigos para la misma regla. Abajo, Kappa: un solo registro de eventos (verde) y un solo trabajo de streaming; para reprocesar, una versión nueva (punteada) relee el registro desde el principio y reemplaza a la anterior en las tablas de servicio.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/08-streaming.html#08-diagrama-3))

Hoy la frontera se borró en parte: motores como Spark y Flink corren el mismo código en lote y en flujo, y los formatos de tabla del capítulo 06 aceptan escrituras en streaming. Muchas plataformas son, en la práctica, una mezcla: streaming para lo que necesita segundos y el lote de siempre para la cifra oficial.

### Práctica (en la terminal): Las mismas ventanas, en SQL y por lotes

Vas a calcular con DuckDB las ventanas fijas de cinco minutos y una ventana deslizante de treinta minutos sobre los mismos pedidos de la práctica anterior. Por lotes, con todos los datos ya en la base, no hay eventos tardíos. Usa el entorno virtual de `datos-tienda`, que ya tiene `duckdb`. Guarda esto como `ventanas_sql.py`:

```
"""Las mismas ventanas, en SQL y por lotes: fijas de 5 minutos y deslizantes de 30."""
import duckdb

duckdb.sql("INSTALL sqlite; LOAD sqlite; ATTACH 'tienda.db' AS t (TYPE sqlite, READ_ONLY)")
duckdb.sql("""
    CREATE TABLE eventos AS
    SELECT CAST(creado_en AS TIMESTAMP) AS hora FROM t.pedidos
    WHERE creado_en >= '2026-10-19 18:00:00' AND creado_en < '2026-10-19 22:00:00'""")

# Ventanas fijas (tumbling): cada pedido cae en exactamente una
fijas = duckdb.sql("""
    SELECT time_bucket(INTERVAL 5 MINUTE, hora) AS ventana, COUNT(*) AS pedidos
    FROM eventos GROUP BY ALL ORDER BY ventana""")
print("Fijas de 5 min: ", fijas.count("*").fetchall()[0][0], "ventanas,",
      duckdb.sql("SELECT SUM(pedidos) FROM fijas").fetchall()[0][0], "pedidos contados")

# Ventanas deslizantes: últimos 30 minutos, recalculado cada 5
deslizantes = duckdb.sql("""
    SELECT ventana + INTERVAL 5 MINUTE AS hasta,
           SUM(pedidos) OVER (ORDER BY ventana
               RANGE BETWEEN INTERVAL 25 MINUTE PRECEDING AND CURRENT ROW) AS ultimos_30_min
    FROM fijas ORDER BY hasta""")
print("Deslizantes de 30 min cada 5:", duckdb.sql("SELECT SUM(ultimos_30_min) FROM deslizantes").fetchall()[0][0],
      "conteos sumados (cada pedido cuenta hasta 6 veces)")
deslizantes.filter("hasta BETWEEN TIMESTAMP '2026-10-19 20:00:00' AND TIMESTAMP '2026-10-19 20:30:00'").show()
```

```
# Windows
.venv\Scripts\activate
python ventanas_sql.py

# macOS y Linux
source .venv/bin/activate
python3 ventanas_sql.py
```

1. Compara el total contado en las ventanas fijas con los 104 pedidos de la práctica anterior.
2. Compara la suma de los conteos deslizantes con ese total.
3. Mira la tabla: cada fila es «los pedidos de los 30 minutos anteriores a esta hora».

**Qué observar:** las ventanas fijas cuentan los 104 pedidos, ni uno menos: por lotes, con todos los datos presentes, no hay marca de agua ni tardíos, y el resultado es exacto. Las deslizantes suman 524, cinco veces más, porque cada pedido cuenta en todas las ventanas de 30 minutos que lo contienen: hasta seis, algo menos en la práctica, porque la consulta solo produce una fila por cada tramo de cinco minutos que tuvo pedidos. Este cálculo exacto es lo que en Lambda hace la capa por lotes cada noche, y en Kappa, una versión nueva del trabajo de streaming que relee el registro: el mismo SQL de ventanas existe en Flink y en Spark.

> **Un caso real.** **Una caída de ventas que no existió.** Un equipo de datos de un comercio en línea publicó un tablero en vivo que contaba pedidos por minuto según la hora en que llegaban al procesador, no según la hora del pedido. Una noche, una falla de diez minutos en el servicio que enviaba los eventos los retuvo, y el tablero mostró una caída casi a cero seguida de un pico enorme. El equipo comercial alcanzó a pausar una campaña por la «caída». Al día siguiente el conteo por lotes mostró que las ventas habían sido normales todo el tiempo. El arreglo fue contar por tiempo del evento con una marca de agua de dos minutos, mostrar en el tablero la hora hasta la cual los datos están completos y dejar la cifra oficial al lote nocturno. Historias como esta son la razón por la que los libros y la documentación de Flink y de Spark empiezan por los dos relojes.

> **En la práctica.** **La oferta relámpago, en vivo.** Para el siguiente evento, Natalia puso a Debezium a publicar los cambios de `pedidos` y `pagos` en temas de Kafka con clave `pedido_id`. Un trabajo de Flink cuenta pedidos y ventas en ventanas fijas de un minuto sobre el tiempo del evento, con dos minutos de tolerancia, y escribe el resultado en una tabla que el tablero de Elena consulta cada diez segundos; debajo de la cifra, una línea dice «datos completos hasta las 20:13». Un conector de destino escribe los mismos eventos en bronce cada cinco minutos, y la cifra oficial de ventas netas sigue saliendo del lote nocturno. Elena dejó de mirar el reloj: cortó la oferta a los 40 minutos, cuando la curva deslizante de 30 minutos empezó a bajar.

## La idea clave

En streaming, los datos son eventos que no terminan, ordenados en un registro de solo agregar, con temas, particiones y desplazamientos, que muchos consumidores leen a su ritmo y pueden releer. Para contarlos se cortan en ventanas sobre el tiempo del evento, y una marca de agua decide cuándo una ventana está completa: más tolerancia es más exactitud y más atraso. La entrega exactamente una vez se logra, casi siempre, con al menos una vez y destinos idempotentes. Y entre dos caminos (Lambda) o uno solo que se puede releer (Kappa), conviene el que deja la regla de negocio en un solo código.

## Pruébate

### Pruébate

- **¿Por qué dos grupos de consumidores pueden leer el mismo tema de Kafka sin quitarse mensajes uno al otro?**
  Respuesta: Porque leer no borra: los mensajes quedan en el registro durante la retención, y cada grupo guarda sus propios desplazamientos.
- **Si la clave de los mensajes del tema `pedidos` es `pedido_id`, ¿qué se garantiza sobre los eventos del pedido 59521?**
  Respuesta: Que todos caen en la misma partición y se leen en el orden en que se escribieron. Entre pedidos de particiones distintas no hay orden garantizado.
- **Un tablero cuenta pedidos por la hora en que llegan al servidor. ¿Qué pasa si la app pierde la red diez minutos?**
  Respuesta: Aparece una caída falsa mientras no llegan eventos y un pico falso cuando llegan todos juntos. Contando por tiempo del evento, cada pedido cae en su ventana real.
- **La marca de agua tolera dos minutos. Llega un pedido de las 20:03 cuando ya se vio uno de las 20:08. ¿Se cuenta en la ventana de 20:00 a 20:05?**
  Respuesta: No: la marca de agua está en las 20:06, después del final de esa ventana, que ya se cerró. Es un evento tardío y se descarta o se manda a una salida aparte, salvo que haya tolerancia adicional.
- **¿Qué tiene que hacer un consumidor con garantía de al menos una vez para que los pagos no se dupliquen en el destino?**
  Respuesta: Escribir de forma idempotente, por ejemplo con un `MERGE` o un upsert por `pago_id`, de modo que procesar dos veces el mismo pago deje el destino igual.
- **¿Cuál es el principal problema de la arquitectura Lambda que Kappa intenta resolver?**
  Respuesta: Que la misma lógica de negocio se escribe dos veces, una para el lote y otra para el streaming, y con el tiempo las dos versiones dan resultados distintos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo eligen los consumidores de un grupo qué particiones lee cada uno, y qué es un rebalanceo (*rebalance*)?
   Pista: busca «Kafka consumer group rebalance protocol».
2. ¿Qué es la compactación de registros (*log compaction*) de Kafka y para qué sirve un tema compactado?
3. ¿Cómo toma Flink un punto de control consistente de un trabajo repartido en muchas máquinas sin detenerlo?
   Pista: busca «Chandy-Lamport» y «asynchronous barrier snapshotting».
4. ¿Qué es el almacenamiento por niveles (*tiered storage*) en Kafka y cómo cambia el costo de una retención larga?
   Pista: busca «KIP-405».
5. ¿Por qué los relojes de dos servidores nunca marcan exactamente la misma hora, y qué es NTP?
   Pista: busca «clock skew» y «Network Time Protocol».

## Para saber más

### Para saber más

- [Apache Kafka: introducción](https://kafka.apache.org/intro) · documentación oficial, en inglés
- [Flink: tiempo del evento y marcas de agua](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/) · documentación oficial, en inglés
- [Flink: ventanas](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/operators/windows/) · documentación oficial de ventanas fijas, deslizantes y de sesión, en inglés
- [Spark Structured Streaming: guía de programación](https://spark.apache.org/docs/latest/streaming/index.html) · documentación oficial, en inglés
