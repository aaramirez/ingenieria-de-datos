---
titulo: "El ciclo de vida del dato: de su creación a su destrucción"
curso: "Ingeniería de datos"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/ingenieria-de-datos/01-el-trabajo-de-los-datos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El ciclo de vida del dato: de su creación a su destrucción

*Una cifra del tablero de ventas no aparece sola: nace en el clic de un cliente y pasa por una base de datos, una ingesta, un almacén y varias transformaciones antes de llegar a la pantalla de la gerente. Este capítulo sigue ese viaje, presenta las piezas de una plataforma de datos y los oficios que la sostienen, y crea la tienda en línea que acompaña todo el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ingenieria-de-datos/01-el-trabajo-de-los-datos.html.

## Una cifra del tablero, rastreada hasta su origen

Es lunes y hay comité comercial en Tienda Ejemplo, una tienda en línea que vende artículos para el hogar, la cocina y la oficina. Elena Vargas, la gerente comercial, abre el **tablero** (*dashboard*), la pantalla con gráficos que resume el negocio: «Ventas netas de octubre: US$ 782.785,77». Martín Salas, el analista de ventas, levanta la mano. En su hoja de cálculo, la que arma cada lunes copiando exportaciones, octubre dio US$ 860.953,19. Casi 80.000 dólares de diferencia.

Elena hace la pregunta que da origen a este curso: «¿De dónde salió esta cifra?». Nadie en la sala lo sabe con seguridad. Natalia Herrera, la ingeniera de datos que entró a la empresa hace dos semanas, se ofrece a averiguarlo.

> **Imagínalo así.** Abres el grifo y sale agua. Detrás hay un río, una planta que la limpia, tanques que la guardan, tuberías que la llevan y alguien que mide si es potable. Nadie piensa en todo eso hasta el día en que el agua sale turbia: entonces hay que recorrer el camino al revés, desde el grifo hasta el río, para saber en qué tramo se ensució. Una cifra de un tablero es ese vaso de agua.

Natalia recorre el camino hacia atrás. La barra de octubre del tablero sale de una consulta que suma una tabla de ventas. Esa tabla la construye un proceso nocturno que limpia y une datos. Esos datos son una copia de la base de la tienda, que alguien trae cada hora. Y en la base, al final del camino, está el origen: el clic de una clienta en el botón «Pagar». Por ejemplo, el de Renata Ortiz, de Quito, que el 14 de octubre a las 19:32 compró un reloj de pared y dos parlantes por US$ 173,70.

A ese camino completo, de la fuente al tablero, se le llama **pipeline de datos** (*data pipeline*, tubería de datos): la cadena de pasos automáticos que mueve y transforma los datos. Y el oficio de diseñarlo, construirlo y mantenerlo funcionando es la **ingeniería de datos** (*data engineering*).

En el recorrido, Natalia encuentra la diferencia. Martín sumaba todos los pagos de los pedidos de octubre, incluidos los rechazados (un cliente cuya tarjeta falla y lo vuelve a intentar deja dos filas de pago) y los reembolsos de las devoluciones. El tablero, en cambio, cuenta solo los pedidos pagados, enviados o entregados. Ninguno de los dos «se equivocó» al sumar: usaban definiciones distintas de la misma palabra. Esa es la primera lección del oficio: **una cifra sin su definición y su origen no vale nada**.

*Diagrama: **El viaje del pedido de Renata, y el rastreo hacia atrás.** Cada columna es una pieza de la plataforma, con su color: la base de la tienda (ámbar), la ingesta (verde), el almacenamiento (azul), la transformación (morado) y el tablero (rosa). El tiempo corre hacia abajo, con la hora a la izquierda: el clic y el pago a las 19:32 y 19:35, la copia de las 20:00, el proceso de las 2:00 y el tablero listo a las 6:00 del día siguiente. La flecha punteada roja de abajo es lo que hizo Natalia: recorrer el camino al revés, desde la barra del tablero hasta la fila de origen.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/01-el-trabajo-de-los-datos.html#01-diagrama-1))

> **Laboratorio interactivo: El viaje de un dato: del clic de compra a la barra del tablero**
>
> Avanza paso a paso con el pedido 59521 de Renata. En cada paso verás en qué forma está el dato (una fila, un archivo, una tabla, una suma) y a qué hora llega. En el último paso cambia la definición de «ventas netas» y mira cómo se mueve la barra de octubre.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/01-el-trabajo-de-los-datos.html#01-lab-1

> **Un caso real.** **Una hoja de cálculo que se comió 16.000 casos.** En octubre de 2020, la agencia de salud pública de Inglaterra reconoció que casi 16.000 resultados positivos de COVID-19 no habían entrado a tiempo al sistema de rastreo de contactos. Los laboratorios enviaban archivos CSV, y un paso intermedio los cargaba en una plantilla con el formato antiguo de Excel (`.xls`), que admite como máximo 65.536 filas: lo que sobraba se perdía sin aviso. Durante una semana miles de contactos no recibieron la llamada. Lo que enseña es que un pipeline hecho a mano funciona hasta el día en que crece, y que sin controles de volumen nadie se entera de que faltan filas.

## El ciclo de vida del dato: crear, capturar, guardar, procesar, usar, compartir, archivar y destruir

El viaje del pedido de Renata no termina en el tablero. Un dato tiene una vida completa, desde que nace hasta que se borra, y cada etapa pide herramientas y decisiones distintas. A esa vida se le llama **ciclo de vida del dato** (*data lifecycle*).

> **Imagínalo así.** Piensa en un tomate. Se cosecha en el campo, llega en camión al mercado, se guarda en la bodega, se corta en la cocina, se sirve en un plato y, si sobra, se congela o se bota. Si el cocinero no sabe cuándo se cosechó, no sabe si todavía sirve; si nadie bota lo vencido, la bodega se llena de basura. Los datos se comportan igual.

Las ocho etapas, con el pedido de Renata:

1. **Crear.** El dato nace en una aplicación: Renata toca «Pagar» y el sistema de la tienda escribe una fila en la tabla `pedidos`.
2. **Capturar.** Un proceso lo copia desde la base de la tienda hacia la plataforma de datos, sin molestar a la tienda mientras vende. A esto se le llama **ingesta** (*ingestion*).
3. **Guardar.** La copia se almacena en un lugar pensado para analizar, en un formato que haga rápidas las consultas.
4. **Procesar.** Se limpia, se une con los clientes y productos, se descartan los pedidos cancelados y se calculan totales.
5. **Usar.** Elena mira el tablero; Martín responde una pregunta con SQL; Irene, la científica de datos, entrena un pronóstico de demanda.
6. **Compartir.** Los datos salen del equipo: un informe para el directorio, un archivo para un proveedor, una tabla que otro equipo consulta.
7. **Archivar.** Los pedidos de hace tres años casi no se consultan, pero hay que conservarlos: se mueven a un almacenamiento más barato.
8. **Destruir.** Cuando vence su plazo, o cuando un cliente pide que lo borren, el dato se elimina de verdad, también de las copias.

Las tres primeras etapas mueven el dato, las dos del medio le sacan valor y las tres últimas deciden cuánto tiempo vive y quién lo ve. Muchos equipos solo piensan en las primeras cinco. Las últimas tres son las que traen problemas legales y costos que nadie esperaba.

*Diagrama: **El ciclo de vida del dato y los capítulos del curso.** Empieza arriba a la izquierda, en «Crear», y sigue las flechas: la fila de arriba va hacia la derecha (crear, capturar, guardar, procesar) y la de abajo vuelve hacia la izquierda (usar, compartir, archivar, destruir). Cada etapa lleva el color de la pieza de la plataforma que la resuelve y, abajo, los capítulos que la tratan. La franja punteada son los capítulos que cruzan todo el ciclo: orquestación, calidad y gobierno, patrones y prompts.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/01-el-trabajo-de-los-datos.html#01-diagrama-2))

## El mapa del curso: cada capítulo en su etapa del ciclo

El curso sigue el ciclo en cuatro partes. La primera, «De dónde vienen los datos», cubre crear, capturar y la forma de guardar: este capítulo, las fuentes y la ingesta (capítulo 02) y los formatos de archivo (capítulo 03). La segunda, «Mover y guardar», arma los pipelines de ETL y ELT (04), el almacén de datos con su modelo para el tablero (05) y el lago con su arquitectura por capas (06). La tercera, «Procesar a escala», resuelve lo que no cabe en una máquina (07) y lo que no puede esperar a la noche (08). La cuarta, «Operar la plataforma», junta todo lo que la mantiene confiable: la orquestación (09), las pruebas de datos (10), la retención y el borrado (11), la calidad, el linaje y el gobierno (12), un catálogo de patrones (13) y los prompts para que un asistente de IA genere pipelines de producción (14).

| Etapa del ciclo | Capítulos |
|---|---|
| Crear | 01 |
| Capturar | 02, 08 |
| Guardar | 03, 05, 06 |
| Procesar | 04, 07, 08, 10 |
| Usar | 05, 10 |
| Compartir | 12 |
| Archivar y destruir | 11 |
| Todo el ciclo | 09, 12, 13, 14 |

## Las piezas de una plataforma: fuentes, ingesta, almacenamiento, transformación, consumo

Si el ciclo de vida es la historia del dato, la **plataforma de datos** (*data platform*) es la infraestructura por la que pasa: el conjunto de sistemas que lo traen, lo guardan, lo transforman y lo entregan. Casi todas las plataformas, de una tienda pequeña o de un banco, tienen las mismas cinco piezas.

> **Imagínalo así.** Un restaurante tiene proveedores que traen los ingredientes, una puerta de servicio por donde entran, una despensa y una cámara de frío donde se guardan, una cocina donde se preparan y un salón donde se sirven. Además hay un jefe de cocina que decide qué se prepara primero y alguien que revisa que nada esté vencido. Cambia la escala, pero las piezas son las mismas en un puesto callejero y en un hotel.

- **Fuentes** (*sources*). Donde nacen los datos: la base de la tienda, la API del procesador de pagos, archivos que mandan los proveedores, los eventos de la app (qué pantallas se abrieron). La plataforma no es dueña de las fuentes; las lee.
- **Ingesta.** Trae los datos desde las fuentes, por lotes o en un flujo continuo, idealmente solo lo que cambió y sin tumbar el origen. Es el capítulo 02.
- **Almacenamiento** (*storage*). Donde viven los datos para analizar: un **almacén de datos** (*data warehouse*), una base pensada para consultas analíticas, o un **lago de datos** (*data lake*), archivos baratos en almacenamiento de objetos, o los dos juntos en un *lakehouse*.
- **Transformación** (*transformation*). Convierte la copia cruda en tablas útiles: limpia, une, filtra y agrega. Ahí vive la definición de «ventas netas».
- **Consumo** (*serving*). Lo que ve la gente: tableros, consultas de analistas, modelos de aprendizaje automático, archivos para otros sistemas.

Debajo de las cinco piezas corre una sexta, transversal: **operar la plataforma**. Alguien tiene que decidir en qué orden corre cada paso y qué pasa si uno falla (la **orquestación**, *orchestration*), probar que los datos sean correctos, saber de dónde viene cada columna (el **linaje**, *lineage*) y quién responde por cada tabla (el **gobierno**, *governance*).

*Diagrama: **El mapa de la plataforma de Tienda Ejemplo.** Es la figura guía del curso. Las cinco columnas son las piezas, de izquierda a derecha y con su color: fuentes (ámbar), ingesta (verde), almacenamiento (azul), transformación (morado) y consumo (rosa). Bajo el nombre de cada pieza, los capítulos que la construyen, y en cada recuadro, lo que hay en ella con ejemplos de herramientas del mercado. La franja punteada de abajo es la operación, que toca todas las piezas. Vuelve a esta figura en cualquier capítulo para ubicar la pieza que se está armando.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/01-el-trabajo-de-los-datos.html#01-diagrama-3))

Las herramientas del mercado se acomodan en esas piezas. Hay cientos y cambian cada año, pero las piezas no: si sabes en qué columna va una herramienta, sabes qué problema resuelve y con qué otras compite. A noviembre de 2026, algunos ejemplos públicos son Debezium, Airbyte y Fivetran en la ingesta; Snowflake, BigQuery, Redshift y DuckDB en el almacenamiento; Spark y dbt en la transformación; Airflow y Dagster en la orquestación; Metabase, Superset y Power BI en el consumo. El curso los nombra como ejemplos, no como recomendaciones.

> **Laboratorio interactivo: Arma el mapa de una plataforma**
>
> Arrastra cada herramienta del mercado a la pieza donde trabaja, o tócala y luego toca la pieza. Las que caen en su lugar toman el color de la pieza; si te equivocas, la lectura te dice por qué no va ahí.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/01-el-trabajo-de-los-datos.html#01-lab-2

## Datos operacionales frente a datos analíticos: OLTP y OLAP

¿Por qué Natalia no conecta el tablero directo a la base de la tienda y se ahorra todo el pipeline? Porque la base de la tienda y la plataforma de datos hacen trabajos opuestos.

> **Imagínalo así.** La caja registradora de un supermercado atiende a un cliente por vez, rápido y sin errores: escanea, cobra, imprime el recibo y pasa al siguiente. El contador que cierra el mes hace lo contrario: no atiende a nadie, pero suma todas las ventas de treinta días por sección, por sucursal y por día. Si el contador se sentara en la caja a hacer sus sumas, la fila llegaría hasta la calle.

La base de la tienda es un sistema **OLTP** (*Online Transaction Processing*, procesamiento de transacciones en línea): miles de operaciones pequeñas por minuto, cada una lee o escribe unas pocas filas completas (crear el pedido 59521, cambiar su estado a «enviado»), y todas deben quedar bien aunque ocurran al mismo tiempo. La plataforma de datos sirve consultas **OLAP** (*Online Analytical Processing*, procesamiento analítico en línea): pocas consultas, pero cada una recorre millones de filas y solo unas cuantas columnas (sumar el monto de todos los pedidos de octubre por ciudad).

|  | OLTP: la base de la tienda | OLAP: la plataforma de datos |
|---|---|---|
| Para qué | Que la tienda funcione | Entender el negocio |
| Quién la usa | La aplicación, miles de veces por minuto | Analistas, tableros y modelos |
| Cada consulta toca | Pocas filas, todas sus columnas | Millones de filas, pocas columnas |
| Escrituras | Constantes: insertar y actualizar | En cargas, por lotes o en flujo |
| Historia | El estado actual (el pedido está «entregado») | Cómo cambió en el tiempo |
| Modelo de datos | Normalizado, sin repetir nada | Pensado para leer: hechos y dimensiones |

Mezclarlos sale caro. Una consulta que suma diez meses de pedidos en la base de la tienda compite por disco y memoria con los clientes que están pagando, y Diego Paz, el desarrollador dueño de esa base, tiene razón en no querer que nadie la toque. Además, la base OLTP guarda solo el presente: si Renata se muda de Quito a Lima, su fila dice Lima, y las ventas de octubre «se mudan» con ella. Separar los dos mundos es la decisión que da origen a toda la plataforma. Cómo funciona una base relacional por dentro (índices, transacciones) está en [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html).

*Diagrama: **OLTP y OLAP leen la misma tabla de dos formas.** Las dos cuadrículas son una versión simplificada de la tabla `pedidos`, con el total de cada pedido en una columna: cada fila es un pedido y cada columna, un campo. A la izquierda, la consulta de la tienda trae una fila completa (la del pedido 59521, en ámbar). A la derecha, la consulta del tablero recorre todas las filas, pero solo dos columnas, fecha y total (en azul). Abajo, la consulta de cada lado y cuántas veces por minuto ocurre. Esta diferencia explica los formatos por columnas del capítulo 03.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/01-el-trabajo-de-los-datos.html#01-diagrama-4))

## Ingeniero, analista y científico de datos: quién hace qué

En el comité había cuatro personas mirando la misma cifra con oficios distintos. Conviene distinguirlos, porque cada uno necesita algo diferente de la plataforma.

> **Imagínalo así.** En una obra, el arquitecto decide qué se construye, el ingeniero civil se asegura de que el agua y la luz lleguen a cada piso y el decorador hace que el departamento sea habitable. Si el agua no llega, el mejor decorador del mundo no puede hacer nada.

| Rol | Pregunta que se hace | Qué produce | En Tienda Ejemplo |
|---|---|---|---|
| **Ingeniero de datos** (*data engineer*) | ¿Llegan los datos completos, a tiempo y bien? | Pipelines, tablas confiables, la plataforma | Natalia Herrera |
| **Ingeniero de analítica** (*analytics engineer*) | ¿Las tablas responden las preguntas del negocio con una sola definición? | Modelos en SQL probados, métricas | El papel que Martín empieza a tomar en el capítulo 10 |
| **Analista de datos** (*data analyst*) | ¿Qué pasó y por qué? | Consultas, tableros, informes | Martín Salas |
| **Científico de datos** (*data scientist*) | ¿Qué va a pasar? | Modelos estadísticos y de aprendizaje automático | Irene Castro |
| Dueños y usuarios | ¿Qué decido con esto? | Decisiones, definiciones | Elena Vargas (dueña de la métrica), Diego Paz (dueño de la base) |

Los límites se cruzan y en un equipo chico una persona hace dos o tres papeles. Lo importante es el orden: sin ingeniería de datos, el analista pasa el 80 % del tiempo copiando y limpiando, y el científico entrena modelos con datos que nadie verificó. El análisis y la visualización están en [Ciencia de datos](https://aaramirez.github.io/ciencia-de-datos/temario.html), y llevar modelos a producción, en [IA en producción (MLOps)](https://aaramirez.github.io/mlops/temario.html).

> **En la práctica.** **La primera semana de Natalia.** Antes de instalar ninguna herramienta, Natalia hizo tres cosas. Escribió en una página la definición de «ventas netas» y se la hizo firmar a Elena, que quedó como dueña de la métrica. Le pidió a Diego una réplica de solo lectura de la base, para no consultar la de producción. Y anotó cada paso que Martín hacía a mano los lunes: siete exportaciones, tres hojas de cálculo y un correo. Esa lista es el primer pipeline que va a automatizar, en el capítulo 04.

## Breve historia: del *data warehouse* de los noventa al *lakehouse*

Las piezas de hoy son la respuesta a problemas que fueron apareciendo durante cincuenta años. Conocer el orden ayuda a entender por qué conviven nombres que parecen hacer lo mismo.

En 1970, Edgar F. Codd propuso el **modelo relacional**: datos en tablas con filas y columnas, consultados con un lenguaje declarativo que después sería SQL. Durante los ochenta las empresas llenaron bases relacionales para operar, y descubrieron que no servían para analizar. En los noventa nació el **almacén de datos** con dos escuelas: Bill Inmon, que en 1992 publicó *Building the Data Warehouse*, y Ralph Kimball, que en 1996 publicó *The Data Warehouse Toolkit* con el modelado dimensional que verás en el capítulo 05.

En los 2000, la web generó más datos de los que cabían en una máquina. En 2004, Google publicó el artículo de **MapReduce**, una forma de repartir un cálculo entre miles de computadores baratos, y en 2006 apareció Hadoop, su versión de código abierto. En 2010 se popularizó el término **data lake** para guardar todo, crudo y barato, y decidir después qué hacer con ello. A comienzos de esa década llegaron los almacenes en la nube (BigQuery, Redshift y luego Snowflake), que separaron el almacenamiento del cómputo, y en 2014 salió la primera versión estable de Spark, más rápido que MapReduce porque trabaja en memoria (capítulo 07).

Los lagos tenían un problema: sin transacciones ni esquemas, muchos se volvieron pantanos. Desde 2016, dbt llevó las prácticas del software (versiones, pruebas, revisión) a las transformaciones en SQL. Entre 2017 y 2019 aparecieron formatos de tabla como Apache Iceberg y Delta Lake, que agregan transacciones y versiones sobre archivos en el lago, y en 2021 un artículo académico bautizó la combinación como **lakehouse**: un lago con las garantías de un almacén (capítulo 06).

*Diagrama: **Cincuenta años de plataformas de datos.** La línea del tiempo va de izquierda a derecha, con las fechas espaciadas para que se lean, no a escala. Cada hito tiene el color de la idea que trae: bases y almacenes (azul), procesamiento distribuido (morado), lagos e ingesta (verde) y transformaciones y lakehouse (rosa). Las franjas de abajo marcan las tres épocas: el almacén, el *big data* y la plataforma moderna.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/01-el-trabajo-de-los-datos.html#01-diagrama-5))

## La tienda en línea: el ejemplo que se construye en todo el curso

Para que cada herramienta tenga un ejemplo concreto, el curso construye una sola plataforma, la de **Tienda Ejemplo** (`www.tienda.ejemplo.com`), una tienda ficticia que vende por su web y su app a diez ciudades de Latinoamérica. Todos los datos son inventados.

La base de la tienda tiene cinco tablas. Es una base **SQLite**, un motor de base de datos que vive en un solo archivo y viene incluido en Python, y hace el papel de la base de producción de Diego:

| Tabla | Qué guarda | Columnas principales | Filas |
|---|---|---|---|
| `clientes` | Quién compra | `cliente_id`, `nombre`, `email`, `ciudad`, `fecha_alta`, `actualizado_en` | 5.000 |
| `productos` | Qué se vende | `producto_id`, `sku`, `nombre`, `categoria`, `precio` | 200 |
| `pedidos` | Cada compra | `pedido_id`, `cliente_id`, `creado_en`, `estado`, `canal`, `actualizado_en` | 65.316 |
| `detalle_pedido` | Las líneas de cada compra | `pedido_id`, `linea`, `producto_id`, `cantidad`, `precio_unitario` | 114.112 |
| `pagos` | Cada intento de cobro | `pago_id`, `pedido_id`, `metodo`, `monto`, `estado`, `pagado_en` | 67.281 |

Los pedidos van del 1 de enero al 31 de octubre de 2026, con una semana de descuentos del 19 al 25 de octubre. Un pedido pasa por los estados `creado`, `pagado`, `enviado` y `entregado`, y puede terminar `cancelado` o `devuelto`. Un pago puede quedar `aprobado`, `rechazado` o `reembolsado`. La columna `actualizado_en` dice cuándo cambió una fila por última vez: el capítulo 02 la usa para traer solo lo nuevo. Y hay suciedad a propósito, como en cualquier base real: algunos correos vacíos y ciudades mal escritas, que los capítulos 10 y 12 aprenden a detectar.

La cifra que se rastrea en todo el curso es la del comité: **ventas netas de octubre de 2026 = US$ 782.785,77**, la suma de las líneas de los 8.376 pedidos creados en octubre que quedaron pagados, enviados o entregados. La clienta que se sigue es Renata Ortiz (`cliente_id` 1042), y su pedido, el 59521.

Los datos salen de un **generador de datos sintéticos** (*synthetic data generator*), un script que fabrica datos realistas pero inventados a partir de una **semilla** (*random seed*): el mismo número produce siempre los mismos datos, así que tus cifras serán iguales a las del curso.

### Práctica (en la terminal): Crea la base de Tienda Ejemplo y encuentra la cifra del tablero

Vas a guardar el generador del curso, crear la base de la tienda y repetir el rastreo de Natalia con cuatro definiciones de «ventas». Solo necesitas Python 3.10 o más reciente: no hay que instalar nada más. Crea primero la carpeta de trabajo del curso:

```
# Windows
mkdir $HOME\datos-tienda
cd $HOME\datos-tienda

# macOS y Linux
mkdir -p ~/datos-tienda
cd ~/datos-tienda
```

1. Guarda este script como `generar_tienda.py` en la carpeta `datos-tienda`. Es el generador de todo el curso: los capítulos siguientes lo usan.

```
"""Datos sintéticos de Tienda Ejemplo para el curso «Ingeniería de datos».

Crea la base transaccional de la tienda (SQLite) con clientes, productos, pedidos,
líneas de pedido y pagos del 1 de enero al 31 de octubre de 2026. Todo es inventado
y sale de una semilla: la misma semilla da siempre los mismos datos.

Uso:
  python generar_tienda.py                 crea la base desde cero (semilla 42)
  python generar_tienda.py --avanzar       agrega el día siguiente: pedidos nuevos,
                                           cambios de estado, mudanzas y borrados
  python generar_tienda.py --csv           además exporta cada tabla a csv/
Opciones: --semilla N, --escala N (multiplica clientes y pedidos), --carpeta RUTA
Solo usa la biblioteca estándar de Python 3.10 o más reciente.
"""
import argparse
import bisect
import csv
import datetime as dt
import random
import sqlite3
from pathlib import Path

INICIO, FIN = dt.date(2026, 1, 1), dt.date(2026, 10, 31)
PROMO = (dt.date(2026, 10, 19), dt.date(2026, 10, 25))  # semana de descuentos: 15 % menos
CIUDADES = ["Lima", "Bogotá", "Ciudad de México", "Santiago", "Quito",
            "Guadalajara", "Medellín", "Guayaquil", "Santo Domingo", "Panamá"]
PESO_CIUDAD = [18, 16, 15, 12, 9, 8, 7, 6, 5, 4]
NOMBRES = ["Sofía", "Lucas", "Martina", "Joaquín", "Valentina", "Nicolás", "Isabella",
           "Emilio", "Paula", "Gabriel", "Renata", "Felipe", "Antonia", "Sebastián", "Elisa",
           "Bruno", "Clara", "Hugo", "Olivia", "Iván", "Abril", "Diego", "Noelia", "Álvaro",
           "Lorena", "Ramiro", "Ximena", "Gonzalo", "Mónica", "Esteban"]
APELLIDOS = ["García", "Rodríguez", "López", "Martínez", "Gómez", "Díaz", "Torres",
             "Flores", "Rojas", "Vega", "Castro", "Ortiz", "Silva", "Mendoza", "Herrera",
             "Ríos", "Navarro", "Cruz", "Aguilar", "Paredes", "Salinas", "Ibarra", "Fuentes",
             "Campos", "Medina"]
CATEGORIAS = {"Hogar": (8, 90), "Cocina": (5, 70), "Electrónica": (15, 400),
              "Papelería": (2, 25), "Deportes": (10, 150), "Juguetes": (6, 80)}
ARTICULOS = {"Hogar": ["Lámpara de mesa", "Cojín", "Cortina", "Espejo", "Reloj de pared", "Alfombra"],
             "Cocina": ["Sartén", "Olla", "Juego de cuchillos", "Tabla de picar", "Cafetera", "Licuadora"],
             "Electrónica": ["Audífonos", "Parlante", "Cargador", "Teclado", "Mouse", "Cámara web"],
             "Papelería": ["Cuaderno", "Set de lápices", "Agenda", "Marcadores", "Carpeta", "Calculadora"],
             "Deportes": ["Balón", "Mat de yoga", "Botella", "Mancuernas", "Cuerda", "Mochila"],
             "Juguetes": ["Rompecabezas", "Bloques", "Peluche", "Juego de mesa", "Pelota", "Muñeco"]}
METODOS, PESO_METODO = ["tarjeta", "transferencia", "billetera"], [60, 22, 18]

ESQUEMA = """
CREATE TABLE clientes (cliente_id INTEGER PRIMARY KEY, nombre TEXT NOT NULL, email TEXT,
  ciudad TEXT NOT NULL, fecha_alta TEXT NOT NULL, actualizado_en TEXT NOT NULL);
CREATE TABLE productos (producto_id INTEGER PRIMARY KEY, sku TEXT NOT NULL UNIQUE,
  nombre TEXT NOT NULL, categoria TEXT NOT NULL, precio DECIMAL(10,2) NOT NULL);
CREATE TABLE pedidos (pedido_id INTEGER PRIMARY KEY, cliente_id INTEGER NOT NULL
  REFERENCES clientes, creado_en TEXT NOT NULL, estado TEXT NOT NULL, canal TEXT NOT NULL,
  actualizado_en TEXT NOT NULL);
CREATE TABLE detalle_pedido (pedido_id INTEGER NOT NULL REFERENCES pedidos, linea INTEGER
  NOT NULL, producto_id INTEGER NOT NULL REFERENCES productos, cantidad INTEGER NOT NULL,
  precio_unitario DECIMAL(10,2) NOT NULL, PRIMARY KEY (pedido_id, linea));
CREATE TABLE pagos (pago_id INTEGER PRIMARY KEY, pedido_id INTEGER NOT NULL REFERENCES
  pedidos, metodo TEXT NOT NULL, monto DECIMAL(10,2) NOT NULL, estado TEXT NOT NULL,
  pagado_en TEXT NOT NULL);
CREATE INDEX ix_pedidos_actualizado ON pedidos (actualizado_en);
CREATE INDEX ix_pagos_pedido ON pagos (pedido_id);
CREATE TABLE _meta (clave TEXT PRIMARY KEY, valor TEXT NOT NULL);
"""

def ts(momento):
    return momento.strftime("%Y-%m-%d %H:%M:%S")

def hora_de_compra(rng, dia):
    h = rng.choices(range(24), weights=[1, 1, 1, 1, 1, 2, 3, 5, 7, 8, 9, 9,
                                        10, 9, 8, 8, 9, 10, 11, 12, 12, 10, 6, 3])[0]
    return dt.datetime.combine(dia, dt.time(h, rng.randrange(60), rng.randrange(60)))

class Tienda:
    def __init__(self, con, rng):
        self.con, self.rng = con, rng
        self.prod = con.execute("SELECT producto_id, precio FROM productos").fetchall()
        fila = con.execute("SELECT COALESCE(MAX(pedido_id), 0), (SELECT COALESCE(MAX(pago_id), 0)"
                           " FROM pagos) FROM pedidos").fetchone()
        self.sig_pedido, self.sig_pago = fila[0] + 1, fila[1] + 1
        self.ped, self.det, self.pag = [], [], []

    def pedido(self, cliente_id, momento, tope, lineas=None):
        """Crea un pedido con sus líneas y pagos; tope = último instante posible del estado."""
        rng, pid = self.rng, self.sig_pedido
        self.sig_pedido += 1
        promo = PROMO[0] <= momento.date() <= PROMO[1]
        if lineas is None:
            n = rng.choices([1, 2, 3, 4], weights=[50, 30, 15, 5])[0]
            elegidos = rng.sample(self.prod, n)
            lineas = [(p, rng.choices([1, 2, 3], weights=[75, 18, 7])[0]) for p in elegidos]
        total = 0.0
        for i, ((prod_id, precio), cant) in enumerate(lineas, 1):
            unit = round(precio * 0.85, 2) if promo else precio
            self.det.append((pid, i, prod_id, cant, unit))
            total += cant * unit
        total = round(total, 2)
        metodo = rng.choices(METODOS, weights=PESO_METODO)[0]
        edad = (tope.date() - momento.date()).days
        cambio = momento + dt.timedelta(minutes=rng.randint(1, 20))
        dado = rng.random()
        if dado < 0.05:  # cancelado antes de pagar; a veces con un intento rechazado
            if rng.random() < 0.4:
                self.pag.append((metodo, pid, total, "rechazado", ts(cambio)))
            estado, actualizado = "cancelado", momento + dt.timedelta(hours=rng.randint(1, 30))
        elif dado < 0.08:  # carrito abandonado: nunca se pagó
            if rng.random() < 0.3:
                self.pag.append((metodo, pid, total, "rechazado", ts(cambio)))
            estado, actualizado = "creado", momento
        else:
            if rng.random() < 0.06:  # primer intento rechazado, el segundo pasa
                self.pag.append((metodo, pid, total, "rechazado", ts(cambio)))
                cambio += dt.timedelta(minutes=rng.randint(2, 15))
            self.pag.append((metodo, pid, total, "aprobado", ts(cambio)))
            estado, actualizado = "pagado", cambio
            if edad >= 2 or (edad == 1 and rng.random() < 0.6):
                estado = "enviado"
                actualizado = cambio + dt.timedelta(days=rng.randint(1, min(2, edad)),
                                                    minutes=rng.randint(0, 600))
            if edad >= 8 or (edad >= 5 and rng.random() < 0.95):
                estado = "entregado"
                actualizado = momento + dt.timedelta(days=rng.randint(3, min(6, edad)),
                                                     minutes=rng.randint(0, 600))
            if estado == "entregado" and edad >= 20 and rng.random() < 0.03:
                devolucion = actualizado + dt.timedelta(days=rng.randint(5, 15))
                if devolucion <= tope:
                    estado, actualizado = "devuelto", devolucion
                    self.pag.append((metodo, pid, total, "reembolsado", ts(devolucion)))
        actualizado = min(actualizado, tope)
        canal = rng.choices(["web", "app"], weights=[55, 45])[0]
        self.ped.append((pid, cliente_id, ts(momento), estado, canal, ts(actualizado)))
        return pid

    def guardar(self):
        c = self.con
        c.executemany("INSERT INTO pedidos VALUES (?,?,?,?,?,?)", self.ped)
        c.executemany("INSERT INTO detalle_pedido VALUES (?,?,?,?,?)", self.det)
        filas = []
        for p in sorted(self.pag, key=lambda x: (x[4], x[1])):
            filas.append((self.sig_pago,) + p[1:2] + p[0:1] + p[2:])
            self.sig_pago += 1
        c.executemany("INSERT INTO pagos VALUES (?,?,?,?,?,?)", filas)
        self.ped, self.det, self.pag = [], [], []

def crear(carpeta, semilla, escala):
    rng = random.Random(semilla)
    ruta = carpeta / "tienda.db"
    ruta.unlink(missing_ok=True)
    con = sqlite3.connect(ruta)
    con.executescript(ESQUEMA)

    productos, n = [], 1
    for cat, (lo, hi) in CATEGORIAS.items():
        for k in range(200 // len(CATEGORIAS) + (2 if cat == "Hogar" else 0)):
            nombre = f"{ARTICULOS[cat][k % 6]} modelo {chr(65 + k // 6)}"
            precio = round(lo * (hi / lo) ** rng.random()) - 0.10
            productos.append((n, f"SKU-{n:05d}", nombre, cat, max(precio, 1.90)))
            n += 1
    con.executemany("INSERT INTO productos VALUES (?,?,?,?,?)", productos)

    n_clientes = 5000 * escala
    clientes, peso = [], {}
    for cid in range(1001, 1001 + n_clientes):
        nombre, apellido = rng.choice(NOMBRES), rng.choice(APELLIDOS)
        ciudad = rng.choices(CIUDADES, weights=PESO_CIUDAD)[0]
        alta = dt.date(2024, 1, 1) + dt.timedelta(days=int(rng.random() ** 0.8 * 1000))
        if cid == 1042:  # Renata Ortiz: la clienta que se sigue en el curso
            nombre, apellido, ciudad, alta = "Renata", "Ortiz", "Quito", dt.date(2025, 3, 14)
        email = f"{nombre.lower()}.{apellido.lower()}{cid}@ejemplo.com"
        email = email.translate(str.maketrans("áéíóúñ", "aeioun"))
        if cid != 1042 and rng.random() < 0.005:
            email = None  # datos sucios a propósito: correos vacíos...
        if cid != 1042 and rng.random() < 0.01:  # ...y ciudades mal escritas
            ciudad = rng.choice([ciudad.lower(), ciudad.upper(), ciudad + " "])
            ciudad = ciudad.translate(str.maketrans("áéíóú", "aeiou"))
        alta_ts = dt.datetime.combine(alta, dt.time(rng.randrange(8, 22), rng.randrange(60)))
        clientes.append((cid, f"{nombre} {apellido}", email, ciudad, alta.isoformat(), ts(alta_ts)))
        peso[cid] = 0.15 + rng.random() ** 2
    con.executemany("INSERT INTO clientes VALUES (?,?,?,?,?,?)", clientes)
    por_alta = sorted(clientes, key=lambda c: c[4])
    altas = [c[4] for c in por_alta]

    t = Tienda(con, rng)
    tope = dt.datetime.combine(FIN, dt.time(23, 59, 59))
    dia = INICIO
    while dia <= FIN:
        i = (dia - INICIO).days
        base = 150 * (1 + 0.0021 * i) * (1.25 if dia.weekday() >= 5 else 1.0)
        base *= 1.6 if PROMO[0] <= dia <= PROMO[1] else 1.0
        n_dia = max(1, round(base * escala * rng.uniform(0.85, 1.15)))
        elegibles = bisect.bisect_right(altas, dia.isoformat())
        momentos = sorted(hora_de_compra(rng, dia) for _ in range(n_dia))
        if dia == dt.date(2026, 10, 14):  # el pedido de Renata que se rastrea en el curso
            t.pedido(1042, dt.datetime(2026, 10, 14, 19, 32, 5), tope,
                     lineas=[(t.prod[16], 1), (t.prod[87], 2)])
        for momento in momentos:
            while True:
                cid = por_alta[rng.randrange(elegibles)][0]
                if rng.random() < peso[cid]:
                    break
            t.pedido(cid, momento, tope)
        dia += dt.timedelta(days=1)
    t.guardar()
    con.executemany("INSERT INTO _meta VALUES (?,?)", [("ultimo_dia", FIN.isoformat()),
                    ("semilla", str(semilla)), ("escala", str(escala))])
    con.commit()
    return con

def avanzar(carpeta):
    con = sqlite3.connect(carpeta / "tienda.db")
    meta = dict(con.execute("SELECT clave, valor FROM _meta"))
    dia = dt.date.fromisoformat(meta["ultimo_dia"]) + dt.timedelta(days=1)
    semilla, escala = int(meta["semilla"]), int(meta["escala"])
    rng = random.Random(semilla * 100000 + dia.toordinal())
    tope = dt.datetime.combine(dia, dt.time(23, 59, 59))
    primero = meta["ultimo_dia"] == FIN.isoformat()
    def momento():
        return hora_de_compra(rng, dia)

    # 1. Cambios de estado de pedidos anteriores (UPDATE: cambia actualizado_en)
    cambios = 0
    for pid, estado in con.execute("SELECT pedido_id, estado FROM pedidos WHERE estado IN "
                                   "('pagado','enviado') ORDER BY pedido_id").fetchall():
        nuevo = {"pagado": "enviado", "enviado": "entregado"}[estado]
        if rng.random() < (0.7 if estado == "pagado" else 0.5):
            con.execute("UPDATE pedidos SET estado=?, actualizado_en=? WHERE pedido_id=?",
                        (nuevo, ts(momento()), pid))
            cambios += 1
    entregados = con.execute("SELECT p.pedido_id, g.metodo, g.monto FROM pedidos p JOIN pagos g "
                             "ON g.pedido_id=p.pedido_id AND g.estado='aprobado' WHERE p.estado="
                             "'entregado' AND p.creado_en >= ? ORDER BY p.pedido_id",
                             ((dia - dt.timedelta(days=30)).isoformat(),)).fetchall()
    sig_pago = con.execute("SELECT MAX(pago_id) FROM pagos").fetchone()[0] + 1
    for pid, metodo, monto in rng.sample(entregados, min(2 * escala, len(entregados))):
        cuando = ts(momento())
        con.execute("UPDATE pedidos SET estado='devuelto', actualizado_en=? WHERE pedido_id=?",
                    (cuando, pid))
        con.execute("INSERT INTO pagos VALUES (?,?,?,?,?,?)",
                    (sig_pago, pid, metodo, monto, "reembolsado", cuando))
        sig_pago += 1
        cambios += 1

    # 2. Mudanzas de clientes (UPDATE en clientes); la primera vez se muda Renata
    ids = [r[0] for r in con.execute("SELECT cliente_id FROM clientes ORDER BY cliente_id")]
    mudanzas = rng.sample(ids, 3 * escala)
    if primero:
        mudanzas[0] = 1042
    for cid in mudanzas:
        actual = con.execute("SELECT ciudad FROM clientes WHERE cliente_id=?", (cid,)).fetchone()[0]
        ciudad = "Lima" if cid == 1042 and primero else rng.choice(
            [c for c in CIUDADES if c != actual.strip()])
        con.execute("UPDATE clientes SET ciudad=?, actualizado_en=? WHERE cliente_id=?",
                    (ciudad, ts(momento()), cid))

    # 3. Pedidos nuevos del día (INSERT)
    t = Tienda(con, rng)
    i = (dia - INICIO).days
    n_dia = max(1, round(150 * (1 + 0.0021 * i) * (1.25 if dia.weekday() >= 5 else 1.0)
                         * escala * rng.uniform(0.85, 1.15)))
    for m in sorted(momento() for _ in range(n_dia)):
        t.pedido(rng.choice(ids), m, tope)
    nuevos = len(t.ped)
    t.guardar()

    # 4. Se purgan carritos abandonados de hace más de 30 días (DELETE físico)
    viejos = [r[0] for r in con.execute(
        "SELECT pedido_id FROM pedidos WHERE estado='creado' AND creado_en < ? ORDER BY pedido_id",
        ((dia - dt.timedelta(days=30)).isoformat(),))][:2 * escala]
    for pid in viejos:
        for tabla in ("pagos", "detalle_pedido", "pedidos"):
            con.execute(f"DELETE FROM {tabla} WHERE pedido_id=?", (pid,))

    con.execute("UPDATE _meta SET valor=? WHERE clave='ultimo_dia'", (dia.isoformat(),))
    con.commit()
    print(f"Día {dia}: {nuevos} pedidos nuevos, {cambios} cambios de estado, "
          f"{len(mudanzas)} clientes mudados, {len(viejos)} pedidos borrados {viejos}")
    return con

def exportar_csv(con, carpeta):
    destino = carpeta / "csv"
    destino.mkdir(exist_ok=True)
    for tabla in ("clientes", "productos", "pedidos", "detalle_pedido", "pagos"):
        cur = con.execute(f"SELECT * FROM {tabla}")
        with open(destino / f"{tabla}.csv", "w", newline="", encoding="utf-8") as f:
            w = csv.writer(f)
            w.writerow([d[0] for d in cur.description])
            w.writerows(cur)
    print(f"CSV en {destino}")

def resumen(con):
    for tabla in ("clientes", "productos", "pedidos", "detalle_pedido", "pagos"):
        n = con.execute(f"SELECT COUNT(*) FROM {tabla}").fetchone()[0]
        print(f"  {tabla:<15}{n:>9,}".replace(",", "."))

if __name__ == "__main__":
    p = argparse.ArgumentParser(description="Datos sintéticos de Tienda Ejemplo")
    p.add_argument("--semilla", type=int, default=42)
    p.add_argument("--escala", type=int, default=1)
    p.add_argument("--carpeta", default=str(Path.home() / "datos-tienda"))
    p.add_argument("--avanzar", action="store_true", help="agrega el día siguiente")
    p.add_argument("--csv", action="store_true", help="exporta las tablas a csv/")
    a = p.parse_args()
    carpeta = Path(a.carpeta).expanduser()
    carpeta.mkdir(parents=True, exist_ok=True)
    if a.avanzar:
        con = avanzar(carpeta)
    else:
        con = crear(carpeta, a.semilla, a.escala)
        print(f"Base creada en {carpeta / 'tienda.db'} (semilla {a.semilla}, escala {a.escala})")
    resumen(con)
    if a.csv:
        exportar_csv(con, carpeta)
    con.close()
```

2. Guarda este otro como `cifra.py`. Calcula las ventas de octubre con cuatro definiciones y muestra el pedido de Renata en la base.

```
"""Rastrea la cifra del tablero: ventas netas de octubre de 2026 en Tienda Ejemplo."""
import sqlite3
from pathlib import Path

con = sqlite3.connect(Path.home() / "datos-tienda" / "tienda.db")
OCTUBRE = "p.creado_en >= '2026-10-01' AND p.creado_en < '2026-11-01'"

def ver(titulo, sql):
    valor = con.execute(sql).fetchone()[0]
    texto = f"{valor:,.2f}".replace(",", "_").replace(".", ",").replace("_", ".")
    print(f"{titulo:<52} US$ {texto:>12}")

ver("1. Todos los pagos de pedidos de octubre", f"""
    SELECT SUM(g.monto) FROM pagos g JOIN pedidos p ON p.pedido_id = g.pedido_id
    WHERE {OCTUBRE}""")
ver("2. Solo los pagos aprobados", f"""
    SELECT SUM(g.monto) FROM pagos g JOIN pedidos p ON p.pedido_id = g.pedido_id
    WHERE {OCTUBRE} AND g.estado = 'aprobado'""")
ver("3. Aprobados menos reembolsos", f"""
    SELECT SUM(CASE g.estado WHEN 'aprobado' THEN g.monto
                             WHEN 'reembolsado' THEN -g.monto ELSE 0 END)
    FROM pagos g JOIN pedidos p ON p.pedido_id = g.pedido_id WHERE {OCTUBRE}""")
ver("4. Líneas de pedidos pagados, enviados o entregados", f"""
    SELECT SUM(d.cantidad * d.precio_unitario)
    FROM pedidos p JOIN detalle_pedido d ON d.pedido_id = p.pedido_id
    WHERE {OCTUBRE} AND p.estado IN ('pagado', 'enviado', 'entregado')""")

print("\nEl pedido 59521, paso a paso:")
for fila in con.execute("""
        SELECT p.pedido_id, c.nombre, c.ciudad, p.creado_en, p.estado, pr.nombre,
               d.cantidad, d.precio_unitario
        FROM pedidos p JOIN clientes c ON c.cliente_id = p.cliente_id
        JOIN detalle_pedido d ON d.pedido_id = p.pedido_id
        JOIN productos pr ON pr.producto_id = d.producto_id
        WHERE p.pedido_id = 59521"""):
    print("  ", fila)
for fila in con.execute("SELECT * FROM pagos WHERE pedido_id = 59521"):
    print("  ", fila)
```

3. Crea la base y rastrea la cifra:

```
# Windows
python generar_tienda.py
python cifra.py

# macOS y Linux
python3 generar_tienda.py
python3 cifra.py
```

4. Anota las cuatro cifras. ¿Cuál es la de Martín y cuál la del tablero?
5. Vuelve a correr `generar_tienda.py` y `cifra.py` y compara. Después prueba `generar_tienda.py --semilla 7` y corre `cifra.py` otra vez. Para terminar, vuelve a la semilla del curso con `generar_tienda.py` sin opciones.

**Qué observar:** la base tiene 65.316 pedidos y pesa unos 16 MB. La primera cifra (US$ 860.953,19) es la de Martín: suma también los pagos rechazados y los reembolsos. La segunda (US$ 788.028,47) ya quita los rechazados, pero no las devoluciones. La tercera y la cuarta coinciden en US$ 782.785,77, la del tablero, aunque una sale de los pagos y la otra de las líneas de los pedidos: dos caminos a la misma definición. El pedido 59521 aparece con sus dos líneas y un pago aprobado tres minutos después del clic. Con la misma semilla todo se repite exacto; con la semilla 7 cambian las cifras, pero no las diferencias entre definiciones.

> **En la práctica.** **El acuerdo del comité.** Después de ver las cuatro cifras, Elena decidió que «ventas netas» es la cuarta definición y que su nombre en el tablero llevaría un enlace a esa definición escrita. Martín dejó de copiar exportaciones: desde el capítulo 04 su hoja se alimenta de la tabla de ventas de la plataforma. Y Diego pidió una sola cosa: que nadie más consultara la base de la tienda en horario de ventas. Ese pedido es el punto de partida del capítulo 02.

## La idea clave

Una cifra de un tablero es el último paso de un viaje: nace en una aplicación, se captura sin molestar al origen, se guarda para analizar, se transforma con una definición explícita y se consume, y algún día se archiva o se destruye. La plataforma de datos separa el mundo operacional del analítico y organiza ese viaje en piezas (fuentes, ingesta, almacenamiento, transformación y consumo) con una operación que las cuida a todas.

## Pruébate

### Pruébate

- **¿Por qué el tablero y la hoja de Martín daban cifras distintas si ninguno sumó mal?**
  Respuesta: Porque usaban definiciones distintas: Martín sumaba todos los pagos, incluidos los rechazados y los reembolsos; el tablero, solo los pedidos pagados, enviados o entregados. Una cifra sin definición escrita no se puede comparar.
- **Un cliente pide que borren sus datos y se eliminan de la base de la tienda, pero siguen en una copia del lago y en un archivo que se mandó a un proveedor. ¿Qué etapas del ciclo de vida se olvidaron?**
  Respuesta: Compartir y destruir: el dato salió de la empresa sin registro de a dónde, y la destrucción no alcanzó a las copias.
- **¿En qué pieza de la plataforma va una herramienta que copia los cambios de la base de la tienda hacia el lago? ¿Y una que corre los pasos en orden y reintenta si fallan?**
  Respuesta: La primera es ingesta; la segunda es orquestación, parte de la operación transversal.
- **¿Por qué no conviene que el tablero consulte directo la base de la tienda?**
  Respuesta: Porque es un sistema OLTP: sus consultas analíticas, que recorren millones de filas, competirían con los clientes que están comprando, y además la base guarda solo el estado actual, no la historia.
- **Renata se muda de Quito a Lima y en la base de la tienda se actualiza su fila. ¿Qué le pasa a un informe de ventas por ciudad de octubre que se calcula sobre esa base?**
  Respuesta: Sus compras de octubre pasan a contarse en Lima, aunque las hizo viviendo en Quito: la base OLTP no guarda la historia de los cambios.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué significan las propiedades ACID de una transacción y por qué una base OLTP las necesita?
   Pista: atomicidad, consistencia, aislamiento y durabilidad.
2. ¿Qué es un cubo OLAP y qué son las operaciones de «rebanar» y «profundizar» (*slice* y *drill-down*)?
3. ¿En qué se diferencian los enfoques de Inmon y de Kimball para construir un almacén de datos?
   Pista: busca «corporate information factory» y «bus matrix».
4. ¿Por qué SQLite guarda una columna declarada como `DECIMAL(10,2)` como número de punto flotante, y qué problemas trae sumar dinero en punto flotante?
   Pista: busca «type affinity» en la documentación de SQLite.
5. ¿Cómo funciona por dentro el generador de números pseudoaleatorios de Python y por qué una semilla basta para repetir una secuencia?
   Pista: busca «Mersenne Twister».

## Para saber más

### Para saber más

- [MapReduce: Simplified Data Processing on Large Clusters](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/) · el artículo de Dean y Ghemawat (2004), en inglés
- [Lakehouse: A New Generation of Open Platforms](https://www.cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf) · el artículo que bautizó el lakehouse (CIDR 2021), en inglés
- [Kimball Dimensional Modeling Techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/) · las técnicas de modelado dimensional del Kimball Group, en inglés
- [Covid: Test error should never have happened](https://www.bbc.com/news/uk-54422505) · BBC, 2020, sobre el límite de filas de Excel, en inglés
