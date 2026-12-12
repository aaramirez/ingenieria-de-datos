---
titulo: "Fuentes e ingesta"
curso: "Ingeniería de datos"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/ingenieria-de-datos/02-fuentes-e-ingesta.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Fuentes e ingesta

*El primer trabajo de una plataforma de datos es traer los datos sin tumbar el sistema que los produce. Este capítulo recorre las fuentes de Tienda Ejemplo, la carga incremental con marca de agua, la lectura de APIs con paginación y reintentos, la captura de cambios desde el registro de la base y la idempotencia que permite repetir una carga sin duplicar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ingenieria-de-datos/02-fuentes-e-ingesta.html.

## Las fuentes: bases transaccionales, APIs, archivos y eventos

Diego Paz, el desarrollador dueño de la base de Tienda Ejemplo, tiene un recuerdo amargo. En la semana de descuentos de octubre, alguien corrió en la base de producción una consulta que sumaba diez meses de pedidos. El servidor se puso lento, el botón «Pagar» tardó veinte segundos y se cayeron compras. Por eso, cuando Natalia Herrera le pidió los datos para la plataforma, Diego puso una condición: «Llévate lo que quieras, pero sin tocar la tienda mientras vende».

Esa condición define el capítulo. La **ingesta** (*ingestion*) es la pieza que trae los datos desde donde nacen hasta la plataforma. Su primera regla es no hacerle daño al origen. La segunda, no perder nada. La tercera, poder repetirse sin estropear lo que ya trajo.

> **Imagínalo así.** Un camión de leche recorre las granjas cada mañana. No ordeña las vacas: recoge lo que la granja ya guardó en el tanque, a la hora acordada, sin interrumpir el trabajo. Algunas granjas tienen tanque, otras entregan en botellas, otras tienen una manguera que gotea leche todo el día. El conductor tiene que saber recoger de cada una sin derramar y sin llevarse dos veces el mismo tanque.

Las fuentes de Tienda Ejemplo son de cuatro tipos, y cada una se lee distinto:

- **Bases transaccionales.** La base de la tienda, con `clientes`, `productos`, `pedidos`, `detalle_pedido` y `pagos`. Es la fuente más valiosa y la más delicada: está ocupada atendiendo clientes. En el curso es un archivo SQLite; en una empresa suele ser PostgreSQL, MySQL, SQL Server u Oracle.
- **APIs.** El procesador de pagos expone las transacciones y los contracargos por una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) que responde en JSON por la web. La plataforma no ve su base: solo lo que la API quiere mostrar, de a pedazos y con límites.
- **Archivos.** Cada lunes, el proveedor de transporte deja un CSV con las entregas de la semana en una carpeta compartida. Los archivos son la fuente más antigua y más frágil: cambian de columnas sin aviso y a veces llegan dos veces.
- **Eventos.** La app y la web emiten un **evento** (*event*) por cada cosa que hace el cliente: abrió un producto, agregó al carrito, abandonó el pago. Son muchos, pequeños y no paran; se leen como un flujo, tema del capítulo 08.

*Diagrama: **Las cuatro fuentes de Tienda Ejemplo y cómo se leen.** A la izquierda, en ámbar, las fuentes: la base de la tienda, la API de pagos, los archivos del transportista y los eventos de la app. Al centro, en verde, la ingesta con el método de cada una: consulta incremental o CDC para la base, paginación con reintentos para la API, carpeta vigilada para los archivos y un flujo continuo para los eventos. A la derecha, en azul, la zona de aterrizaje donde queda la copia cruda. Debajo de cada flecha, cada cuánto llegan los datos.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/02-fuentes-e-ingesta.html#02-diagrama-1))

En todos los casos la ingesta deja primero una **copia cruda** (*raw*) en una **zona de aterrizaje** (*landing zone*): los datos tal como llegaron, sin limpiar ni corregir. Si mañana una transformación tiene un error, se rehace desde esa copia sin volver a molestar al origen.

## Carga completa frente a carga incremental: la marca de agua

La forma más simple de traer una tabla es copiarla entera cada vez: una **carga completa** (*full load*). Para `productos`, con 200 filas, es perfecta: rápida, sin trucos y siempre exacta. Para `pedidos` es otra historia. Copiar 65.316 filas cada hora para enterarse de unos pocos cientos de cambios es leer 99 % de datos repetidos y cargar la base de Diego en la hora en que más vende.

La alternativa es la **carga incremental** (*incremental load*): traer solo lo que cambió desde la última vez. Para saber qué cambió hace falta una columna que lo diga, y en la base de la tienda existe: `actualizado_en` guarda cuándo se escribió cada fila por última vez. La ingesta recuerda el valor más alto que ya leyó, la **marca de agua** (*high-water mark* o *watermark*), y en la siguiente corrida pide solo las filas que la superan.

> **Imagínalo así.** Lees un libro largo de a poco y dejas un marcador en la página donde quedaste. Mañana no empiezas desde la primera página: abres en el marcador y sigues. Si un día no lees, el marcador espera. Si lo pierdes, tienes que volver a empezar o adivinar dónde ibas.

La consulta es casi trivial:

```
SELECT * FROM pedidos
WHERE actualizado_en > '2026-10-31 23:59:59'   -- la marca guardada
  AND actualizado_en <= '2026-11-01 23:59:59'  -- el tope, fijado al empezar
ORDER BY actualizado_en;
```

Tres detalles separan una carga incremental que funciona de una que pierde filas en silencio:

- **El tope se fija al empezar.** Antes de leer, se toma el `MAX(actualizado_en)` del momento y se lee hasta ahí. Lo que se escriba durante la carga entra en la siguiente.
- **La marca se guarda al final.** Solo cuando la copia quedó escrita se actualiza la marca. Si la carga falla a mitad, la próxima vuelve a pedir la misma ventana.
- **La columna tiene que ser confiable.** Si una actualización de la aplicación olvida tocar `actualizado_en`, ese cambio no viaja nunca. Y un índice sobre la columna evita que la consulta recorra toda la tabla: la base de la tienda lo tiene.

La carga incremental tiene además un punto ciego que ningún detalle arregla: **no ve los borrados**. Si un pedido se elimina de la base, no queda ninguna fila con `actualizado_en` nuevo que lo cuente. La copia lo conserva para siempre. Tienda Ejemplo borra cada noche los carritos abandonados de más de 30 días, así que su copia se llena de pedidos fantasma. Hay dos salidas: pedirle a la aplicación un **borrado lógico** (*soft delete*), una columna que marca la fila como eliminada en lugar de borrarla, o leer los cambios de otra forma, como verás con el CDC.

*Diagrama: **Carga completa, carga incremental y el borrado que no se ve.** Arriba, lo que copia cada estrategia en un día: la completa trae las 65.661 filas; la incremental, solo las 1.039 que cambiaron. Abajo, la línea del tiempo de `actualizado_en`: las filas a la derecha de la marca de agua (verde) viajan en la próxima carga; las de la izquierda ya están en la copia. El pedido borrado (rojo, tachado) desapareció del origen sin dejar rastro en la línea, por eso la incremental nunca se entera.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/02-fuentes-e-ingesta.html#02-diagrama-2))

> **Laboratorio interactivo: Una ingesta incremental: mueve la marca de agua**
>
> Mueve la marca de agua y mira qué filas del origen viajarían (en verde). Corre la ingesta, haz pasar una hora en la tienda (llegan pedidos, cambian estados y se borra un carrito abandonado) y vuelve a correrla. Prueba también la carga completa y la escritura «agregar al final» para ver de dónde salen los duplicados.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/02-fuentes-e-ingesta.html#02-lab-1

## Leer de una API con los lineamientos de referencia: paginación por cursor, límites de uso y reintentos

El procesador de pagos no deja leer su base: ofrece una API. Una API para datos devuelve los registros en **páginas** (*pages*), de a 100 o 1.000, porque mandar millones de una vez sería lento y peligroso para los dos lados. La ingesta pide una página, la guarda y pide la siguiente hasta que no quedan más.

> **Imagínalo así.** Pides en la biblioteca todas las fichas de los libros de historia. La bibliotecaria no te entrega el archivador entero: te da cincuenta fichas y un papelito que dice «seguir desde la ficha 3.127». Vuelves con el papelito y te da las siguientes cincuenta. Si vas demasiado seguido, te dice «espera cinco minutos». Y si un día no está, vuelves más tarde, no cada diez segundos.

Hay dos formas de paginar. La **paginación por desplazamiento** (*offset pagination*) pide «la página 7» o «saltar 600 registros». Es simple, pero si entre una página y otra llegan registros nuevos, todo se corre: se repiten o se saltan filas. La **paginación por cursor** (*cursor-based pagination*) devuelve, junto con cada página, un **cursor**: una marca opaca que dice «sigue desde aquí». El servidor sabe exactamente dónde quedó, aunque entren registros nuevos. Es el mismo papelito de la biblioteca.

Además, toda API pública tiene un **límite de uso** (*rate limit*): cuántas peticiones acepta por minuto u hora. Cuando se supera, responde con el código HTTP **429** (*Too Many Requests*, demasiadas peticiones) y a menudo con una cabecera `Retry-After` que dice cuántos segundos esperar. Y las redes fallan: a veces la respuesta es un error 500 o 503 del servidor, o la conexión se corta.

Algunos lineamientos de referencia para leer APIs en una ingesta, que se repiten en las guías de muchos equipos:

1. **Paginar por cursor** siempre que la API lo ofrezca, y guardar el último cursor o la fecha del último registro como marca de agua, igual que con la base.
2. **Pedir solo lo nuevo** con el filtro que la API tenga (por ejemplo, `updated_since`), en lugar de recorrerlo todo cada vez.
3. **Respetar los límites:** leer las cabeceras que informan cuántas peticiones quedan y, ante un 429, esperar lo que diga `Retry-After`.
4. **Reintentar solo lo transitorio:** 429, errores 5xx y cortes de red. Un 400, 401 o 404 no se arregla repitiendo; se registra y se avisa.
5. **Esperar cada vez más entre reintentos,** con un poco de azar y un tope: la **espera exponencial** (*exponential backoff*) de 1, 2, 4, 8 segundos, más una variación aleatoria (*jitter*) para que muchos clientes no reintenten todos a la vez. Después de cinco o seis intentos, se detiene y alerta.
6. **Poner un tiempo máximo** (*timeout*) a cada petición, para que una respuesta que nunca llega no congele el pipeline.
7. **Guardar la respuesta cruda,** página por página, antes de transformarla.

*Diagrama: **Leer una API por páginas, con un límite que se respeta.** A la izquierda la ingesta, a la derecha la API de pagos; el tiempo corre hacia abajo. En ① y ② la ingesta pide páginas de 100 pagos y recibe cada vez un cursor para la siguiente. En ③ la API responde 429 con `Retry-After: 30`; la ingesta espera 30 segundos sin insistir. En ④ repite la misma petición y la respuesta llega sin cursor: no hay más páginas, y la ingesta guarda la marca de agua. A la derecha, las fases y cuántas idas y vueltas costó cada una.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/02-fuentes-e-ingesta.html#02-diagrama-3))

### Práctica (en la terminal): Mira la paginación y el límite de uso de una API pública

La API pública de GitHub no exige cuenta para leer datos abiertos y usa justo lo que acabas de ver: paginación por cursor en la cabecera `Link` y límite de uso en las cabeceras `X-RateLimit`. Vas a pedir las incidencias (*issues*) del proyecto DuckDB de a dos. En Windows se escribe `curl.exe` para no usar el alias de PowerShell.

```
# Windows
curl.exe -s -I "https://api.github.com/repos/duckdb/duckdb/issues?per_page=2"
curl.exe -s "https://api.github.com/rate_limit"

# macOS y Linux
curl -s -I "https://api.github.com/repos/duckdb/duckdb/issues?per_page=2"
curl -s "https://api.github.com/rate_limit"
```

1. En la primera respuesta, busca la cabecera `Link`: trae la dirección de la página siguiente con `rel="next"`. Copia esa dirección (sin los signos `<` y `>`) y pídela con el mismo comando, cambiando la URL.
2. Anota `X-RateLimit-Limit`, `X-RateLimit-Remaining` y `X-RateLimit-Reset` en cada respuesta.
3. En la respuesta de `rate_limit`, busca la sección `core`.

**Qué observar:** la dirección de la página siguiente lleva un parámetro `after=` con una cadena ilegible: es el cursor, una marca que solo el servidor sabe interpretar. El límite sin cuenta es de 60 peticiones por hora y `X-RateLimit-Remaining` baja en uno con cada petición; `X-RateLimit-Reset` es el momento, en segundos desde 1970, en que se renueva. Una ingesta bien hecha lee esas cabeceras y frena antes de recibir un 429. Los números exactos pueden variar si GitHub cambia sus límites.

## Cambio de datos capturado (CDC): leer el registro de la base en lugar de consultarla

Las consultas incrementales tienen tres problemas: no ven los borrados, dependen de que `actualizado_en` se mantenga bien y, si se corren muy seguido para tener datos frescos, vuelven a cargar la base. Hay otra forma de enterarse de los cambios, sin preguntarle nada a las tablas.

Toda base transaccional seria escribe, antes de cambiar una tabla, una anotación en un **registro de transacciones** (*transaction log*): «a las 19:35:05 se insertó en `pagos` esta fila», «se cambió el estado del pedido 59521 de `pagado` a `enviado`», «se borró el pedido 3». Lo hace para recuperarse si se corta la luz y para alimentar sus réplicas. En PostgreSQL se llama **WAL** (*Write-Ahead Log*, registro de escritura anticipada); en MySQL, **binlog** (*binary log*, registro binario).

El **cambio de datos capturado** (*Change Data Capture*, CDC) lee ese registro y convierte cada anotación en un evento: un mensaje con la operación (insertar, actualizar o borrar), la fila como era antes y como quedó después, y la posición del registro donde ocurrió.

> **Imagínalo así.** Para saber qué pasó en una oficina puedes recorrer los escritorios cada hora preguntando «¿qué cambió?», o puedes leer el libro de actas donde la secretaria anota todo en orden, incluso lo que se tiró a la basura. El libro no molesta a nadie, no se salta nada y dice en qué orden pasaron las cosas.

Comparado con la consulta incremental, el CDC:

- **Ve los borrados,** porque el registro también los anota.
- **Ve cada cambio, no solo el último.** Si un pedido pasa de `pagado` a `enviado` y a `entregado` en la misma hora, la consulta incremental ve solo `entregado`; el CDC ve las dos transiciones.
- **Casi no carga la base.** Leer el registro es lo mismo que hace una réplica; no compite con las consultas de la tienda.
- **Llega en segundos,** porque los cambios fluyen apenas se confirman.

A cambio, pide más: permisos especiales en la base, configurar el registro en el formato adecuado y un servicio que esté siempre leyendo y que recuerde su posición, el **desplazamiento** (*offset*) o, en PostgreSQL, el **LSN** (*Log Sequence Number*, número de secuencia del registro). Y como el registro no guarda la historia completa para siempre, el CDC empieza con una **instantánea inicial** (*initial snapshot*): una carga completa de cada tabla, después de la cual sigue con los cambios.

*Diagrama: **Cómo viaja un cambio con CDC.** De izquierda a derecha: la aplicación confirma un cambio en la base de la tienda (ámbar), la base lo anota en su registro de transacciones con un número de posición, el conector de CDC (verde) lee el registro y publica un evento por cambio en un tema de Kafka, y de ahí lo toman el lago y el almacén (azul). Abajo, el evento del pedido 59521 al pasar a «enviado», con el antes, el después y la posición. El conector guarda la última posición leída: si se cae, retoma desde ahí.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/02-fuentes-e-ingesta.html#02-diagrama-4))

> **Laboratorio interactivo: CDC en vivo: cambia una fila y mira el evento**
>
> Inserta, actualiza o borra pedidos en la base de la izquierda y mira la anotación que aparece en el registro y el evento que publica el conector. Desconecta el conector, haz varios cambios y vuelve a conectarlo: retoma desde la última posición que leyó. Compara con lo que habría visto una consulta por marca de agua.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/02-fuentes-e-ingesta.html#02-lab-2

## Debezium y los conectores del mercado

Escribir un lector del WAL de PostgreSQL o del binlog de MySQL es un trabajo delicado. Por eso casi nadie lo hace desde cero: se usa un conector.

**Debezium** es la plataforma de CDC de código abierto más usada. Tiene conectores para PostgreSQL, MySQL, MariaDB, SQL Server, Oracle, MongoDB y otras bases. Funciona como un conjunto de conectores de **Kafka Connect**, el marco de Kafka para mover datos hacia y desde otros sistemas, y publica cada cambio en un **tema** (*topic*) de Kafka por tabla, por ejemplo `tienda.public.pedidos`. También puede correr sin Kafka con Debezium Server, que envía los eventos a otros destinos. Cada evento lleva:

- `op`: la operación, `c` (crear), `u` (actualizar), `d` (borrar) o `r` (leída en la instantánea inicial);
- `before` y `after`: la fila antes y después del cambio (en un borrado, `after` viene vacío);
- `source`: de qué base y tabla vino, y su posición en el registro;
- `ts_ms`: cuándo lo procesó el conector.

En PostgreSQL, Debezium usa la **decodificación lógica** (*logical decoding*) del WAL a través de un **slot de replicación** (*replication slot*), que marca hasta dónde leyó. Hay una trampa conocida: si el conector se detiene por días, el slot impide que la base libere el WAL viejo y el disco de la base se llena. Vigilar el retraso del conector es parte de operarlo.

> **En la práctica.** **El acuerdo con Diego.** Natalia propuso empezar por lo más simple: consultas incrementales cada hora sobre una réplica de solo lectura, con `productos` en carga completa porque es chica. Diego aceptó y pidió que la carga corriera fuera de las horas pico. Dos semanas después aparecieron los pedidos fantasma de los carritos borrados y Elena pidió ver las ventas del día «casi en vivo». Ahí se justificó el CDC con Debezium sobre la base de pedidos y pagos. Diego habilitó la decodificación lógica en PostgreSQL y una alerta si el slot de replicación acumula más de una hora de retraso.

Más allá de Debezium, el mercado ofrece **conectores administrados**: servicios que traen datos de cientos de fuentes (bases, APIs de herramientas de ventas o de marketing, archivos) hacia un almacén o un lago con poca configuración. A noviembre de 2026, algunos ejemplos públicos son Airbyte (de código abierto, también como servicio), Fivetran, AWS Database Migration Service y Google Datastream. Ahorran el trabajo de mantener cada conector, pero se pagan por volumen y deciden por ti el formato y la frecuencia. La comparación de herramientas sigue en el capítulo 04.

## Idempotencia: poder repetir una carga sin duplicar

Las cargas fallan. Se corta la red a mitad de camino, el orquestador reintenta, alguien corre la carga a mano para «asegurarse». Si cada repetición agrega las mismas filas otra vez, el tablero de Elena muestra octubre dos veces más alto. Una operación es **idempotente** (*idempotent*) cuando hacerla una vez o varias deja el mismo resultado.

> **Imagínalo así.** Apretar el botón del ascensor es idempotente: apretarlo cinco veces no trae cinco ascensores. Echar azúcar al café no lo es: cada cucharada se nota. Una carga de datos tiene que comportarse como el botón del ascensor.

Tres técnicas, que se combinan:

- **Escribir por clave, no al final.** En lugar de agregar filas (*append*), cada fila se inserta o se reemplaza según su clave primaria: un **upsert** (de *update* + *insert*), que en SQL estándar se escribe con `MERGE` y en SQLite con `INSERT OR REPLACE` o `ON CONFLICT`. Si el pedido 59521 llega dos veces, queda una sola fila con su último estado.
- **Reemplazar la ventana completa.** Cada carga escribe un archivo o una partición cuyo nombre depende de su ventana (por ejemplo, del 31 de octubre a las 23:59:59 al 1 de noviembre a las 23:59:59). Repetirla sobrescribe ese mismo archivo, no crea otro.
- **Mover la marca solo al final.** Si la carga falla antes de guardar, la marca queda donde estaba y la repetición pide la misma ventana. Con las dos técnicas anteriores, repetir no duplica.

Hay un matiz importante. Kafka y casi todos los sistemas de mensajería garantizan entrega **al menos una vez** (*at-least-once*): ante una duda, mandan de nuevo. Eso significa que un mismo evento de CDC puede llegar dos veces. La plataforma no puede evitarlo en el transporte; lo resuelve haciendo idempotente la escritura. El capítulo 08 vuelve sobre las garantías de entrega.

### Práctica (en la terminal): Una ingesta incremental e idempotente de la base de la tienda

Vas a traer `clientes`, `pedidos` y `pagos` desde `tienda.db` con una marca de agua, a una zona de aterrizaje y a una copia en `copia.db`, y a comprobar que repetir no duplica y que los borrados no viajan. Necesitas la carpeta `datos-tienda` con la base del capítulo 01 y solo Python, sin instalar nada. Si la base ya avanzó días, vuelve a crearla con `generar_tienda.py` sin opciones.

1. Guarda este script como `ingesta.py` en la carpeta `datos-tienda`.

```
"""Ingesta incremental e idempotente de Tienda Ejemplo, con marca de agua.

Lee de tienda.db solo lo que cambió desde la última corrida, deja una copia cruda
en aterrizaje/ (un archivo JSONL por tabla y ventana) y la aplica en copia.db.
"""
import json
import sqlite3
import sys
from pathlib import Path

CARPETA = Path.home() / "datos-tienda"
MARCA = CARPETA / "marca_de_agua.json"
# tabla: (columna de la marca de agua, clave primaria)
TABLAS = {"clientes": ("actualizado_en", "cliente_id"),
          "pedidos": ("actualizado_en", "pedido_id"),
          "pagos": ("pago_id", "pago_id")}  # pagos solo crece: basta su id

if "--desde-cero" in sys.argv:
    MARCA.unlink(missing_ok=True)
    (CARPETA / "copia.db").unlink(missing_ok=True)
marcas = json.loads(MARCA.read_text()) if MARCA.exists() else {}

origen = sqlite3.connect(CARPETA / "tienda.db")
origen.row_factory = sqlite3.Row
destino = sqlite3.connect(CARPETA / "copia.db")

for tabla, (col, clave) in TABLAS.items():
    desde = marcas.get(tabla, 0 if col == clave else "")
    # El tope se fija al empezar: lo que llegue durante la corrida va en la próxima
    hasta = origen.execute(f"SELECT MAX({col}) FROM {tabla}").fetchone()[0]
    filas = [dict(f) for f in origen.execute(
        f"SELECT * FROM {tabla} WHERE {col} > ? AND {col} <= ? ORDER BY {col}", (desde, hasta))]
    if not filas:
        print(f"{tabla:<9} {0:>6} filas nuevas · marca {desde} (no se mueve)")
        continue

    # 1. Copia cruda: el nombre depende de la ventana, así que repetirla la sobrescribe
    ventana = f"{desde or 'inicio'}__{hasta}".replace(":", "").replace(" ", "T")
    archivo = CARPETA / "aterrizaje" / tabla / f"{ventana}.jsonl"
    archivo.parent.mkdir(parents=True, exist_ok=True)
    with open(archivo, "w", encoding="utf-8") as f:
        for fila in filas:
            f.write(json.dumps(fila, ensure_ascii=False) + "\n")

    # 2. Aplicar en el destino con upsert: una fila por clave, nunca duplicada
    cols = list(filas[0])
    destino.execute(f"CREATE TABLE IF NOT EXISTS {tabla} ({', '.join(cols)}, PRIMARY KEY ({clave}))")
    destino.executemany(f"INSERT OR REPLACE INTO {tabla} VALUES ({', '.join('?' * len(cols))})",
                        [tuple(f[c] for c in cols) for f in filas])
    destino.commit()

    # 3. La marca avanza solo después de guardar: si algo falla antes, se repite la ventana
    marcas[tabla] = hasta
    MARCA.write_text(json.dumps(marcas, indent=2))
    total = destino.execute(f"SELECT COUNT(*) FROM {tabla}").fetchone()[0]
    print(f"{tabla:<9} {len(filas):>6} filas nuevas · marca {hasta} · en la copia {total}")
```

2. Córrelo dos veces seguidas, avanza un día en la tienda y córrelo de nuevo:

```
# Windows
cd $HOME\datos-tienda
python ingesta.py --desde-cero
python ingesta.py
python generar_tienda.py --avanzar
python ingesta.py

# macOS y Linux
cd ~/datos-tienda
python3 ingesta.py --desde-cero
python3 ingesta.py
python3 generar_tienda.py --avanzar
python3 ingesta.py
```

3. Abre `marca_de_agua.json` con un editor de texto y mira la carpeta `aterrizaje/pedidos`.
4. Compara cuántos pedidos tiene el origen y cuántos la copia, y busca los dos pedidos que `--avanzar` dijo haber borrado:

```
# Windows
python -c "import sqlite3; print(sqlite3.connect('tienda.db').execute('SELECT COUNT(*) FROM pedidos').fetchone())"
python -c "import sqlite3; print(sqlite3.connect('copia.db').execute('SELECT COUNT(*) FROM pedidos').fetchone())"
python -c "import sqlite3; print(sqlite3.connect('copia.db').execute('SELECT pedido_id, estado FROM pedidos WHERE pedido_id IN (3, 32)').fetchall())"

# macOS y Linux
python3 -c "import sqlite3; print(sqlite3.connect('tienda.db').execute('SELECT COUNT(*) FROM pedidos').fetchone())"
python3 -c "import sqlite3; print(sqlite3.connect('copia.db').execute('SELECT COUNT(*) FROM pedidos').fetchone())"
python3 -c "import sqlite3; print(sqlite3.connect('copia.db').execute('SELECT pedido_id, estado FROM pedidos WHERE pedido_id IN (3, 32)').fetchall())"
```

5. Borra `marca_de_agua.json` y corre `ingesta.py` otra vez (sin `--desde-cero`): vuelve a leer todo y lo aplica sobre la copia existente.

**Qué observar:** la primera corrida lee las 65.316 filas de pedidos; la segunda, ninguna, y la marca no se mueve. Después de avanzar al 1 de noviembre viajan 1.039 filas de pedidos: 347 nuevas y el resto cambios de estado, que reemplazan su versión anterior en la copia en lugar de duplicarse. Renata aparece entre los 3 clientes que cambiaron, ya en Lima. Pero el origen tiene 65.661 pedidos y la copia 65.663: los pedidos 3 y 32, borrados en la tienda, siguen en la copia como `creado`. En el paso 5 se releen todas las filas y la copia queda con el mismo número: repetir la carga completa no duplica gracias al upsert, aunque tampoco borra los fantasmas. Ese es el hueco que cierra el CDC.

## La idea clave

La ingesta trae los datos sin dañar el origen, sin perder nada y pudiendo repetirse. Para tablas grandes, eso significa traer solo lo que cambió: con una marca de agua sobre una columna de fecha de actualización, que es simple pero no ve los borrados, o con CDC, que lee el registro de transacciones y ve cada inserción, cambio y borrado. Con APIs, paginar por cursor, respetar los límites y reintentar con espera creciente. Y en todos los casos, escribir de forma idempotente: por clave o por ventana, moviendo la marca solo al final.

## Pruébate

### Pruébate

- **¿Por qué no basta con una carga completa diaria de `pedidos`?**
  Respuesta: Porque copia cada vez las 65.000 filas para enterarse de unos cientos de cambios: carga la base de la tienda, tarda más y gasta más, y no sirve si se quieren datos más frescos que una vez al día.
- **La ingesta guarda la marca de agua antes de escribir la copia y se corta a mitad de la escritura. ¿Qué pasa en la siguiente corrida?**
  Respuesta: Pide solo lo posterior a la marca nueva, así que las filas de la ventana que no se alcanzaron a escribir se pierden para siempre. Por eso la marca se mueve al final.
- **Un pedido se crea, se paga y se envía entre dos corridas horarias. ¿Cuántas versiones ve la consulta incremental y cuántos eventos ve el CDC?**
  Respuesta: La consulta ve una sola versión, la última (`enviado`). El CDC ve tres eventos: la creación y las dos actualizaciones.
- **La API responde 404 a una petición. ¿Conviene reintentar con espera exponencial?**
  Respuesta: No: un 404 dice que el recurso no existe, no es un error transitorio. Se registra y se avisa. Se reintentan los 429, los 5xx y los cortes de red.
- **Un evento de CDC llega dos veces porque Kafka lo reenvió. ¿Cómo evita la plataforma contarlo doble?**
  Respuesta: Escribiendo de forma idempotente: un upsert por la clave del pedido deja una sola fila aunque el evento llegue varias veces.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Si dos filas tienen exactamente el mismo `actualizado_en` y una se confirma un instante después de que la ingesta leyó, ¿puede perderse con la condición `>`? ¿Qué hacen las ingestas para evitarlo?
   Pista: busca «late arriving rows watermark lookback window».
2. ¿Qué es la replicación lógica de PostgreSQL y qué diferencia hay entre los plugins `pgoutput` y `wal2json`?
3. ¿Cómo se representa un cursor de paginación por dentro y por qué muchas APIs lo codifican en Base64?
   Pista: decodifica en Base64 el valor de `after=` de la práctica.
4. ¿Qué es el patrón *outbox* transaccional y qué problema del CDC resuelve cuando los servicios publican sus propios eventos?
5. ¿Qué significa la cabecera HTTP `Idempotency-Key` y en qué APIs de pagos se usa?

## Para saber más

### Para saber más

- [Debezium: documentación oficial](https://debezium.io/documentation/reference/stable/index.html) · arquitectura, conectores y formato de los eventos, en inglés
- [Kafka Connect](https://kafka.apache.org/documentation/#connect) · el marco de conectores de Apache Kafka, en inglés
- [Using pagination in the REST API](https://docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api) · la paginación de la API de GitHub, en inglés
- [Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) · por qué agregar azar a los reintentos, blog de arquitectura de AWS, en inglés
