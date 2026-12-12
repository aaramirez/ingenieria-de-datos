---
titulo: "Patrones de plataformas de datos"
curso: "Ingeniería de datos"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/ingenieria-de-datos/13-patrones-de-plataformas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Patrones de plataformas de datos

*Doce capítulos dejaron una plataforma armada pieza por pieza. Este capítulo la mira entera: los seis patrones del curso con el problema que resuelve cada uno, lo que cuesta y cuándo no hace falta, un árbol para elegirlos y el recorrido de un pedido por la plataforma terminada de Tienda Ejemplo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ingenieria-de-datos/13-patrones-de-plataformas.html.

Un proveedor visitó Tienda Ejemplo con una presentación impecable. Proponía una «plataforma moderna»: todo en streaming, un clúster de Spark, un lago con cinco capas y data mesh desde el primer día. Elena Vargas salió de la reunión entusiasmada y con una pregunta para Natalia Herrera: «¿Por qué no tenemos esto?».

Natalia no defendió lo que había construido. Puso sobre la mesa las preguntas que la plataforma responde: cada cuánto se decide con el dato, cuánto pesa lo que se lee, cómo cambia la base de Diego, qué preguntan Martín e Irene y cuántos equipos producen datos. Con esas respuestas, la propuesta del proveedor resolvía problemas que la tienda no tenía y cobraba por todos. Lo que sí tenía la tienda era un **patrón** (*pattern*) para cada problema real: una solución probada, con nombre, que otros ya usaron y cuyos costos se conocen.

Este capítulo junta esos patrones en un solo lugar. Cada sección es un resumen con un enlace al capítulo donde se enseñó a fondo: aquí importa cuándo conviene cada uno, cuándo no, y cómo se combinan.

> **Imagínalo así.** Un arquitecto no elige el techo por la revista del mes. Pregunta cuánto llueve, si nieva, cuánto viento hay y cuánto se puede gastar en mantenimiento. El techo de teja, el de losa y el de chapa son todos buenos patrones; cada uno resuelve un clima. Una casa con los tres techos a la vez no es moderna: es cara.

*Diagrama: **El catálogo de patrones del curso.** Seis fichas con el color de la pieza de la plataforma a la que pertenece cada patrón (verde, ingesta; azul, almacenamiento; morado, transformación; punteado, operación y organización) y el capítulo donde se enseñó. Cada ficha se lee de arriba abajo: qué problema resuelve, qué cuesta y cuándo no usarlo. La última línea es la más útil al decidir.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/13-patrones-de-plataformas.html#13-diagrama-1))

## ETL y ELT

**ETL** (*Extract, Transform, Load*, extraer, transformar y cargar) transforma los datos en un servidor propio antes de cargarlos, y guarda solo el resultado. **ELT** (*Extract, Load, Transform*) carga primero el crudo en el almacén y transforma ahí, con SQL. El capítulo 4 los comparó con la misma tabla de ventas de la tienda.

- **Resuelve:** dónde se hace el trabajo de transformar y qué se puede recalcular después.
- **ELT conviene** casi siempre hoy: el almacén tiene cómputo de sobra, el crudo queda guardado y una regla nueva se recalcula sin volver a molestar al origen. Es la base de dbt (capítulo 10).
- **ETL sigue teniendo lugar** cuando un dato no puede entrar al almacén sin transformarse antes: datos personales que se enmascaran en el camino, un volumen enorme que se reduce antes de guardarlo, un destino que solo acepta el resultado.
- **Lo que no se negocia en ninguno de los dos:** cada paso es idempotente. La regla de Natalia del capítulo 4 vale para todo el curso: ninguna tabla final se carga con un `INSERT` suelto; se reemplaza la partición o se fusiona por clave.

**En la tienda:** ELT. La ingesta deja el crudo en bronce y dbt construye plata y oro dentro de la plataforma.

## Arquitectura medallón: bronce, plata y oro

La **arquitectura medallón** (*medallion architecture*) ordena un lago o un almacén en capas según cuánto trabajo tienen los datos encima: **bronce** (*bronze*), lo que llegó, sin tocar; **plata** (*silver*), limpio, tipado y sin duplicados; **oro** (*gold*), lo que consume el negocio. El capítulo 6 la armó sobre el lago de la tienda.

- **Resuelve:** el pantano. Separa lo que llegó de lo que se puede creer, y permite reconstruir todo desde bronce cuando cambia una regla o aparece un error.
- **Cuesta:** guardar los datos tres veces y la disciplina de que nadie lea de bronce para un reporte «porque era más rápido».
- **No hace falta un lago aparte** si solo hay reportes fijos: las mismas tres capas viven dentro del almacén como esquemas (`crudo`, `staging`, `marts`), que es exactamente lo que hace dbt.

**En la tienda:** un lakehouse con formato de tabla (Delta o Iceberg) y las tres capas, porque Irene necesita el detalle de plata para sus modelos y Elena el oro para el tablero.

## Lambda y Kappa

> **Imagínalo así.** Un noticiero da los resultados de una elección en vivo, mesa por mesa, con una cifra que cambia a cada rato. Al día siguiente, el escrutinio oficial publica la cifra definitiva. Los dos son necesarios, y nadie confunde uno con otro: el conteo en vivo sirve para seguir la noche; el oficial, para declarar al ganador.

Cuando hace falta una cifra en segundos y también una exacta, el capítulo 8 mostró dos arquitecturas. **Lambda** tiene dos caminos: una capa por lotes que recalcula todo con exactitud y una capa de velocidad en streaming que cubre lo que pasó desde el último lote. **Kappa** tiene uno solo: un registro de eventos que se puede releer, y para corregir se lanza una versión nueva del trabajo que vuelve a procesar desde el principio.

- **Resuelven:** decisiones que no pueden esperar a mañana sin renunciar a una cifra oficial.
- **Cuestan:** un registro de eventos (Kafka), un motor de streaming y alguien que los opere de día y de noche. Lambda, además, tiene la regla de negocio escrita dos veces, y tarde o temprano dan cifras distintas.
- **No hacen falta** si nadie decide en segundos. Para un reporte del lunes, un lote nocturno es más barato, más simple y más fácil de corregir.

**En la tienda:** una mezcla prudente. Durante las ofertas relámpago, Flink cuenta pedidos por minuto para el tablero en vivo; la cifra oficial de ventas netas sale del lote nocturno, con la regla en un solo lugar. Es la idea de Lambda sin duplicar la definición que se presenta en el comité.

## Modelado dimensional y *slowly changing dimensions*

El **modelado dimensional** (*dimensional modeling*), el método de Kimball del capítulo 5, organiza el almacén en **hechos** (lo que pasó y se mide: cada línea vendida) y **dimensiones** (el contexto por el que se pregunta: cliente, producto, fecha), en un **esquema en estrella** (*star schema*) con un grano escrito en una frase. Las **dimensiones que cambian lentamente** (*slowly changing dimensions*, SCD) deciden qué pasa cuando un atributo cambia: el tipo 1 sobrescribe, el tipo 2 agrega una versión con una clave sustituta nueva, el tipo 3 guarda el valor anterior en otra columna.

- **Resuelve:** preguntas que cruzan áreas («ventas por categoría y ciudad del cliente, por mes») con uniones simples, y la historia de lo que cambia.
- **Cuesta:** diseñar el grano antes de cargar, mantener claves sustitutas y decidir el tipo de SCD de cada atributo.
- **No hace falta** si nadie hace esas preguntas: para explorar el crudo o entrenar un modelo, alcanza con tablas limpias en plata.

**En la tienda:** una estrella con `fct_ventas` al grano de línea de pedido y la ciudad del cliente en SCD tipo 2. La compra de Renata del 14 de octubre sigue en Quito (clave 42) aunque ella se haya mudado a Lima el 1 de noviembre (clave 5001).

## Cambio de datos capturado (CDC)

El **cambio de datos capturado** (*Change Data Capture*, CDC) del capítulo 2 lee el registro de transacciones de la base, en lugar de consultarla, y convierte cada inserción, actualización y borrado en un evento. Debezium es el ejemplo abierto más conocido.

- **Resuelve:** traer cada cambio, también los borrados, con segundos de atraso y sin cargar el origen con consultas.
- **Cuesta:** permisos sobre el registro de la base (en PostgreSQL, la decodificación lógica), un conector que vigilar y un lugar donde dejar los eventos, casi siempre un registro como Kafka.
- **No hace falta** si el origen solo agrega filas, o si un día de atraso está bien: una consulta incremental con marca de agua, más una conciliación de claves para los borrados, resuelve lo mismo con menos piezas.

**En la tienda:** CDC sobre `pedidos` y `pagos`, que cambian de estado y se borran; carga incremental para `clientes` y completa para `productos`, que es chica.

## Data mesh

**Data mesh** (malla de datos), del capítulo 12, reparte la propiedad de los datos entre los dominios del negocio, que los publican como productos con dueño y contrato, sobre una plataforma de autoservicio y con reglas comunes acordadas entre todos.

- **Resuelve:** un equipo central que no da abasto y traduce datos de áreas que no conoce.
- **Cuesta:** ingenieros de datos en cada área, una plataforma de autoservicio madura y un gobierno que se cumpla de forma automática.
- **No hace falta** con un solo equipo de datos: repartir la propiedad sería repartir trabajo que nadie más sabe hacer.

**En la tienda:** todavía no. Natalia tomó de data mesh lo que sirve a cualquier escala: dueños con nombre, contratos entre Diego y la plataforma, un glosario y reglas comunes que se verifican solas.

## Elegir por el problema

Los seis patrones no compiten: responden a preguntas distintas, y una plataforma real combina varios. El orden de las preguntas importa, porque cada una descarta piezas antes de la siguiente.

*Diagrama: **Cinco preguntas para elegir patrones.** Se leen de arriba abajo, en orden. A la izquierda, la pregunta con un ejemplo de la tienda; al centro, las respuestas posibles; a la derecha, el patrón al que lleva la respuesta afirmativa y la alternativa más simple si la respuesta es no. Fíjate en que en cada fila la alternativa simple viene primero en costo: el patrón caro solo entra si la respuesta lo exige.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/13-patrones-de-plataformas.html#13-diagrama-2))

Una regla del capítulo 7 sirve para todas las preguntas: **se mide antes de decidir**. «Mucho volumen» no es una respuesta; «la consulta más grande lee 40 GB y tarda tres segundos en una máquina» sí lo es. Lo mismo para la latencia: «en tiempo real» suele significar «antes de la reunión de las 9:00», y eso lo resuelve un lote.

> **Laboratorio interactivo: Elige un problema y mira qué patrones se recomiendan**
>
> Empieza con Tienda Ejemplo como está hoy y lee qué patrones entran, cuáles no hacen falta y por qué. Después prueba los otros dos casos (una oferta relámpago en vivo y un comercio con ocho áreas) y cambia una respuesta a la vez: mira qué patrón aparece o desaparece con cada una.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/13-patrones-de-plataformas.html#13-lab-1

> **Un caso real.** **La plataforma que se encogió.** Un equipo de datos de una empresa de comercio en línea de la región heredó una plataforma diseñada en su mejor año: streaming para todas las tablas, un clúster de Spark siempre encendido y un lago con más capas que usuarios. Al medir, encontraron que solo dos tableros se miraban más de una vez al día y que la consulta más pesada cabía de sobra en una máquina. Mantuvieron el CDC y el streaming para el inventario, que sí se decidía en minutos; pasaron todo lo demás a lotes nocturnos con un motor de una sola máquina, y apagaron el clúster. La factura mensual bajó a menos de la mitad y las alertas de madrugada casi desaparecieron. Ninguna herramienta era mala: estaban resolviendo problemas que el negocio no tenía.

## La plataforma de la tienda, de punta a punta

Con los patrones elegidos por sus problemas, esta es la plataforma de Tienda Ejemplo al terminar el curso:

*Diagrama: **La plataforma de Tienda Ejemplo.** Cinco columnas de izquierda a derecha con los colores de sus piezas y los capítulos de cada una: fuentes (ámbar), ingesta (verde), almacenamiento en un lakehouse con bronce, plata y oro (azul), transformación (morado) y consumo (rosa). El camino de arriba es el lote: dbt construye las capas y produce la cifra oficial. El de abajo, punteado, es el camino rápido: Kafka y Flink alimentan el tablero en vivo de las ofertas. La franja punteada inferior es la operación que hace confiable todo lo de arriba: orquestación, pruebas, retención, calidad, linaje y gobierno.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/13-patrones-de-plataformas.html#13-diagrama-3))

Lee la figura como una lista de decisiones, cada una con su porqué:

- **CDC para pedidos y pagos**, porque cambian de estado y se borran; **incremental** para lo demás.
- **ELT con dbt**, porque el crudo queda en bronce y cualquier regla se recalcula.
- **Medallón sobre un lakehouse**, porque Irene usa plata y Elena usa oro.
- **Estrella con SCD tipo 2** en la ciudad, porque «ventas por ciudad» debe usar la ciudad del día de la compra.
- **DuckDB en una máquina**, porque lo que se lee cabe; Spark queda anotado para el día en que no.
- **Streaming solo para las ofertas**, con la cifra oficial en el lote.
- **Un equipo central con dueños y contratos**, no data mesh.
- **Orquestación, pruebas, retención, linaje y gobierno** alrededor de todo, porque una cifra que nadie puede defender no sirve, por rápida que sea.

> **Laboratorio interactivo: El recorrido completo de un pedido por la plataforma terminada**
>
> Sigue el pedido 59521 de Renata desde el clic de compra hasta el tablero de Elena y el final de su ciclo de vida. En cada paso mira la forma que tiene el pedido, la pieza de la plataforma, el patrón que se usa y el capítulo donde se enseñó. Avanza con «Siguiente», elige un paso o pulsa «Recorrer solo».
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/13-patrones-de-plataformas.html#13-lab-2

### Práctica (en la terminal): Sigue el pedido 59521 por las capas de la plataforma

Vas a armar una versión mínima de la plataforma con DuckDB (bronce en JSON, plata en Parquet particionado, oro al grano de línea de pedido y el agregado del tablero) y a imprimir el pedido de Renata en cada capa. Trabaja en `~/datos-tienda` con la base recién creada del capítulo 1 y el entorno del capítulo 2. Guarda este programa como `recorrido.py`:

```
"""Sigue el pedido 59521 por la plataforma: origen, bronce, plata, oro y la cifra del tablero."""
import shutil
from pathlib import Path

import duckdb

PEDIDO = 59521
LAGO = Path("lago_recorrido")
shutil.rmtree(LAGO, ignore_errors=True)
LAGO.mkdir()
con = duckdb.connect()
con.sql("INSTALL sqlite; LOAD sqlite; ATTACH 'tienda.db' AS tienda (TYPE sqlite, READ_ONLY)")

print("1. ORIGEN (base de la tienda)")
print(con.sql(f"SELECT pedido_id, cliente_id, creado_en, estado, canal FROM tienda.pedidos WHERE pedido_id = {PEDIDO}"))

# Bronce: copia fiel en JSON, todo como texto, con la fecha de carga
(LAGO / "bronce").mkdir()
for tabla in ["pedidos", "detalle_pedido", "pagos", "clientes"]:
    con.sql(f"COPY (SELECT *, current_date AS _cargado_el FROM tienda.{tabla}) "
            f"TO '{LAGO}/bronce/{tabla}.json' (FORMAT json)")
print("2. BRONCE (JSON tal como llegó)")
with open(LAGO / "bronce" / "pedidos.json", encoding="utf-8") as f:
    print(next(linea.strip() for linea in f if f'"pedido_id":{PEDIDO},' in linea))

# Plata: tipos correctos, Parquet particionado por mes
con.sql(f"""CREATE TABLE stg_pedidos AS
    SELECT pedido_id, cliente_id, CAST(creado_en AS TIMESTAMP) AS creado_en, estado, canal,
           strftime(CAST(creado_en AS TIMESTAMP), '%Y-%m') AS mes
    FROM read_json('{LAGO}/bronce/pedidos.json')""")
(LAGO / "plata").mkdir()
con.sql(f"COPY stg_pedidos TO '{LAGO}/plata/pedidos' (FORMAT parquet, PARTITION_BY (mes))")
print("3. PLATA (Parquet en plata/pedidos/mes=2026-10)")
print(con.sql(f"SELECT pedido_id, creado_en, estado, mes FROM read_parquet('{LAGO}/plata/pedidos/*/*.parquet', "
              f"hive_partitioning = true) WHERE pedido_id = {PEDIDO}"))

# Oro: la tabla de hechos al grano de línea vendida, y el agregado del tablero
con.sql(f"""CREATE TABLE fct_ventas AS
    SELECT p.pedido_id, d.linea, p.cliente_id, d.producto_id, p.creado_en,
           d.cantidad, CAST(d.precio_unitario AS DECIMAL(10,2)) AS precio_unitario,
           CAST(d.cantidad * d.precio_unitario AS DECIMAL(12,2)) AS venta
    FROM stg_pedidos p JOIN read_json('{LAGO}/bronce/detalle_pedido.json') d USING (pedido_id)
    WHERE p.estado IN ('pagado', 'enviado', 'entregado')""")
print("4. ORO (fct_ventas, una fila por línea)")
print(con.sql(f"SELECT pedido_id, linea, producto_id, cantidad, precio_unitario, venta FROM fct_ventas WHERE pedido_id = {PEDIDO}"))

print("5. TABLERO (ventas_mensuales de octubre)")
print(con.sql("""SELECT strftime(creado_en, '%Y-%m') AS mes, SUM(venta) AS ventas_netas, COUNT(DISTINCT pedido_id) AS pedidos
                 FROM fct_ventas WHERE creado_en >= '2026-10-01' AND creado_en < '2026-11-01'
                 GROUP BY 1"""))
```

```
# Windows
cd $HOME\datos-tienda
.venv\Scripts\activate
python recorrido.py

# macOS y Linux
cd ~/datos-tienda
source .venv/bin/activate
python3 recorrido.py
```

1. Compara la fila del pedido en el origen, en bronce y en plata: ¿qué cambió en cada paso?
2. Cuenta las filas del pedido en oro y suma sus ventas.
3. Abre la carpeta `lago_recorrido/plata/pedidos` y mira sus subcarpetas.

**Qué observar:** el mismo pedido cambia de forma en cada capa. En bronce es texto JSON con todo tal como llegó, más la fecha de carga; en plata, `creado_en` ya es un `TIMESTAMP` y el pedido vive en la carpeta `mes=2026-10`; en oro se abre en dos filas, una por línea (13,90 y 159,80), que suman los US$ 173,70 del pago. El tablero da US$ 782.785,77 en 8.376 pedidos, la cifra que el curso rastreó desde el capítulo 1. Cada `print` es una pieza de la plataforma, en cinco líneas de SQL cada una: lo que la hace de producción es todo lo que esta práctica no tiene (incremental, pruebas, orquestación, retención, linaje), y que el capítulo 14 enseña a pedir.

> **En la práctica.** **La respuesta al proveedor.** Natalia le devolvió a Elena una página: las cinco preguntas, las respuestas de Tienda Ejemplo con sus mediciones (la consulta más grande lee unos pocos megabytes de Parquet; las decisiones en segundos, solo durante las ofertas; un equipo de datos) y los patrones que salen de ellas. Al final, tres señales que harían cambiar la plataforma y qué se agregaría en cada caso: si los eventos de la app superan lo que lee una máquina, Spark; si se decide en minutos fuera de las ofertas, más streaming; si Pagos contrata a su propio ingeniero de datos, su primer producto de datos con contrato. Elena llevó la página al comité en lugar de la presentación del proveedor.

## La idea clave

Cada patrón del curso resuelve un problema concreto y tiene un costo concreto: ELT, para recalcular sin volver al origen; medallón, para no convertir el lago en un pantano; Lambda y Kappa, para decidir en segundos sin perder la cifra exacta; la estrella con SCD, para cruzar áreas con historia; CDC, para ver cada cambio sin cargar el origen; data mesh, para cuando un equipo central ya no alcanza. La arquitectura se elige por las respuestas del negocio, medidas, y no por la herramienta de moda: la plataforma más simple que resuelve el problema es la mejor.

## Pruébate

### Pruébate

- **¿Cuándo conviene todavía ETL en lugar de ELT?**
  Respuesta: Cuando un dato no puede entrar al almacén sin transformarse antes (por ejemplo, datos personales que se enmascaran en el camino) o cuando el volumen se reduce mucho antes de guardarlo.
- **¿Por qué Tienda Ejemplo no usa Lambda ni Kappa para la cifra oficial de ventas netas?**
  Respuesta: Porque nadie decide la cifra oficial en segundos: el lote nocturno es exacto, más barato y tiene la regla en un solo lugar. El streaming se usa solo para el tablero en vivo de las ofertas.
- **Si el origen solo agrega filas y nadie necesita segundos, ¿hace falta CDC?**
  Respuesta: No: una carga incremental con marca de agua y escritura por clave resuelve lo mismo con menos piezas.
- **¿Qué problema resuelve la SCD tipo 2 en la plataforma de la tienda?**
  Respuesta: Que las ventas queden unidas a la ciudad que el cliente tenía el día de la compra: la de Renata del 14 de octubre sigue en Quito aunque se mude a Lima.
- **¿Por qué se mide antes de elegir un patrón?**
  Respuesta: Porque «mucho volumen» o «tiempo real» suelen ser impresiones; el tamaño de lo que lee una consulta y el momento real de la decisión deciden si hace falta un clúster o streaming.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es Data Vault y en qué se diferencia del modelado dimensional de Kimball y del enfoque de Inmon?
   Pista: busca «Data Vault 2.0 hubs links satellites».
2. ¿Qué es el *reverse ETL* y por qué llevar datos del almacén de vuelta a los sistemas operativos se volvió un patrón?
3. ¿Qué prometen las integraciones «zero-ETL» entre bases transaccionales y almacenes de la nube, y qué siguen necesitando?
4. ¿Qué es un *data fabric* y en qué se parece y se diferencia de data mesh?
5. ¿Qué es un *streaming lakehouse* y qué proyectos abiertos, como Apache Paimon o Apache Fluss, intentan unir streaming y formatos de tabla?
   Pista: busca «streaming lakehouse Paimon».

## Para saber más

### Para saber más

- [The Data Warehouse Toolkit: técnicas de modelado dimensional](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/) · Kimball Group, en inglés
- [Lambda architecture](https://en.wikipedia.org/wiki/Lambda_architecture) · resumen con la crítica de Kappa y sus referencias, en inglés
- [Debezium](https://debezium.io/documentation/reference/stable/index.html) · documentación del conector de CDC, en inglés
- [Data Mesh Principles and Logical Architecture](https://martinfowler.com/articles/data-mesh-principles.html) · Zhamak Dehghani, en inglés
