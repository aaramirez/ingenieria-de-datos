# Ingeniería de datos

> Cómo viaja un dato desde la base de una aplicación hasta el tablero que lee la gerencia: ingesta, formatos, ETL y ELT, data warehouse, lakehouse, Spark, Kafka, orquestación, dbt, calidad y linaje, con laboratorios donde se ve cada pipeline funcionar.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/ingenieria-de-datos/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ingenieria-de-datos/temario.html.

## Parte 1 · De dónde vienen los datos

Quién hace qué con los datos, de dónde salen y en qué forma conviene guardarlos.

### 01. El ciclo de vida del dato: de su creación a su destrucción

El viaje de un dato, las piezas de una plataforma y los oficios que la sostienen.

- Una cifra del tablero, rastreada hasta su origen
- El ciclo de vida del dato: crear, capturar, guardar, procesar, usar, compartir, archivar y destruir
- El mapa del curso: cada capítulo en su etapa del ciclo
- Las piezas de una plataforma: fuentes, ingesta, almacenamiento, transformación, consumo
- Datos operacionales frente a datos analíticos: OLTP y OLAP
- Ingeniero, analista y científico de datos: quién hace qué
- Breve historia: del *data warehouse* de los noventa al *lakehouse*
- La tienda en línea: el ejemplo que se construye en todo el curso

**Laboratorios**

- El viaje de un dato: sigue un pedido desde el clic de compra hasta la barra del tablero
- Arma el mapa de una plataforma: arrastra cada herramienta del mercado a su lugar

**Lo que te llevas:** Separar el mundo operacional del analítico y pensar la plataforma como un flujo.

### 02. Fuentes e ingesta

Bases transaccionales, APIs, archivos y eventos: cómo traer los datos sin tumbar el origen.

- Las fuentes: bases transaccionales, APIs, archivos y eventos
- Carga completa frente a carga incremental: la marca de agua
- Leer de una API con los lineamientos de referencia: paginación por cursor, límites de uso y reintentos
- Cambio de datos capturado (CDC): leer el registro de la base en lugar de consultarla
- Debezium y los conectores del mercado
- Idempotencia: poder repetir una carga sin duplicar

**Laboratorios**

- Una ingesta incremental: mueve la marca de agua y mira qué filas viajan
- CDC en vivo: cambia una fila en la base y ve el evento que sale del registro

**Lo que te llevas:** Ingesta incremental e idempotente, y CDC en lugar de consultas repetidas al origen.

### 03. Formatos: CSV, JSON, Parquet y Avro

Guardar por filas o por columnas cambia el tamaño, la velocidad y lo que cuesta cada consulta.

- CSV y JSON: fáciles de leer, caros de consultar
- Por filas o por columnas: cómo se ordena el mismo dato en el disco
- Parquet: grupos de filas, estadísticas y compresión por columna
- Avro y los esquemas que evolucionan
- Compresión y codificación: diccionario y *run-length*
- Particionar los archivos por fecha y por clave

**Laboratorios**

- El mismo dataset en CSV y en Parquet: tamaño y tiempo de una consulta, medidos en la página
- Visualizador de un archivo Parquet: qué grupos de filas se saltan con un filtro

**Lo que te llevas:** Formatos por columnas y particiones para leer solo lo que la consulta necesita.

## Parte 2 · Mover y guardar

Los pipelines que transforman los datos y los lugares donde viven para el análisis: el almacén, el lago y el lakehouse.

### 04. ETL y ELT, por lotes o en streaming

Transformar antes o después de cargar, y procesar cada noche o en cuanto llega el dato.

- Extraer, transformar y cargar: el ETL clásico
- ELT: cargar primero y transformar dentro del almacén
- Por lotes frente a en streaming: latencia, costo y complejidad
- Pasos idempotentes y cargas que se pueden repetir
- Herramientas del mercado: de los ETL gráficos a los conectores administrados
- El primer pipeline de la tienda: de la base de pedidos a una tabla de ventas

**Laboratorios**

- Un pipeline armado con bloques: conecta extracción, transformaciones y carga, y mira los datos en cada paso
- ETL frente a ELT: dónde se hace el trabajo y cuánto tarda cada uno

**Lo que te llevas:** ETL y ELT, y pasos idempotentes que se pueden repetir sin miedo.

### 05. Data warehouse y modelado dimensional

Hechos y dimensiones, estrella y copo de nieve, y qué hacer cuando un cliente se muda.

- Para qué un almacén de datos: preguntas que cruzan toda la empresa
- Hechos y dimensiones: el método de Kimball
- Esquema en estrella y copo de nieve
- El grano de una tabla de hechos
- *Slowly changing dimensions*: tipos 1, 2 y 3
- Almacenes del mercado: BigQuery, Snowflake, Redshift y DuckDB para empezar

**Laboratorios**

- Construye la tabla de hechos de ventas: elige el grano y mira cómo cambian las respuestas
- Un cliente cambia de ciudad: la misma dimensión con SCD tipo 1 y tipo 2

**Lo que te llevas:** Modelado dimensional: estrella, grano explícito y *slowly changing dimensions*.

### 06. Data lake, lakehouse y arquitectura medallón

Guardar todo barato, no convertirlo en un pantano y sumar transacciones con Delta e Iceberg.

- El *data lake*: almacenamiento de objetos y esquema al leer
- Cómo un lago se vuelve pantano
- Formatos de tabla: Delta Lake, Apache Iceberg y Hudi
- Transacciones, versiones y viaje en el tiempo sobre archivos
- La arquitectura medallón: bronce, plata y oro
- El *lakehouse*: el almacén y el lago en una sola plataforma

**Laboratorios**

- Sube los datos de la tienda de bronce a plata y a oro, con lo que cambia en cada capa
- Viaje en el tiempo: consulta la tabla como estaba antes de una carga mala

**Lo que te llevas:** Arquitectura medallón y formatos de tabla con transacciones sobre el lago.

## Parte 3 · Procesar a escala

Cuando los datos no caben en una máquina o no pueden esperar a la noche: procesamiento distribuido y streaming.

### 07. Procesamiento distribuido: de MapReduce a Spark

Repartir el trabajo entre muchas máquinas, y por qué el *shuffle* es lo que cuesta.

- Cuándo una máquina no alcanza (y cuándo sí alcanza)
- MapReduce y Hadoop: la idea de Google (2004)
- Spark: DataFrames, evaluación perezosa y el plan de ejecución
- Particiones, *shuffle* y datos desbalanceados
- Uniones distribuidas: por difusión o por partición
- Alternativas de una sola máquina: DuckDB y Polars

**Laboratorios**

- Un trabajo de Spark repartido entre nodos, animado: mapa, *shuffle* y reducción
- Una clave desbalanceada: mira cómo un solo nodo retrasa a todos

**Lo que te llevas:** Dividir, procesar en paralelo y minimizar el *shuffle*.

### 08. Streaming: Kafka como plataforma de datos

Eventos que no paran, ventanas de tiempo y las arquitecturas Lambda y Kappa.

- El registro como estructura central: temas, particiones y desplazamientos
- Kafka como plataforma de datos (la mensajería entre servicios está en Backend y APIs)
- Tiempo del evento frente a tiempo de proceso, y los datos que llegan tarde
- Ventanas fijas, deslizantes y de sesión
- Garantías de entrega: al menos una vez y exactamente una vez
- Flink, Spark Structured Streaming y Kafka Streams
- Arquitecturas Lambda y Kappa

**Laboratorios**

- Conteo de pedidos por ventanas en vivo: cambia el tipo y el tamaño de la ventana
- Eventos que llegan tarde: mueve la marca de agua y mira qué se cuenta y qué se descarta

**Lo que te llevas:** Ventanas sobre el tiempo del evento, y las arquitecturas Lambda y Kappa.

## Parte 4 · Operar la plataforma

Una plataforma vale lo que valen sus datos: orquestarla, probarla, saber de dónde viene cada cifra y gobernarla.

### 09. Orquestación: Airflow y Dagster

Grafos de dependencias, horarios, reintentos y cómo reanudar un pipeline que falló a medias.

- De `cron` al orquestador: por qué hace falta
- El DAG: tareas y dependencias
- Airflow: operadores, horarios y *backfill*
- Dagster: activos de datos en lugar de tareas
- Reintentos, alertas y tiempos máximos
- Reanudar desde el paso que falló

**Laboratorios**

- Un DAG que falla y se reanuda: rompe una tarea y mira qué se vuelve a ejecutar
- *Backfill*: recalcula un mes de ventas y mira cómo se reparten las ejecuciones

**Lo que te llevas:** Pipelines como grafos de dependencias con reintentos y reanudación.

### 10. Transformación con dbt y pruebas de datos

Transformaciones en SQL versionadas como código, con pruebas que detienen un dato malo.

- dbt: modelos en SQL, referencias y el grafo que se arma solo
- Materializaciones: vistas, tablas e incrementales
- Pruebas de datos: únicos, no nulos, relaciones y valores aceptados
- Contratos de datos entre productores y consumidores
- Documentación generada y la capa semántica de métricas
- Transformaciones en Git, con revisión y CI (los fundamentos de CI/CD están en DevOps)

**Laboratorios**

- Pruebas de calidad que detienen un pipeline: mete un pedido duplicado y mira dónde se para
- El grafo de modelos de dbt de la tienda, con lo que se reconstruye al cambiar uno

**Lo que te llevas:** Transformaciones como código, probadas y versionadas.

### 11. Retención, archivo y borrado

El final del ciclo: cuánto se guarda cada dato, dónde se archiva y cómo se borra de verdad en una plataforma con copias y versiones.

- Políticas de retención por tipo de dato: operativo, analítico, de auditoría y personal
- Almacenamiento caliente, tibio y frío: el costo de guardar y el de consultar
- Archivar sin perder la consulta: particiones antiguas, formatos comprimidos y reglas de ciclo de vida
- Borrar a pedido del titular en un *lakehouse*: versiones, viaje en el tiempo y compactación
- Las copias que se olvidan: respaldos, entornos de prueba, extractos y modelos entrenados
- Probar que un borrado se cumplió: registro, verificación y auditoría
- Lo legal (plazos, derechos del titular y leyes) está en Protección de datos

**Laboratorios**

- Un cliente pide que lo borren: síguelo por la plataforma y mira en qué tablas, copias y modelos sigue apareciendo
- Calculadora de niveles de almacenamiento: mueve la regla de archivo y mira el costo mensual y el tiempo de consulta

**Lo que te llevas:** Cada dato con fecha de vencimiento, y un borrado que se puede demostrar.

### 12. Calidad, linaje y gobierno de datos

Saber si un dato es confiable, de dónde viene y quién responde por él; data mesh.

- Las dimensiones de la calidad: completitud, exactitud, frescura y consistencia
- Observabilidad de datos: volumen, esquema y distribución
- Linaje: de la columna del tablero a la columna de origen
- El catálogo de datos: qué hay, dónde está, quién es su dueño y qué tan sensible es
- Clasificar por sensibilidad: público, interno, confidencial y personal, y qué retención y acceso le toca a cada uno
- Gobierno: dueños, glosario y acceso (la protección de datos personales está en Protección de datos)
- Data mesh: dominios dueños de sus datos como producto

**Laboratorios**

- El grafo de linaje de una métrica: elige una cifra del tablero y recorre sus fuentes
- Una columna de origen cambia de tipo: mira qué tableros se rompen aguas abajo

**Lo que te llevas:** Linaje y dueños claros: cada dato con origen, responsable y pruebas.

### 13. Patrones de plataformas de datos

El catálogo de patrones del curso, cuándo usar cada uno y la plataforma completa de la tienda.

- ETL y ELT
- Arquitectura medallón: bronce, plata y oro
- Lambda y Kappa
- Modelado dimensional y *slowly changing dimensions*
- Cambio de datos capturado (CDC)
- Data mesh
- La plataforma de la tienda, de punta a punta

**Laboratorios**

- Elige un problema (latencia, volumen, equipos) y mira qué combinación de patrones se recomienda y por qué
- El recorrido completo de un pedido por la plataforma terminada

**Lo que te llevas:** Elegir la arquitectura por el problema, no por la herramienta de moda.

### 14. Prompts para generar pipelines de producción

Qué pedirle a un asistente de IA para que el pipeline que genera sea idempotente, probado y gobernado, y no un script que funciona una vez.

- La distancia entre un script de una vez y un pipeline en producción: lo que el asistente omite si no se pide
- El archivo de instrucciones de la plataforma: capas, convenciones de nombres, comandos y reglas que no se negocian (el método general está en Ingeniería de software)
- Prompt para una ingesta: carga incremental, idempotencia, reintentos y particiones
- Prompt para un modelo de dbt: pruebas de datos, documentación y contrato de columnas
- Prompt para la orquestación: dependencias, reprocesos (*backfill*), alertas y tiempos límite
- Prompt para el gobierno: clasificación de columnas, retención y linaje desde el primer día
- Revisar lo generado: la lista de criterios de producción y las pruebas que deben pasar

**Laboratorios**

- Corre dos veces el mismo pipeline: el generado con un prompt corto duplica los pedidos y el del prompt completo no
- Arma el prompt por piezas: activa cada criterio (incremental, pruebas, alertas, retención) y mira el código y las pruebas que se agregan

**Prácticas**

- Pide a un asistente la ingesta de pagos con el prompt del capítulo y córrela dos veces con datos repetidos. Qué observar: si el total cambia o se mantiene

**Lo que te llevas:** Un pipeline se puede correr dos veces sin dañar nada, y lo prueba.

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

---

# Transformación con dbt y pruebas de datos

*Las transformaciones son el lugar donde vive la definición de cada cifra, y merecen el mismo cuidado que el código de una aplicación. Este capítulo lleva el SQL de la tienda a dbt: modelos que se referencian entre sí, materializaciones, pruebas que detienen un dato malo antes de que llegue al tablero, contratos, documentación generada y cambios revisados en Git.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ingenieria-de-datos/10-transformacion-con-dbt.html.

Un miércoles, el tablero de Elena Vargas mostró que las ventas netas del 14 de octubre habían subido US$ 173,70 respecto de la víspera, cuando el día ya estaba cerrado. Nadie había vendido nada nuevo ese día. Natalia Herrera tardó una mañana en encontrar la causa: un reintento de la ingesta había traído dos veces el pedido 59521 de Renata, y la transformación lo sumó dos veces. El SQL estaba bien. Lo que no había era una prueba que dijera «un pedido aparece una sola vez».

A esas alturas, la plataforma tenía unas treinta consultas SQL: las del pipeline del capítulo 04, las tablas del modelo dimensional del capítulo 05, las capas del lakehouse del capítulo 06. Vivían en archivos sueltos, el orden en que se corrían estaba escrito a mano en el DAG del capítulo 09 y ninguna tenía pruebas. Martín Salas, que escribía la mitad de ellas, a veces cambiaba una sin saber qué otra se rompía. Este capítulo ordena todo eso con **dbt**.

## dbt: modelos en SQL, referencias y el grafo que se arma solo

**dbt** (*data build tool*, herramienta para construir datos) nació en 2016 en una consultora de analítica, hoy dbt Labs, con una idea: tratar las transformaciones en SQL como se trata el código de una aplicación, con archivos versionados, pruebas, documentación y revisión. Su núcleo, dbt Core, es de código abierto y se instala con `pip`; a noviembre de 2026 hay además un servicio administrado y un motor nuevo escrito en Rust, y la herramienta funciona con la mayoría de los almacenes del mercado (BigQuery, Snowflake, Redshift, Databricks, PostgreSQL, DuckDB) mediante **adaptadores** (*adapters*).

> **Imagínalo así.** Una receta de cocina profesional no dice «toma la salsa que está en el tercer frasco de la nevera»: dice «usa la salsa base de la página 12». Si alguien mejora la salsa base, todas las recetas que la nombran se benefician, y cualquiera puede saber qué platos cambian si la salsa cambia. dbt hace eso con las tablas: cada consulta nombra a las otras por su receta, no por dónde están guardadas.

En dbt, cada transformación es un **modelo** (*model*): un archivo `.sql` con un solo `SELECT`. dbt se encarga de convertirlo en una vista o una tabla en el almacén. Las piezas clave son dos funciones que se escriben entre llaves dobles, en el lenguaje de plantillas Jinja:

- `{{ source('tienda', 'pedidos') }}` apunta a una **fuente** (*source*), una tabla que dbt no construye: la copia cruda que trajo la ingesta.
- `{{ ref('stg_pedidos') }}` apunta a otro modelo del proyecto.

```
-- models/marts/fct_ventas.sql
select p.pedido_id, d.linea, p.cliente_id, p.creado_en,
       d.producto_id, d.cantidad * d.precio_unitario as venta
from {{ ref('stg_pedidos') }} p
join {{ ref('stg_detalle_pedido') }} d using (pedido_id)
where p.estado in ('pagado', 'enviado', 'entregado')
```

Esas referencias hacen dos cosas. Primero, dbt las reemplaza por el nombre real de la tabla en el entorno donde corre: la misma consulta escribe en el esquema de desarrollo de Martín o en el de producción, sin cambiar una línea. Segundo, y más importante, dbt lee todos los `ref()` del proyecto y arma solo el **grafo de dependencias**: sabe que `fct_ventas` necesita a `stg_pedidos` y a `stg_detalle_pedido`, y los construye en ese orden. Nadie escribe el DAG a mano.

Los proyectos suelen organizarse en capas, como las de la arquitectura medallón del capítulo 06:

- **Staging** (`stg_`): un modelo por tabla de origen, que solo renombra, cambia tipos y limpia (por ejemplo, quita los espacios de `Quito `). Sin uniones.
- **Intermedios** (`int_`): pasos de preparación que no se exponen.
- **Marts** (`fct_` y `dim_`): los hechos y dimensiones del modelo dimensional, listos para el consumo. Por eso la `fact_ventas` del capítulo 05 se llama aquí `fct_ventas`, y `dim_cliente`, `dim_clientes`.

*Diagrama: **Qué hace `dbt build`.** A la izquierda, lo que escribes: modelos SQL con `source()` y `ref()`, y un archivo YAML con las pruebas. En el centro, en morado, lo que hace dbt: lee el proyecto, arma el grafo a partir de las referencias y compila cada modelo a SQL puro con los nombres reales de las tablas. A la derecha, lo que corre en el almacén, en orden: cada modelo (azul) y enseguida sus pruebas (verde si pasan); cuando una falla (rojo), el modelo que depende de él queda omitido (punteado). La franja de abajo recuerda que dbt no mueve datos: le pide al almacén que ejecute.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/10-transformacion-con-dbt.html#10-diagrama-1))

## Materializaciones: vistas, tablas e incrementales

Un modelo es un `SELECT`; la **materialización** (*materialization*) decide qué queda guardado en el almacén. Se configura por modelo o por carpeta, y cambiarla no cambia el SQL.

- **Vista** (`view`): se guarda solo la consulta. Construirla es instantáneo, pero cada vez que alguien la lee se recalcula. Buena para staging, que es liviano.
- **Tabla** (`table`): se guarda el resultado completo, que se recalcula entero en cada corrida. Leerla es rápido. Buena para marts y dimensiones de tamaño razonable.
- **Incremental** (`incremental`): una tabla que en cada corrida solo procesa las filas nuevas o cambiadas y las agrega o fusiona con las que ya estaban. Buena para hechos grandes.
- **Efímera** (`ephemeral`): no se guarda nada; dbt la incrusta como una subconsulta en los modelos que la usan.

Un modelo incremental tiene que decir qué es «nuevo». Para la tienda, lo natural es la columna `actualizado_en`, la misma de la marca de agua del capítulo 02:

```
{{ config(materialized='incremental', unique_key=['pedido_id', 'linea']) }}

select p.pedido_id, d.linea, p.creado_en, p.actualizado_en,
       d.cantidad * d.precio_unitario as venta
from {{ ref('stg_pedidos') }} p
join {{ ref('stg_detalle_pedido') }} d using (pedido_id)
where p.estado in ('pagado', 'enviado', 'entregado')
{% if is_incremental() %}
  and p.actualizado_en > (select max(actualizado_en) from {{ this }})
{% endif %}
```

La primera vez, `is_incremental()` es falso y se construye todo. Las siguientes, solo entran los pedidos actualizados después del último que ya está en la tabla (`{{ this }}`), y `unique_key` hace que una línea que ya existía se reemplace en lugar de duplicarse: es el `MERGE` idempotente del capítulo 04, escrito una vez. El precio es la lógica de «qué es nuevo», que puede fallar en casos borde (un pedido que deja de estar pagado, por ejemplo, no se borra solo). Por eso los modelos incrementales se reconstruyen completos de vez en cuando con `dbt build --full-refresh`.

*Diagrama: **Las cuatro materializaciones.** Cada columna es una forma de guardar la misma consulta: vista (morado, solo la consulta), tabla e incremental (azul, guardan datos) y efímera (punteada, no guarda nada). Las filas comparan qué se guarda, cuánto cuesta cada corrida, cuánto cuesta cada consulta, el riesgo y en qué capa conviene; en verde lo barato y en rojo lo caro. Abajo, la elección para Tienda Ejemplo.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/10-transformacion-con-dbt.html#10-diagrama-2))

## Pruebas de datos: únicos, no nulos, relaciones y valores aceptados

Una **prueba de datos** (*data test*) es una consulta que busca filas que no deberían existir. Si encuentra alguna, la prueba falla. En dbt se declaran en archivos YAML, junto a los modelos, y vienen cuatro pruebas genéricas listas para usar:

- `unique`: la columna no tiene valores repetidos (un `pedido_id` aparece una vez).
- `not_null`: la columna no tiene vacíos.
- `accepted_values`: la columna solo tiene los valores de una lista (`estado` en `creado`, `pagado`, `enviado`, `entregado`, `cancelado`, `devuelto`).
- `relationships`: cada valor existe en otra tabla (cada `pagos.pedido_id` está en `stg_pedidos`), la integridad referencial que el almacén no siempre impone.

> **Imagínalo así.** Es el control de calidad de una fábrica de botellas: antes de que la caja salga del depósito, alguien revisa que ninguna botella esté rota, que todas tengan tapa y que la etiqueta sea de este producto. Si una caja falla, no se despacha, y las cajas que dependían de ella para armar un pedido tampoco.

Además de las genéricas, se pueden escribir **pruebas singulares** (*singular tests*): un archivo SQL en la carpeta `tests/` que devuelve las filas problemáticas. Por ejemplo, «ninguna línea de pedido aparece dos veces en `fct_ventas`». Y desde la versión 1.8, dbt tiene **pruebas unitarias** (*unit tests*) que prueban la lógica de un modelo con unas pocas filas inventadas, como las pruebas de cualquier programa.

Cada prueba tiene una **severidad** (*severity*): `error`, que detiene lo que depende del modelo, o `warn`, que solo avisa. La base de la tienda tiene 26 clientes sin email: una prueba `not_null` sobre el email con severidad `error` frenaría las ventas, que no usan el email. Ese caso merece un aviso y un ticket para el equipo de Diego, no un tablero detenido.

Lo que hace que las pruebas sirvan es `dbt build`: construye cada modelo y corre sus pruebas apenas termina, antes de seguir con los que dependen de él. Si una prueba con severidad `error` falla, todo lo que está aguas abajo se **omite** (*skip*). El tablero no se actualiza y conserva la cifra de ayer, atrasada pero correcta, que es mejor que una cifra nueva y equivocada.

> **Laboratorio interactivo: Pruebas que detienen un pipeline**
>
> Mete un problema en los datos de origen (el pedido 59521 duplicado, un estado nuevo que nadie avisó o un pago de un pedido que no existe) y pulsa «Correr». Con `dbt build`, mira qué prueba falla, qué modelos quedan omitidos y qué cifra muestra el tablero. Después corre lo mismo con `dbt run`, sin pruebas, y cambia la severidad de la prueba del email.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/10-transformacion-con-dbt.html#10-lab-1

dbt no es la única herramienta de pruebas de datos. **Great Expectations** y **Soda** son ejemplos del mercado que se usan también fuera de dbt, por ejemplo para revisar los archivos que llegan a bronce antes de cualquier transformación, con reglas de distribución y volumen más ricas. La observabilidad de datos a escala de toda la plataforma es el tema del capítulo 12.

### Práctica (en la terminal): Un proyecto dbt para la tienda, con pruebas que se detienen

Vas a crear un proyecto dbt con cuatro modelos de staging, `fct_ventas` y `ventas_mensuales`, sobre tu `tienda.db`, con doce pruebas, y a romperlo con un pedido duplicado. Usa la carpeta `datos-tienda` con su entorno virtual activado. Instala el adaptador de DuckDB para dbt (trae dbt Core) y crea las carpetas del proyecto:

```
# Windows
pip install dbt-duckdb
mkdir tienda_dbt\models\staging
mkdir tienda_dbt\models\marts
mkdir tienda_dbt\tests
cd tienda_dbt

# macOS y Linux
pip install dbt-duckdb
mkdir -p tienda_dbt/models/staging tienda_dbt/models/marts tienda_dbt/tests
cd tienda_dbt
```

Crea estos archivos dentro de `tienda_dbt`, cada uno con su nombre. Primero la configuración del proyecto, `dbt_project.yml`:

```
name: tienda
version: "1.0.0"
profile: tienda
models:
  tienda:
    staging:
      +materialized: view
    marts:
      +materialized: table
```

La conexión, `profiles.yml`: dbt escribe en `analitica.duckdb` y lee la base de la tienda en modo de solo lectura.

```
tienda:
  target: dev
  outputs:
    dev:
      type: duckdb
      path: analitica.duckdb
      attach:
        - path: ../tienda.db
          type: sqlite
          alias: tienda
          read_only: true
```

Las fuentes, `models/staging/fuentes.yml`:

```
sources:
  - name: tienda
    schema: main
    database: tienda
    tables:
      - name: clientes
      - name: pedidos
      - name: detalle_pedido
      - name: pagos
```

Los cuatro modelos de staging. `models/staging/stg_pedidos.sql` trae un interruptor para simular que la ingesta duplicó el pedido 59521:

```
select pedido_id, cliente_id, cast(creado_en as timestamp) as creado_en, estado, canal
from {{ source('tienda', 'pedidos') }}
{% if var('romper', false) %}
union all  -- simula que la ingesta trajo dos veces el pedido 59521
select pedido_id, cliente_id, cast(creado_en as timestamp), estado, canal
from {{ source('tienda', 'pedidos') }} where pedido_id = 59521
{% endif %}
```

`models/staging/stg_detalle_pedido.sql`:

```
select pedido_id, linea, producto_id, cantidad, cast(precio_unitario as decimal(10, 2)) as precio_unitario
from {{ source('tienda', 'detalle_pedido') }}
```

`models/staging/stg_clientes.sql`:

```
select cliente_id, nombre, email, trim(ciudad) as ciudad
from {{ source('tienda', 'clientes') }}
```

`models/staging/stg_pagos.sql`:

```
select pago_id, pedido_id, metodo, cast(monto as decimal(10, 2)) as monto, estado
from {{ source('tienda', 'pagos') }}
```

Las pruebas de staging, `models/staging/staging.yml`:

```
models:
  - name: stg_pedidos
    columns:
      - name: pedido_id
        data_tests: [unique, not_null]
      - name: estado
        data_tests:
          - accepted_values:
              arguments:
                values: [creado, pagado, enviado, entregado, cancelado, devuelto]
  - name: stg_clientes
    columns:
      - name: cliente_id
        data_tests: [unique, not_null]
      - name: email
        data_tests:
          - not_null:
              config:
                severity: warn
  - name: stg_pagos
    columns:
      - name: pago_id
        data_tests: [unique]
      - name: pedido_id
        data_tests:
          - relationships:
              arguments:
                to: ref('stg_pedidos')
                field: pedido_id
```

Los dos marts. `models/marts/fct_ventas.sql`:

```
select p.pedido_id, d.linea, p.cliente_id, p.creado_en,
       d.producto_id, d.cantidad * d.precio_unitario as venta
from {{ ref('stg_pedidos') }} p
join {{ ref('stg_detalle_pedido') }} d using (pedido_id)
where p.estado in ('pagado', 'enviado', 'entregado')
```

`models/marts/ventas_mensuales.sql`:

```
select strftime(creado_en, '%Y-%m') as mes, sum(venta) as ventas_netas,
       count(distinct pedido_id) as pedidos
from {{ ref('fct_ventas') }}
group by 1
```

Su documentación y pruebas, `models/marts/marts.yml`:

```
models:
  - name: fct_ventas
    description: "Una fila por línea vendida: pedidos pagados, enviados o entregados."
    columns:
      - name: venta
        description: "cantidad × precio_unitario, en US$"
        data_tests: [not_null]
  - name: ventas_mensuales
    description: "La cifra del tablero: ventas netas por mes."
    columns:
      - name: mes
        data_tests: [unique, not_null]
```

Y una prueba singular, `tests/fct_ventas_una_fila_por_linea.sql`:

```
-- Falla si una línea de pedido aparece más de una vez en fct_ventas
select pedido_id, linea, count(*) as veces
from {{ ref('fct_ventas') }}
group by pedido_id, linea
having count(*) > 1
```

Construye y prueba todo, mira la cifra de octubre y después rompe el pedido 59521:

```
dbt build --profiles-dir .
dbt show --profiles-dir . --inline "select * from {{ ref('ventas_mensuales') }} where mes = '2026-10'"
dbt build --profiles-dir . --vars "{romper: true}"
```

1. En el primer `dbt build`, cuenta los modelos y pruebas y busca el aviso amarillo.
2. Compara la cifra de `dbt show` con la del tablero del capítulo 01.
3. En el segundo `dbt build`, busca la prueba que falla (`FAIL`) y las líneas `SKIP`.

**Qué observar:** el primer `build` corre 6 modelos y 12 pruebas en el orden del grafo, sin que hayas escrito ese orden: termina con 17 aprobadas y 1 aviso, los 26 clientes sin email, que no detiene nada porque su severidad es `warn`. `dbt show` muestra octubre con 782,785.77 (dbt usa el formato de números en inglés: es US$ 782.785,77) y 8.376 pedidos. Con `romper`, falla `unique_stg_pedidos_pedido_id` con una fila, y `fct_ventas`, `ventas_mensuales` y sus pruebas quedan en `SKIP`: el pedido duplicado no llega a las ventas. Como `ventas_mensuales` no se reconstruyó, sigue con la cifra correcta de la corrida anterior. Antes de terminar, vuelve a correr `dbt build --profiles-dir .` sin `romper`.

## Contratos de datos entre productores y consumidores

Las pruebas atrapan un problema después de que ocurrió. Muchos problemas se pueden evitar antes, poniéndose de acuerdo. Un **contrato de datos** (*data contract*) es un acuerdo explícito entre quien produce un conjunto de datos y quienes lo consumen: qué columnas tiene, con qué tipos, qué significan, qué garantías de calidad y frescura ofrece, quién es su dueño y cómo se avisan los cambios.

> **Imagínalo así.** Un enchufe es un contrato: la forma, el voltaje y la frecuencia están fijados por una norma. El fabricante de la lámpara y el de la central eléctrica nunca se conocieron, y aun así la lámpara funciona. Si alguien quiere cambiar el voltaje, no lo hace un martes en silencio: lo anuncia con años de anticipación y durante un tiempo conviven los dos.

En Tienda Ejemplo hay dos fronteras donde un contrato ayuda:

- **Entre Diego y la plataforma.** Si la app empieza a guardar el estado `en_ruta`, o renombra `canal` a `origen`, la ingesta y todos los modelos se rompen o, peor, siguen corriendo con datos incompletos. Un contrato sobre los eventos que publica la app (o sobre las tablas que la ingesta copia) convierte ese cambio en una conversación previa, verificada en la integración continua del propio equipo de Diego.
- **Entre la plataforma y sus consumidores.** El tablero de Elena, las consultas de Martín y el modelo de Irene dependen de `fct_ventas`. Su contrato dice qué columnas y tipos tiene, y que no cambiarán sin una versión nueva.

dbt implementa la segunda frontera con los **contratos de modelo** (*model contracts*): en el YAML del modelo se declara `contract: {enforced: true}` y cada columna con su `data_type`, y dbt se niega a construir el modelo si el `SELECT` no produce exactamente esas columnas con esos tipos. Para cambios que rompen, los modelos pueden tener **versiones** (`v1`, `v2`) que conviven un tiempo, mientras los consumidores migran. Para la primera frontera hay especificaciones abiertas, como el estándar de contratos de datos de la fundación Bitol (ODCS), y registros de esquemas como el del capítulo 08.

## Documentación generada y la capa semántica de métricas

Cada modelo, columna y prueba del proyecto puede llevar una descripción en el YAML. Con `dbt docs generate`, dbt arma un sitio web con todo el proyecto: cada modelo con su SQL, sus columnas, sus pruebas, los tipos reales leídos del almacén y un grafo interactivo de **linaje** (*lineage*) que muestra de qué fuentes sale cada tabla y qué depende de ella. Como se genera del mismo código que corre, no se desactualiza como una página de un wiki. El linaje de toda la plataforma, más allá de dbt, es el tema del capítulo 12.

El último paso resuelve el problema del capítulo 01: dos personas que calculan «ventas netas» de forma distinta. Una **capa semántica** (*semantic layer*) define cada métrica una sola vez, en código: qué medida suma, sobre qué modelo, con qué filtros y por qué dimensiones se puede abrir. En dbt se hace con MetricFlow: se declara `ventas_netas` como la suma de `venta` en `fct_ventas`, y el tablero, la hoja de cálculo de Martín y una pregunta en lenguaje natural a un asistente consultan la métrica por su nombre, sin reescribir el SQL. Otras herramientas del mercado tienen capas semánticas propias, como LookML en Looker o el modelo semántico de Power BI.

Además, un proyecto dbt puede declarar **exposiciones** (*exposures*): los tableros, informes y modelos de aprendizaje automático que consumen sus tablas, con su dueño. Así el grafo llega hasta el tablero de Elena, y cualquiera puede ver qué consumidores toca un cambio.

## Transformaciones en Git, con revisión y CI

Con los modelos en archivos, el proyecto dbt vive en un repositorio de Git, y cada cambio sigue el camino de cualquier código: una rama, una **solicitud de cambio** (*pull request*) con revisión de otra persona y una **integración continua** (*continuous integration*, CI) que corre automáticamente las pruebas antes de aceptar el cambio. Los fundamentos de Git y de CI/CD están en [DevOps](https://aaramirez.github.io/devops/temario.html); aquí interesa lo propio de los datos.

Correr todo el proyecto en cada cambio sería lento y caro cuando hay cientos de modelos. dbt permite seleccionar: `stg_pedidos+` es el modelo y todo lo que depende de él; `+fct_ventas`, el modelo y todo lo que necesita. Y con `state:modified+`, comparando el proyecto con el estado de producción (`--state`), dbt elige solo los modelos que cambiaron en la rama y sus descendientes. La CI los construye en un esquema temporal, con datos reales o una muestra, corre sus pruebas y verifica los contratos; con `--defer`, los modelos que no cambiaron se leen directamente de producción en lugar de reconstruirse.

*Diagrama: **Un cambio en un modelo, de la rama a producción.** Participantes arriba: Martín (quien cambia), el repositorio, la integración continua (morado), Natalia (quien revisa) y producción (azul). ① y ② Martín sube su rama y abre la solicitud de cambio. ③ La CI construye solo lo modificado y lo que depende de ello, en un esquema temporal. ④ Publica el resultado: pruebas, contratos y una comparación de datos; si algo falla, la solicitud no se puede fusionar. ⑤ y ⑥ Natalia revisa el SQL y el resultado, y aprueba. ⑦ La siguiente corrida del orquestador construye en producción.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/10-transformacion-con-dbt.html#10-diagrama-3))

> **Laboratorio interactivo: El grafo de modelos de dbt de la tienda**
>
> Pulsa el modelo que cambiaste en tu rama y elige el selector: lo que depende de él (`modelo+`), de lo que depende (`+modelo`), solo el modelo o todo el proyecto. Mira qué se reconstruye, cuántas pruebas corren, cuánto tarda y el comando de dbt. Cambia `fct_ventas` de `table` a `incremental` y compara.
>
> Pulsa (o elige con Tab y Enter) el modelo que cambiaste en tu rama. Las fuentes y el tablero no se construyen con dbt: aparecen para ver de dónde viene y a dónde va cada modelo.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/10-transformacion-con-dbt.html#10-lab-2

### Práctica (en la terminal): Qué reconstruye un cambio, y la documentación generada

Vas a usar el proyecto de la práctica anterior para ver qué selecciona dbt cuando cambia un modelo y para generar la documentación. Sigue dentro de `tienda_dbt`, con el entorno activado. Primero guarda una copia del estado actual, como si fuera producción:

```
# Windows
dbt parse --profiles-dir .
Copy-Item -Recurse target estado-prod

# macOS y Linux
dbt parse --profiles-dir .
cp -r target estado-prod
```

1. Abre `models/staging/stg_pedidos.sql` en un editor y agrega al final una línea de comentario, por ejemplo `-- revisado por Martín`. Guárdalo.
2. Pregunta a dbt qué cambió y qué depende de ello, y compáralo con el selector de un modelo y sus descendientes:

```
dbt ls --profiles-dir . --select state:modified+ --state estado-prod --resource-type model
dbt ls --profiles-dir . --select stg_pedidos+
dbt docs generate --profiles-dir .
dbt docs serve --profiles-dir . --port 8080
```

3. El último comando abre la documentación en el navegador (o entra a `http://localhost:8080`). Busca `fct_ventas`, lee su descripción y abre el grafo de linaje con el botón de la esquina inferior derecha. Al terminar, detén el servidor con Ctrl+C.

**Qué observar:** el primer `dbt ls` encuentra solo tres modelos: `stg_pedidos`, que cambiaste, y `fct_ventas` y `ventas_mensuales`, que dependen de él; los otros tres modelos no se tocarían en la CI. El segundo, sin filtrar por tipo, agrega las pruebas de esos modelos: lo que correría `dbt build` con ese selector. En la documentación, cada modelo tiene su SQL compilado, sus columnas con tipos leídos de DuckDB y sus pruebas, y el grafo muestra el camino de las fuentes de la tienda hasta `ventas_mensuales`, sin que nadie lo haya dibujado. Puedes dejar el comentario en `stg_pedidos.sql`: no cambia el resultado.

> **Un caso real.** **La columna que cambió de unidad.** En una empresa de comercio en línea, el equipo de la aplicación cambió el campo de monto de los pagos de dólares a centavos, para evitar problemas de redondeo, y lo anunció en el canal de su propio equipo. La ingesta siguió copiando sin errores, todas las transformaciones corrieron, y durante dos días el tablero de ingresos mostró cifras cien veces más altas, hasta que alguien de finanzas preguntó. No había nada roto en el código: faltaba un acuerdo y una prueba. El equipo de datos agregó una prueba de rango sobre el monto (entre 0 y un máximo razonable, con severidad `error`) y una prueba que compara las ventas con los pagos aprobados menos los reembolsados, como la del capítulo 04; el equipo de la aplicación agregó a su CI una verificación del contrato de sus eventos, que hoy exige una versión nueva para cualquier cambio de tipo o unidad.

> **En la práctica.** **La plataforma, como código.** Natalia y Martín pasaron las treinta consultas sueltas a un proyecto dbt con tres capas, doce modelos y cuarenta pruebas. Las tablas `stg_` son vistas, las dimensiones son tablas y `fct_ventas` es incremental por `actualizado_en`, con una reconstrucción completa los domingos. En el DAG de Airflow del capítulo 09, las tareas de transformación se reemplazaron por una sola: `dbt build`. Cada cambio de Martín pasa por una solicitud de cambio que Natalia revisa, con la CI corriendo `state:modified+`. Y la definición de ventas netas que Elena aprobó en el capítulo 01 quedó escrita una sola vez, como métrica, con su descripción en la documentación generada. El pedido duplicado del miércoles volvió a aparecer dos semanas después, por otro reintento de la ingesta. Esta vez se detuvo en `unique_stg_pedidos_pedido_id`, el tablero conservó la cifra de la víspera y Natalia recibió la alerta antes de que Elena abriera el tablero.

## La idea clave

Las transformaciones son código: modelos SQL en Git que se referencian entre sí con `ref()`, de donde dbt saca solo el grafo y el orden. La materialización decide qué se guarda (vista, tabla, incremental), sin cambiar el SQL. Las pruebas de datos (únicos, no nulos, valores aceptados, relaciones) corren apenas se construye cada modelo y detienen lo que está aguas abajo, de modo que un dato malo deja el tablero atrasado y no equivocado. Los contratos convierten los cambios que rompen en acuerdos previos, la documentación y el linaje se generan del mismo código, una capa semántica define cada métrica una sola vez y cada cambio pasa por revisión y por una CI que construye solo lo que cambió.

## Pruébate

### Pruébate

- **¿Qué gana un modelo al escribir `{{ ref('stg_pedidos') }}` en lugar del nombre de la tabla?**
  Respuesta: Que dbt sabe que depende de `stg_pedidos` y arma solo el grafo y el orden de construcción, y que la misma consulta apunta a la tabla correcta en desarrollo o en producción.
- **¿Por qué no conviene materializar como vista un modelo grande que el tablero consulta cien veces al día?**
  Respuesta: Porque una vista recalcula la consulta cada vez que alguien la lee: cien veces al día. Como tabla o incremental, se calcula una vez por corrida y las consultas leen el resultado.
- **Con `dbt build`, la prueba `unique` de `stg_pedidos` falla. ¿Qué pasa con `fct_ventas` y con el tablero?**
  Respuesta: `fct_ventas` y todo lo que depende de ella se omiten; el tablero conserva la cifra de la corrida anterior, atrasada pero sin el duplicado.
- **¿Por qué la prueba `not_null` sobre el email de los clientes tiene severidad `warn` y no `error`?**
  Respuesta: Porque hay 26 clientes sin email y las ventas no usan esa columna: un error detendría modelos que están bien. El problema se avisa y se corrige en el origen sin frenar el tablero.
- **¿Qué diferencia hay entre una prueba de datos y un contrato de modelo?**
  Respuesta: La prueba revisa los valores después de construir (repetidos, vacíos, valores fuera de la lista). El contrato fija de antemano las columnas y sus tipos, y dbt se niega a construir el modelo si el `SELECT` no los produce.
- **¿Qué selecciona `state:modified+` en la integración continua y por qué conviene?**
  Respuesta: Los modelos que cambiaron en la rama respecto de producción y todo lo que depende de ellos. Prueba lo que el cambio puede romper sin reconstruir el proyecto entero.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es Jinja y qué otras cosas, además de `ref()` y `source()`, se pueden hacer con macros en dbt?
   Pista: busca «dbt Jinja macros».
2. ¿Qué son las instantáneas (*snapshots*) de dbt y cómo implementan una dimensión de cambio lento de tipo 2?
   Pista: busca «dbt snapshots SCD type 2».
3. ¿Qué estrategias incrementales ofrecen los adaptadores de dbt (`append`, `merge`, `delete+insert`, `microbatch`) y en qué se diferencian?
4. ¿Qué es el paquete `dbt-utils` y qué pruebas genéricas agrega a las cuatro de serie?
5. ¿Cómo compara una herramienta de diferencias de datos (*data diff*) dos versiones de una tabla con millones de filas sin traerlas completas?
   Pista: busca «data-diff checksum bisection».

## Para saber más

### Para saber más

- [dbt: documentación de pruebas de datos](https://docs.getdbt.com/docs/build/data-tests) · documentación oficial, en inglés
- [dbt: materializaciones](https://docs.getdbt.com/docs/build/materializations) · documentación oficial, en inglés
- [dbt: contratos de modelo](https://docs.getdbt.com/docs/mesh/govern/model-contracts) · documentación oficial, en inglés
- [dbt-duckdb](https://github.com/duckdb/dbt-duckdb) · el adaptador de DuckDB para dbt, en inglés

---

# Retención, archivo y borrado

*Una plataforma de datos sabe guardar; lo difícil es dejar de guardar. Este capítulo cierra el ciclo de vida del dato: cuánto vive cada tipo de dato, cómo se archiva sin perder la consulta y cómo se borra de verdad a una clienta en un lakehouse lleno de copias, versiones y respaldos, con evidencia de que se hizo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ingenieria-de-datos/11-retencion-archivo-y-borrado.html.

El lunes por la mañana, Elena Vargas le reenvió a Natalia Herrera un correo de atención al cliente. Lo escribía Renata Ortiz, clienta 1042, la de Quito que se mudó a Lima el 1 de noviembre: «Les pido que borren mis datos personales de sus sistemas». El área legal ya había revisado el caso y respondió en una línea: corresponde, y hay un plazo para cumplirlo.

Diego Paz borró la fila de `clientes` en la base de la tienda esa misma tarde y escribió «listo» en el canal del equipo. Natalia no estaba tan segura. En los capítulos anteriores la plataforma había copiado esa fila a la zona de aterrizaje, a la tabla de plata, a la dimensión de clientes con sus dos versiones (Quito y Lima), a un extracto que Martín bajó en agosto y a un entorno de pruebas. Y el lakehouse guarda versiones viejas a propósito, para el viaje en el tiempo del capítulo 6. «¿Dónde está Renata?», se preguntó. La respuesta honesta era: en muchos lugares, y no todos anotados.

Este capítulo trata del final del ciclo de vida del dato que abrió el curso: **archivar** y **destruir**. No es la parte vistosa de una plataforma, pero es la que decide cuánto cuesta y si la empresa puede cumplir lo que promete.

## Políticas de retención por tipo de dato

> **Imagínalo así.** En una cocina bien llevada, cada recipiente de la nevera tiene una etiqueta con la fecha. La leche dura una semana; las conservas, años; las sobras de ayer, dos días. Nadie decide en el momento si algo se tira: la etiqueta ya lo dijo cuando entró. Y hay cosas que no se tiran aunque estén viejas, como la factura de la nevera, que se guarda por la garantía.

Una **política de retención** (*retention policy*) dice cuánto tiempo se guarda cada dato, dónde vive en cada etapa y qué le pasa cuando vence: se borra, se agrega, se anonimiza o se archiva. Lo importante es la palabra «cada»: no hay un plazo para toda la plataforma, sino uno por tipo de dato. En Tienda Ejemplo, Natalia los agrupó en cuatro:

- **Operativo** (*operational*): lo que la tienda necesita para funcionar hoy. Los pedidos en curso, los carritos. Los carritos abandonados (pedidos en estado `creado`) ya tienen su regla: la base los borra a los 30 días, y por eso el capítulo 2 vio desaparecer los pedidos 3 y 32.
- **Analítico** (*analytical*): el detalle de ventas que alimenta el tablero de Elena. Sirve mientras alguien lo consulta, y con los años basta con los totales.
- **De auditoría** (*audit*): pagos, reembolsos y el registro de quién leyó qué. Se guarda más tiempo y, sobre todo, no se modifica: su valor está en que nadie lo pudo tocar.
- **Personal** (*personal data*): nombre, correo y ciudad de cada cliente. Vive mientras haya una razón para tenerlo, y su titular puede pedir que se borre antes.

*Diagrama: **Cuánto vive cada tipo de dato.** Cada fila es un tipo de dato con una barra sobre una escala de tiempo que no es lineal: los primeros 30 días ocupan casi lo mismo que un año, para que se vean los plazos cortos. El color dice dónde vive (ámbar, la base de la tienda; azul, la plataforma; punteado, el archivo inmutable; cálido, los datos personales). Lee el final de cada barra: lo que pasa al vencer. La línea punteada de abajo es la excepción que obliga a diseñar el borrado: si la titular lo pide, el plazo se mide en días.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/11-retencion-archivo-y-borrado.html#11-diagrama-1))

Los plazos de la figura son de ejemplo. Los reales dependen de la ley de cada país (por ejemplo, cuánto tiempo hay que guardar un comprobante de pago) y de la política de la empresa; lo legal no es tema de este curso. Lo técnico sí: que la política no sea un documento en una carpeta, sino una configuración que la plataforma ejecuta. Natalia la escribió así, junto al código de los pipelines:

```
# retencion.yml: una entrada por tabla; el trabajo nocturno la aplica
tienda.pedidos (carritos abandonados):
  filtro: "estado = 'creado'"
  vence: 30d
  al_vencer: borrar
oro.fct_ventas:
  tipo: analitico
  caliente: 90d
  tibio: 365d
  vence: 3y
  al_vencer: agregar_mensual
oro.pagos_auditoria:
  tipo: auditoria
  archivo: inmutable
  vence: 10y
  al_vencer: borrar
plata.clientes:
  tipo: personal
  vence: baja + 2y
  al_vencer: anonimizar
  borrado_a_pedido: true
```

Así la política se revisa en Git como cualquier otro cambio, el trabajo que la aplica deja un registro, y una tabla nueva sin entrada en este archivo es una alerta. Escrita en un documento, la política se cumple cuando alguien se acuerda.

## Almacenamiento caliente, tibio y frío

> **Imagínalo así.** En una casa, lo que se usa todos los días está en la mesa de la cocina; lo del mes, en la alacena; los adornos de Navidad, en el trastero. El trastero es barato y cabe mucho, pero sacar algo de ahí lleva una tarde. Nadie guarda la sal en el trastero ni los adornos en la mesa.

El almacenamiento de objetos de la nube, donde vive el lago del capítulo 6, se vende en **niveles** o **clases de almacenamiento** (*storage tiers*, *storage classes*):

- **Caliente** (*hot*): el más caro para guardar, sin costo extra para leer y con respuesta inmediata.
- **Tibio** (*warm*, a veces *infrequent access*): cerca de la mitad del precio de guardar, pero cobra cada gigabyte que se lee y suele exigir un tiempo mínimo de permanencia.
- **Frío** o **archivo** (*cold*, *archive*): centavos por gigabyte al mes, pero leer cuesta más y en los niveles más profundos hay que pedir una **restauración** (*restore*) que tarda horas antes de poder leer.

La trampa está en mirar solo una de las dos cuentas. Guardar todo en caliente es simple y caro. Mandar todo al archivo parece barato hasta que alguien consulta el año pasado y el costo de leer (y las horas de espera) se come el ahorro. La regla que manda es otra: **casi todas las consultas piden los datos recientes**. El tablero de Elena mira el mes; el reporte de Martín, la semana; comparar con el mismo mes del año pasado es ocasional; una auditoría de hace cuatro años, rarísima.

*Diagrama: **Tres niveles y las reglas que mueven los datos.** Arriba, la vista `ventas`, que lee los tres niveles: quien consulta no necesita saber dónde está cada mes. Cada recuadro es un nivel con su costo de guardar, su costo de leer, su tiempo de respuesta y quién lo consulta en la tienda. Abajo, las reglas de ciclo de vida: a los 90 días la partición pasa a tibio, al año pasa al archivo y a los cinco años se borra. La nota del pie es la condición para todo esto: la unidad que se mueve es la partición de un mes.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/11-retencion-archivo-y-borrado.html#11-diagrama-2))

> **Laboratorio interactivo: Calculadora de niveles de almacenamiento**
>
> La plataforma de Tienda Ejemplo escribe 40 GB nuevos por mes. Mueve cuántos meses quedan en caliente, cuántos en tibio y cuántos años se guardan en total, y elige si el archivo va en CSV o en Parquet. Mira el costo de guardar, el de leer, el total frente a guardar todo en caliente y qué parte de las consultas espera horas a una restauración. La curva negra es cuántas consultas pide datos de cada edad.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/11-retencion-archivo-y-borrado.html#11-lab-2

## Archivar sin perder la consulta

Archivar no es esconder. Un dato archivado que nadie puede consultar cuando hace falta (una disputa con un cliente, un reproceso de las ventas de hace dos años) es casi lo mismo que un dato borrado, pero cobrando. Tres piezas, todas vistas en el curso, permiten archivar sin romper las consultas:

1. **Particiones por fecha.** Si la tabla de ventas está partida por mes (capítulo 3), archivar es mover carpetas enteras, sin abrir ni reescribir el resto. Una tabla sin particiones obliga a reescribirla completa para separar lo viejo.
2. **Un formato comprimido por columnas.** Al archivar se puede pagar más tiempo de compresión a cambio de menos espacio: Parquet con **zstd** en un nivel alto ocupa bastante menos que con **snappy**, el códec rápido que conviene para lo que se lee a diario. Los datos archivados se escriben una vez y se leen casi nunca, así que la compresión lenta no molesta a nadie.
3. **Reglas de ciclo de vida** (*lifecycle rules*). Los servicios de almacenamiento de objetos del mercado (a noviembre de 2026, S3, Google Cloud Storage y Azure Blob Storage, entre otros) permiten escribir reglas del tipo «los objetos bajo `ventas/` con más de 90 días pasan a la clase de acceso poco frecuente; con más de 365, al archivo; con más de cinco años, se eliminan». La regla la ejecuta el proveedor, sin un trabajo propio que pueda olvidarse.

Lo que no se mueve es la forma de consultar. Una tabla externa, una vista o un formato de tabla como Iceberg o Delta (capítulo 6) apuntan a todas las particiones, estén donde estén. Martín sigue escribiendo `SELECT … FROM ventas WHERE mes = '2025-03'`, y el motor lee solo esa partición gracias a la poda del capítulo 3. Si esa partición está en el archivo profundo, la consulta tendrá que esperar la restauración; por eso los meses que todavía se consultan seguido no van ahí.

### Práctica (en la terminal): Una regla de archivo sobre los pedidos de la tienda

Vas a partir los pedidos por mes en dos niveles, caliente (snappy) y archivo (zstd en su nivel más alto), y a comprobar que la misma consulta devuelve las mismas ventas netas que el tablero. Trabaja en `~/datos-tienda`, con la base del capítulo 1 y el entorno virtual del capítulo 2. DuckDB baja la primera vez su extensión para leer SQLite, así que necesitas conexión.

Guarda este programa como `archivar.py`:

```
"""Regla de archivo: los meses viejos de pedidos pasan de caliente a archivo, y la consulta sigue igual."""
import shutil
from pathlib import Path

import duckdb

MESES_EN_CALIENTE = 3          # cambia este número y vuelve a correr
ULTIMO_MES = 10                # octubre de 2026

shutil.rmtree("lago_niveles", ignore_errors=True)
Path("lago_niveles").mkdir()
con = duckdb.connect()
con.sql("INSTALL sqlite; LOAD sqlite; ATTACH 'tienda.db' AS tienda (TYPE sqlite, READ_ONLY)")
con.sql("""CREATE TEMP TABLE p AS
           SELECT p.*, d.linea, d.producto_id, d.cantidad, d.precio_unitario,
                  CAST(substr(p.creado_en, 6, 2) AS INTEGER) AS mes
           FROM tienda.pedidos p JOIN tienda.detalle_pedido d USING (pedido_id)""")
corte = ULTIMO_MES - MESES_EN_CALIENTE   # meses <= corte van al archivo
con.sql(f"COPY (SELECT * FROM p WHERE mes > {corte}) TO 'lago_niveles/caliente' "
        "(FORMAT parquet, PARTITION_BY (mes), COMPRESSION snappy)")
con.sql(f"COPY (SELECT * FROM p WHERE mes <= {corte}) TO 'lago_niveles/archivo' "
        "(FORMAT parquet, PARTITION_BY (mes), COMPRESSION zstd, COMPRESSION_LEVEL 19)")

def tamano(carpeta):
    return sum(f.stat().st_size for f in Path(carpeta).rglob("*.parquet")) / 1e6

cal, arc = tamano("lago_niveles/caliente"), tamano("lago_niveles/archivo")
print(f"caliente: meses {corte + 1} a {ULTIMO_MES}, {cal:.2f} MB, {cal / MESES_EN_CALIENTE:.2f} MB por mes (snappy)")
print(f"archivo:  meses 1 a {corte}, {arc:.2f} MB, {arc / corte:.2f} MB por mes (zstd nivel 19)")

# Una sola vista sobre los dos niveles: quien consulta no sabe dónde está cada mes
con.sql("""CREATE VIEW ventas AS
           SELECT * FROM read_parquet('lago_niveles/*/*/*.parquet', hive_partitioning = true)""")
for fila in con.sql("""SELECT mes, ROUND(SUM(cantidad * precio_unitario), 2) AS ventas_netas
                 FROM ventas WHERE estado IN ('pagado', 'enviado', 'entregado')
                 GROUP BY mes ORDER BY mes""").fetchall():
    print(fila)
```

```
# Windows
cd $HOME\datos-tienda
.venv\Scripts\activate
python archivar.py

# macOS y Linux
cd ~/datos-tienda
source .venv/bin/activate
python3 archivar.py
```

1. Anota los megabytes por mes de cada nivel.
2. Busca la fila del mes 10 y compárala con la cifra del tablero.
3. Cambia `MESES_EN_CALIENTE` a 6, vuelve a correr y mira qué carpetas aparecen en `lago_niveles`.

**Qué observar:** cada mes archivado ocupa unas tres veces menos que uno caliente (los meses recientes tienen más pedidos, así que la comparación exacta varía un poco), y la vista devuelve la serie completa del tablero, con octubre en 782.785,77, sin importar en qué nivel quedó cada mes. Cambiar la regla mueve carpetas `mes=N` de un nivel a otro: eso es lo que hace una regla de ciclo de vida en la nube, sin reescribir nada más.

## Borrar a pedido del titular en un lakehouse

> **Imagínalo así.** En un libro de contabilidad de los de antes, un error no se borraba con goma: se tachaba con una línea y se escribía la corrección al lado, para que el auditor viera qué cambió. Si además había fotocopias de esa página en otro archivo, la línea tachada en el original no cambiaba las fotocopias.

Así funcionan, a propósito, los formatos de tabla del capítulo 6. Cuando Natalia ejecuta `DELETE FROM plata.clientes WHERE cliente_id = 1042` sobre una tabla Delta o Iceberg, el motor no abre el archivo Parquet para quitarle una fila: los archivos Parquet no se modifican. Escribe un archivo nuevo con todas las filas menos la de Renata y anota en el **registro de transacciones** (*transaction log*) que el archivo viejo ya no forma parte de la versión actual. La consulta deja de devolverla en ese instante. Pero el archivo viejo sigue en el disco, porque es lo que permite el **viaje en el tiempo** (*time travel*): consultar la tabla «como estaba ayer».

Para que el borrado sea real hacen falta pasos que el DELETE no hace solo:

- **Vectores de borrado y archivos de borrado.** Para no reescribir archivos grandes por una fila, Delta puede marcar la fila como borrada en un **vector de borrado** (*deletion vector*), e Iceberg, en un **archivo de borrado por posición** (*position delete file*). La fila sigue físicamente en el Parquet original hasta que se **compacta**: `OPTIMIZE` o `REORG TABLE … APPLY (PURGE)` en Delta, `rewrite_data_files` en Iceberg.
- **Limpiar las versiones viejas.** `VACUUM` en Delta y `expire_snapshots` más `remove_orphan_files` en Iceberg borran del disco los archivos que ya no usa ninguna versión dentro del plazo de retención. En Delta ese plazo es de siete días por omisión: después del VACUUM ya no se puede viajar a una versión más vieja que eso. Es el precio del borrado, y conviene saberlo antes de prometer un viaje en el tiempo de un año.
- **Bronce, que solo agrega.** La zona de aterrizaje del capítulo 2 guarda los JSONL crudos tal como llegaron, y nadie los edita. Ahí está el correo de Renata. O se reescriben los archivos afectados sin su línea, o la capa cruda tiene un plazo corto (por ejemplo, 30 días) después del cual ya no hace falta tocarla.
- **Los temas de eventos.** Un tema de Kafka (capítulo 8) con retención por tiempo descarta solo los eventos viejos. Si es un tema **compactado** (*compacted topic*), se publica un mensaje con la clave del cliente y valor vacío, una **lápida** (*tombstone*), y la compactación elimina los anteriores.

No todo se borra. El pedido 59521 y el pago 61561 son datos de auditoría: la contabilidad de la tienda los necesita. Lo que se hace con ellos es **seudonimizar** (*pseudonymize*): quitar el nombre y el correo, y dejar `cliente_id` 1042 como una clave que, sin la fila de `clientes`, ya no apunta a una persona. Las ventas netas de octubre siguen dando 782.785,77, porque no dependen de quién compró. Si eso basta legalmente es una pregunta para el área legal; la plataforma tiene que permitir las dos cosas.

Hay una técnica más que conviene conocer, el **borrado criptográfico** (*crypto-shredding*): los datos personales de cada cliente se guardan cifrados con una clave propia de ese cliente, y borrar al cliente es borrar su clave. Las copias quedan, pero ilegibles. Es potente y exige un servicio de claves bien operado; por eso suele reservarse para las columnas más sensibles.

*Diagrama: **Una solicitud de borrado, del pedido a la evidencia.** Participantes arriba: Renata, el registro de solicitudes, el trabajo de borrado, el catálogo, el lakehouse y los respaldos; el tiempo corre hacia abajo. ① Renata pide el borrado; ② el registro abre la solicitud S-0001; ③ y ④ el trabajo pregunta al catálogo qué tablas y columnas tienen datos de clientes y quién es su dueño; ⑤ borra en plata y en la dimensión y seudonimiza los pagos; ⑥ ocho días después compacta y corre el VACUUM; ⑦ los respaldos caducan solos; ⑧ la verificación busca la clave y el correo en los archivos, no solo en las tablas; ⑨ y ⑩ la solicitud se cierra con evidencia. A la derecha, las fases y el día en que termina cada una.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/11-retencion-archivo-y-borrado.html#11-diagrama-3))

> **Laboratorio interactivo: Un cliente pide que lo borren**
>
> Renata pidió el borrado. Empieza con lo que hizo Diego, solo el DELETE en el origen, y mira en cuántos lugares de la plataforma sigue. Activa los pasos del proceso, mueve los días desde la solicitud y observa qué copias desaparecen solas cuando vence su plazo y cuáles no se van nunca. Al final, corre la verificación con y sin el inventario de extractos.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/11-retencion-archivo-y-borrado.html#11-lab-1

## Las copias que se olvidan

Las tablas son la parte fácil, porque el catálogo las conoce. El problema son las copias que nadie anotó. Natalia hizo la lista con el equipo y aparecieron cuatro clases:

- **Respaldos** (*backups*). Un respaldo no se edita: abrirlo para quitar a una clienta lo invalida como respaldo. La práctica común es darles una vida corta (por ejemplo, 35 días) y mantener una **lista de borrados pendientes**: si alguna vez se restaura un respaldo, lo primero que corre después es el borrado de todas las solicitudes posteriores a su fecha. Sin esa lista, restaurar un respaldo resucita a los clientes borrados.
- **Entornos de prueba.** Copiar producción para probar es la costumbre más cómoda y la que más copias deja. El generador `generar_tienda.py` del capítulo 1 es la alternativa: datos con la misma forma, la misma suciedad y ningún cliente real. Cuando de verdad se necesita una muestra de producción, se **enmascara** (*data masking*) antes de copiarla.
- **Extractos.** El CSV que Martín bajó en agosto para un análisis, la hoja de cálculo que circuló por correo, el archivo que alguien subió a una carpeta compartida. No hay forma técnica perfecta de encontrarlos todos; lo que funciona es reducirlos (que el tablero responda lo que antes obligaba a bajar datos) y registrarlos: el catálogo anota cada extracto con datos personales, quién lo bajó y para qué.
- **Modelos entrenados y variables.** Una tabla de variables por cliente para recomendaciones tiene una fila de Renata, y el modelo de esta semana aprendió de ella. La tabla se recalcula sin ella y el modelo se reentrena en su ciclo normal. El pronóstico de demanda de Irene, en cambio, aprende de totales por categoría y día: nunca tuvo datos de ella. Saber cuál es cuál exige el linaje del capítulo 12; cómo se versiona y reentrena un modelo está en [IA en producción (MLOps)](https://aaramirez.github.io/mlops/temario.html).

> **En la práctica.** **El respaldo que resucitó clientes.** Al armar la lista, Diego recordó algo de marzo: una migración falló y restauró la base de la tienda desde un respaldo de diez días antes. Nadie pensó en los borrados de esos diez días, y dos cuentas que se habían dado de baja volvieron a recibir correos de promociones. Desde entonces, la restauración de un respaldo en Tienda Ejemplo tiene un paso obligatorio en su procedimiento: correr `reaplicar_borrados.py --desde <fecha del respaldo>`, que lee el registro de solicitudes y vuelve a ejecutar cada borrado posterior a esa fecha.

## Probar que un borrado se cumplió

Un borrado que no se puede demostrar es una promesa. Natalia armó tres piezas para que cada solicitud termine con evidencia:

1. **Un registro de solicitudes.** Una tabla `solicitudes_borrado` con el número de solicitud, la fecha, la clave del cliente, el estado por cada lugar del catálogo (pendiente, borrado, seudonimizado, caduca el día tal) y la fecha de cierre. No guarda el correo de Renata en claro: guardarlo para probar que se borró sería volver a tenerlo. Guarda la clave y, si hace falta comparar, una huella del correo (que sigue siendo un dato seudónimo, no anónimo).
2. **Una verificación automática.** Un trabajo que, para cada tabla del catálogo marcada con datos personales, busca la clave y la huella del correo **en los archivos del disco**, no solo en la versión actual de la tabla. Ese detalle es todo: como ya viste, una tabla Delta puede no devolver a Renata mientras sus archivos viejos siguen ahí. La verificación corre cuando vence el último plazo (el VACUUM del día 8, los respaldos del día 36).
3. **La auditoría.** El resultado de la verificación queda en el registro, con conteos por lugar, y alguien que no hizo el borrado lo revisa por muestreo. La verificación solo revisa lo que el catálogo conoce: un extracto que nadie registró no aparece, y el informe dirá «cero coincidencias» con la misma seguridad.

### Práctica (en la terminal): Borra a Renata de una tabla Delta y búscala en los archivos

Vas a crear la tabla de plata de clientes en formato Delta con la biblioteca `deltalake` (delta-rs, sin Spark ni Java), borrar a la clienta 1042 y comprobar, paso a paso, dónde sigue: en la tabla, en los archivos del disco y en el viaje en el tiempo. Trabaja en `~/datos-tienda` con el entorno del capítulo 2; esta práctica agrega `deltalake`.

Guarda este programa como `borrar_cliente.py`:

```
"""Borra a una clienta de una tabla Delta y comprueba en qué archivos sigue apareciendo."""
import shutil
import sqlite3
import sys
from pathlib import Path

import duckdb
import pyarrow as pa
from deltalake import DeltaTable, QueryBuilder, write_deltalake

CLIENTE = 1042
TABLA = Path("lakehouse/plata_clientes")
paso = sys.argv[1] if len(sys.argv) > 1 else "todo"

def en_la_tabla(dt):
    q = QueryBuilder().register("t", dt)
    return q.execute(f"SELECT count(*) AS n FROM t WHERE cliente_id = {CLIENTE}").read_all()["n"][0].as_py()

def en_los_archivos():
    archivos = sorted(TABLA.glob("*.parquet"))
    lista = [a.as_posix() for a in archivos]
    n = duckdb.sql(f"SELECT count(*) FROM read_parquet({lista}) WHERE cliente_id = {CLIENTE}").fetchall()[0][0]
    return n, len(archivos)

if paso in ("crear", "todo"):
    shutil.rmtree(TABLA, ignore_errors=True)
    con = sqlite3.connect("tienda.db")
    filas = con.execute("SELECT cliente_id, nombre, email, ciudad FROM clientes").fetchall()
    tabla = pa.table({c: [f[i] for f in filas] for i, c in enumerate(["cliente_id", "nombre", "email", "ciudad"])})
    write_deltalake(TABLA, tabla)
    dt = DeltaTable(TABLA)
    print(f"1. Tabla creada (versión {dt.version()}): {tabla.num_rows} clientes")

if paso in ("borrar", "todo"):
    dt = DeltaTable(TABLA)
    dt.delete(f"cliente_id = {CLIENTE}")
    dt = DeltaTable(TABLA)
    n, archivos = en_los_archivos()
    print(f"2. DELETE hecho (versión {dt.version()})")
    print(f"   en la tabla: {en_la_tabla(dt)} filas de la clienta {CLIENTE}")
    print(f"   en los archivos del disco: {n} filas en {archivos} archivos .parquet")
    print(f"   viaje en el tiempo a la versión 0: {en_la_tabla(DeltaTable(TABLA, version=0))} filas")

if paso in ("vacuum", "todo"):
    dt = DeltaTable(TABLA)
    # En producción se respeta el plazo de retención (7 días por omisión); aquí se fuerza a 0
    borrados = dt.vacuum(retention_hours=0, enforce_retention_duration=False, dry_run=False)
    n, archivos = en_los_archivos()
    print(f"3. VACUUM: {len(borrados)} archivo(s) eliminados del disco")
    print(f"   en los archivos del disco: {n} filas en {archivos} archivos .parquet")
    try:
        n0 = en_la_tabla(DeltaTable(TABLA, version=0))
        print(f"   viaje en el tiempo a la versión 0: {n0} filas")
    except Exception as e:
        print("   viaje en el tiempo a la versión 0: falla, su archivo ya no existe")
```

```
# Windows
cd $HOME\datos-tienda
.venv\Scripts\activate
pip install duckdb pyarrow deltalake
python borrar_cliente.py crear
python borrar_cliente.py borrar
python borrar_cliente.py vacuum

# macOS y Linux
cd ~/datos-tienda
source .venv/bin/activate
pip install duckdb pyarrow deltalake
python3 borrar_cliente.py crear
python3 borrar_cliente.py borrar
python3 borrar_cliente.py vacuum
```

1. Después de `crear`, mira la carpeta `lakehouse/plata_clientes`: un archivo `.parquet` y la carpeta `_delta_log`.
2. Después de `borrar`, compara las tres líneas: la tabla, los archivos del disco y la versión 0.
3. Abre `_delta_log` y mira los archivos JSON: el segundo anota un `remove` del archivo viejo y un `add` del nuevo.
4. Después de `vacuum`, repite la comparación.

**Qué observar:** tras el DELETE, la tabla devuelve 0 filas de la clienta 1042, pero los archivos del disco todavía tienen 1 (hay dos `.parquet`, el viejo y el nuevo) y el viaje en el tiempo a la versión 0 la muestra entera, con su correo. Solo después del VACUUM los archivos dan 0 y la versión 0 deja de poder leerse. Una verificación que solo consultara la tabla habría dado «borrado» un paso antes de que fuera cierto. En producción el VACUUM respeta un plazo (siete días por omisión en Delta); forzarlo a cero, como aquí, rompe a quien esté leyendo una versión vieja en ese momento.

## Lo legal está en otro curso

Qué datos son personales, cuánto tiempo se pueden guardar, qué derechos tiene el titular y qué dice la ley de cada país está en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html). Este capítulo da la parte técnica: que cuando el área legal diga «corresponde borrar», la plataforma sepa dónde está cada copia y pueda probar que la borró.

## La idea clave

Cada dato entra a la plataforma con su fecha de vencimiento escrita en una política que el sistema ejecuta, vive en el nivel de almacenamiento que corresponde a cuánto se consulta, y se archiva por particiones sin cambiar la forma de consultarlo. Borrar en un lakehouse es más que un DELETE: hay que compactar, limpiar versiones, esperar que caduquen los respaldos y perseguir las copias que el catálogo no conoce. Y un borrado está terminado cuando una verificación sobre los archivos, no sobre las tablas, lo demuestra.

## Pruébate

### Pruébate

- **¿Por qué una política de retención tiene plazos por tipo de dato y no uno para toda la plataforma?**
  Respuesta: Porque cada tipo cumple una función distinta: lo operativo sirve mientras el proceso está vivo, lo analítico mientras se consulta (y luego bastan los agregados), lo de auditoría debe guardarse más tiempo sin cambios y lo personal solo mientras haya razón para tenerlo.
- **Si el tablero consulta casi siempre el último trimestre, ¿por qué no conviene mandar al archivo frío todo lo que tenga más de un mes?**
  Respuesta: Porque los meses que todavía se consultan con frecuencia pagarían el costo de leer del archivo y esperarían horas la restauración; el ahorro de guardar se pierde en lecturas y en tiempo.
- **¿Qué condición de diseño hace posible archivar moviendo carpetas en lugar de reescribir tablas?**
  Respuesta: Que los datos estén particionados por fecha: cada mes es una carpeta que se mueve entera.
- **Después de un DELETE en una tabla Delta, ¿por qué los datos de Renata siguen en el disco y qué los elimina?**
  Respuesta: Porque el DELETE escribe archivos nuevos y deja los viejos para el viaje en el tiempo (o marca la fila en un vector de borrado). Los eliminan la compactación y el VACUUM al vencer el plazo de retención.
- **¿Por qué restaurar un respaldo puede deshacer borrados, y cómo se evita?**
  Respuesta: Porque el respaldo se tomó antes de las solicitudes; se evita con una lista de borrados pendientes que se reaplica justo después de restaurar.
- **¿Por qué la verificación debe buscar en los archivos y no solo consultar las tablas?**
  Respuesta: Porque una tabla puede no devolver a la clienta mientras sus archivos viejos, versiones o copias siguen guardando sus datos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el bloqueo de objetos en modo WORM (*write once, read many*) del almacenamiento de objetos y por qué se usa para los datos de auditoría?
   Pista: busca «object lock compliance mode».
2. ¿Cuál es la duración mínima de almacenamiento que cobran los niveles tibio y de archivo de los proveedores de nube, y qué pasa si borras un objeto antes?
   Pista: busca «minimum storage duration charge».
3. ¿Cómo se configura la retención de un tema de Kafka por tiempo y por tamaño, y qué parámetro decide cuánto tiempo sobreviven las lápidas de un tema compactado?
   Pista: busca «retention.ms delete.retention.ms».
4. ¿Cómo funciona un servicio de gestión de claves (KMS) y por qué el borrado criptográfico depende de él?
   Pista: busca «envelope encryption».
5. ¿Qué técnicas existen para que un modelo de aprendizaje automático «olvide» datos sin reentrenarse desde cero?
   Pista: busca «machine unlearning».

## Para saber más

### Para saber más

- [Delta Lake: eliminar archivos con VACUUM](https://docs.delta.io/latest/delta-utility.html) · documentación de Delta Lake, en inglés
- [Apache Iceberg: mantenimiento de tablas](https://iceberg.apache.org/docs/latest/maintenance/) · expirar snapshots y quitar archivos huérfanos, en inglés
- [delta-rs: la biblioteca deltalake para Python](https://delta-io.github.io/delta-rs/) · la que usa la práctica, en inglés
- [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html) · lo legal: plazos, derechos del titular y leyes, curso del sitio

---

# Calidad, linaje y gobierno de datos

*Un tablero vale lo que vale la confianza en sus cifras. Este capítulo muestra cómo se mide la calidad de un dato, cómo se vigila una plataforma sin escribir una prueba por tabla, cómo se rastrea una cifra hasta la columna de origen, cómo se clasifica cada columna por sensibilidad y quién responde por cada dato; al final, data mesh.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ingenieria-de-datos/12-calidad-linaje-y-gobierno.html.

En el comité del lunes, Elena Vargas presentó las ventas netas de octubre: US$ 782.785,77. La gerente de Finanzas levantó la mano. Su reporte decía US$ 788.028,47. «¿Cuál es la buena?», preguntó alguien, y la reunión se fue en eso.

Natalia Herrera tardó una tarde en responder, y la respuesta fue incómoda: las dos cifras eran correctas. La de Finanzas suma los pagos aprobados de los pedidos de octubre; la de Elena resta además los US$ 5.242,70 de reembolsos, porque cuenta lo vendido que se quedó vendido. Ninguna de las dos estaba mal calculada. Lo que faltaba era otra cosa: una definición escrita de «ventas netas», un dueño que la defendiera y un camino visible desde la cifra hasta las columnas de donde sale.

Los capítulos anteriores construyeron la plataforma y la protegieron con pruebas (capítulo 10). Este capítulo trata de la confianza: saber si un dato es bueno, de dónde viene, qué tan delicado es y quién responde por él.

## Las dimensiones de la calidad

> **Imagínalo así.** El agua del grifo puede fallar de varias maneras distintas: puede no salir, salir turbia, salir con olor, llegar tarde porque cortaron el servicio, o salir bien en la cocina y mal en el baño. Decir «el agua está mala» no ayuda al plomero; decir cuál de esas cosas pasa, sí.

«El dato está malo» tampoco ayuda. La **calidad de datos** (*data quality*) se separa en **dimensiones** (*quality dimensions*), y cada una se mide con una regla distinta. Con los datos de Tienda Ejemplo, que el generador del capítulo 1 ensucia a propósito:

| Dimensión | Pregunta | En la tienda |
|---|---|---|
| **Completitud** (*completeness*) | ¿Están todos los valores que deberían estar? | 26 clientes sin `email` |
| **Validez** (*validity*) | ¿Cada valor respeta su formato y su lista? | 64 ciudades escritas a mano fuera de la lista de diez: `lima`, `BOGOTÁ`, `Quito ` con espacio |
| **Exactitud** (*accuracy*) | ¿El valor coincide con la realidad? | un precio que no es el que pagó el cliente; solo se comprueba contra otra fuente |
| **Unicidad** (*uniqueness*) | ¿Cada cosa aparece una sola vez? | un pedido cargado dos veces por una ingesta repetida (capítulo 2) |
| **Frescura** (*freshness*, *timeliness*) | ¿El dato llegó a tiempo? | el tablero muestra hasta el 31 de octubre cuando ya debería mostrar el 1 de noviembre |
| **Consistencia** (*consistency*) | ¿Dos lugares dicen lo mismo? | ventas netas (782.785,77) = pagos aprobados (788.028,47) − reembolsos (5.242,70) |

La validez y la exactitud se confunden, y no son lo mismo: `Lima` es una ciudad válida, pero si Renata vive en Quito y la fila dice Lima, el dato es válido e inexacto. La exactitud casi nunca se puede probar desde adentro de la tabla; hace falta otra fuente, como la conciliación con pagos de la última fila. Por eso las reglas de consistencia valen tanto: comparan dos caminos independientes hacia la misma cifra.

Las pruebas de dbt del capítulo 10 cubren buena parte de esta tabla: `not_null` es completitud, `accepted_values` es validez, `unique` es unicidad, `source freshness` es frescura. Lo que agrega este capítulo es nombrarlas, medirlas todas, también las que no se ven desde una sola tabla, y saber qué cifra del tablero toca cada una cuando falla.

### Práctica (en la terminal): Mide las dimensiones de la calidad en la base de la tienda

Vas a escribir un chequeo por dimensión sobre la base del capítulo 1 con DuckDB, y a ver cuáles fallan con los datos que el generador ensucia a propósito. Trabaja en `~/datos-tienda`, con el entorno virtual del capítulo 2.

Guarda este programa como `calidad.py`:

```
"""Chequeos de calidad sobre la base de Tienda Ejemplo: una línea por dimensión."""
import duckdb

con = duckdb.connect()
con.sql("INSTALL sqlite; LOAD sqlite; ATTACH 'tienda.db' AS t (TYPE sqlite, READ_ONLY)")
CIUDADES = ["Lima", "Bogotá", "Ciudad de México", "Santiago", "Quito",
            "Guadalajara", "Medellín", "Guayaquil", "Santo Domingo", "Panamá"]

def uno(sql):
    return con.sql(sql).fetchall()[0]

chequeos = []
# Completitud: correos que faltan
n, = uno("SELECT count(*) FROM t.clientes WHERE email IS NULL")
chequeos.append(("completitud", "clientes.email no nulo", n, n == 0))
# Validez: ciudades fuera de la lista
lista = ", ".join(f"'{c}'" for c in CIUDADES)
n, = uno(f"SELECT count(*) FROM t.clientes WHERE ciudad NOT IN ({lista})")
chequeos.append(("validez", "clientes.ciudad en la lista de 10", n, n == 0))
# Unicidad: un pedido, una fila
n, = uno("SELECT count(*) - count(DISTINCT pedido_id) FROM t.pedidos")
chequeos.append(("unicidad", "pedidos.pedido_id único", n, n == 0))
# Frescura: horas entre el último cambio y el corte esperado (fin del último día cargado)
ultimo, = uno("SELECT max(actualizado_en) FROM t.pedidos")
dia, = uno("SELECT valor FROM t._meta WHERE clave = 'ultimo_dia'")
horas, = uno(f"SELECT date_diff('hour', TIMESTAMP '{ultimo}', TIMESTAMP '{dia} 23:59:59')")
chequeos.append(("frescura", f"último cambio {ultimo} (máximo 24 h)", horas, horas <= 24))
# Consistencia: ventas netas = pagos aprobados − reembolsos (pedidos de octubre)
ventas, = uno("""SELECT round(sum(d.cantidad * d.precio_unitario), 2) FROM t.pedidos p
                 JOIN t.detalle_pedido d USING (pedido_id)
                 WHERE p.creado_en >= '2026-10-01' AND p.creado_en < '2026-11-01'
                   AND p.estado IN ('pagado', 'enviado', 'entregado')""")
pagos, = uno("""SELECT round(sum(CASE g.estado WHEN 'aprobado' THEN g.monto
                                          WHEN 'reembolsado' THEN -g.monto ELSE 0 END), 2)
                FROM t.pagos g JOIN t.pedidos p USING (pedido_id)
                WHERE p.creado_en >= '2026-10-01' AND p.creado_en < '2026-11-01'""")
dif = round(ventas - pagos, 2)
chequeos.append(("consistencia", f"ventas {ventas:.2f} = pagos netos {pagos:.2f}", dif, dif == 0))

for dimension, regla, valor, ok in chequeos:
    print(f"[{'ok ' if ok else 'MAL'}] {dimension:12} {regla:48} {valor}")

print("\nEjemplos de ciudades mal escritas:")
for fila in con.sql(f"""SELECT '«' || ciudad || '»' AS ciudad, count(*) AS n FROM t.clientes
                        WHERE ciudad NOT IN ({lista}) GROUP BY ciudad ORDER BY n DESC LIMIT 6""").fetchall():
    print("  ", *fila)
```

```
# Windows
cd $HOME\datos-tienda
.venv\Scripts\activate
python calidad.py

# macOS y Linux
cd ~/datos-tienda
source .venv/bin/activate
python3 calidad.py
```

1. Anota qué dimensiones dicen `MAL` y con qué valor.
2. Mira los ejemplos de ciudades: ¿cuántas formas distintas de escribir Lima aparecen?
3. Corre `python generar_tienda.py --avanzar` (o `python3` en macOS y Linux) y repite: mira si la frescura y la consistencia de octubre cambian.

**Qué observar:** con la base recién creada fallan la completitud (26 correos nulos) y la validez (64 ciudades mal escritas, con mayúsculas, sin tilde o con un espacio al final), mientras que la unicidad, la frescura y la consistencia pasan: las ventas netas cuadran al centavo con los pagos aprobados menos los reembolsos. Esos dos `MAL` no detienen el tablero de ventas netas, porque la cifra no usa ni el correo ni la ciudad; sí afectan a «clientes por ciudad». Después de `--avanzar`, el último cambio pasa al 1 de noviembre y las ventas netas de octubre bajan a 782.625,71 por las dos devoluciones del día, pero siguen cuadrando con los pagos: una cifra puede cambiar y seguir siendo consistente. Saber qué cifra toca cada falla es justo lo que da el linaje.

## Observabilidad de datos: volumen, esquema y distribución

> **Imagínalo así.** Una prueba es como el examen que el mecánico le hace al auto cada seis meses: revisa lo que ya sabe que puede fallar. El tablero del auto es otra cosa: mira todo el tiempo la temperatura, el aceite y la batería, y enciende una luz cuando algo se sale de lo normal, aunque nadie haya previsto esa falla en particular.

Las pruebas atrapan los problemas que alguien imaginó. La **observabilidad de datos** (*data observability*) vigila los que nadie imaginó: mide cada tabla todos los días, aprende cómo es lo normal a partir de su historia y avisa cuando algo se sale del patrón. Se suele describir en cinco pilares:

- **Frescura** (*freshness*): cuándo se actualizó la tabla por última vez.
- **Volumen** (*volume*): cuántas filas llegaron. Si la tienda recibe unos 270 pedidos diarios en octubre y un martes llegan 27, ninguna prueba falla (no hay nulos ni duplicados), pero algo pasó.
- **Esquema** (*schema*): qué columnas hay y de qué tipo. Una columna que desaparece o cambia de tipo en el origen es la causa más común de pipelines rotos.
- **Distribución** (*distribution*): cómo se reparten los valores. El porcentaje de correos nulos pasa del 0,5 % al 30 % porque un formulario nuevo dejó de pedirlo.
- **Linaje** (*lineage*): qué depende de qué, para saber a quién le importa cada anomalía.

*Diagrama: **Los cinco pilares de la observabilidad.** Cada recuadro es un pilar con una gráfica pequeña de cómo se ve una anomalía en Tienda Ejemplo: la frescura que cruza el límite de 24 horas porque la carga de anoche no corrió, el volumen que cae a 27 pedidos, una columna que cambió de tipo, el porcentaje de correos nulos que se dispara y el linaje que dice qué cifra toca. Los recuadros son punteados porque son operación transversal: no mueven datos, los vigilan.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/12-calidad-linaje-y-gobierno.html#12-diagrama-1))

La diferencia práctica con las pruebas es de escala: una plataforma con cientos de tablas no tiene a alguien que escriba un umbral de volumen para cada una. Las herramientas de observabilidad lo calculan solas a partir de la historia (por ejemplo, «alerta si el volumen del día se aleja más de tres desviaciones de las últimas cuatro semanas, para el mismo día de la semana»). En el mercado, a noviembre de 2026, hay bibliotecas abiertas como Great Expectations, Soda o Elementary (sobre dbt) y servicios comerciales que hacen solo esto. La lógica es la misma en todas: una regla por pilar, umbrales aprendidos y alertas que llegan al dueño de la tabla.

## Linaje: de la columna del tablero a la columna de origen

> **Imagínalo así.** Un paquete de pollo en el supermercado trae un código de lote. Si hay una alerta sanitaria, ese código dice de qué planta salió, qué día y de qué granja venían los animales; y en sentido contrario, la granja puede saber en qué supermercados terminó cada lote. Sin ese código, la alerta obliga a retirar todo.

El **linaje de datos** (*data lineage*) es ese código de lote: el registro de qué datos salen de qué otros y por qué transformación. Responde dos preguntas que se hacen todos los días en una plataforma:

- **Hacia atrás** (*upstream*): «¿de dónde sale esta cifra?». Es la pregunta de Elena en el comité.
- **Hacia adelante** (*downstream*): «si cambio esta columna, ¿qué se rompe?». Es la pregunta de Diego antes de tocar la base de la tienda, y se llama **análisis de impacto** (*impact analysis*).

El linaje tiene dos niveles de detalle. El **linaje por tabla** (*table-level lineage*) dice que `fct_ventas` lee de `stg_pedidos`, `stg_detalle_pedido` y `stg_pagos` (de pagos toma el método de pago); es el grafo de dbt del capítulo 10. El **linaje por columna** (*column-level lineage*) dice que la columna `ventas_netas` sale de `cantidad` y `precio_unitario`, y que no usa ninguna columna de pagos. La diferencia importa: por tabla, un cambio en `pagos` parece afectar las ventas netas; por columna, se ve que no.

*Diagrama: **El linaje por columna de las ventas netas.** Se lee de izquierda a derecha, de la base de la tienda a la cifra del tablero. Las flechas moradas llenas aportan al valor: `cantidad` y `precio_unitario` pasan por staging, se multiplican en la `venta` de `fct_ventas` y se suman en `ventas_netas`. Las punteadas grises no aportan al valor, pero lo cambian: `estado` filtra en `fct_ventas` qué pedidos cuentan y `creado_en` decide a qué mes va cada uno. Cada tabla lleva su dueño; la cifra, a su dueña.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/12-calidad-linaje-y-gobierno.html#12-diagrama-2))

Las flechas punteadas merecen atención. Muchas herramientas de linaje por columna solo siguen las columnas que forman el valor y no las que filtran o agrupan. Pero un cambio en `estado`, como un valor nuevo que el filtro no conoce, mueve las ventas netas tanto como un cambio en el precio. Un linaje que ignora los filtros da una falsa tranquilidad.

¿Cómo se obtiene el linaje? De dos maneras que se combinan:

1. **Leyendo el código.** Un analizador de SQL recorre cada consulta y anota qué columna sale de cuál. dbt arma el grafo por tabla a partir de sus `ref()`; bibliotecas como sqlglot llegan al nivel de columna.
2. **Escuchando las ejecuciones.** Cada trabajo, al correr, emite un evento que dice qué leyó y qué escribió. **OpenLineage** es la especificación abierta de esos eventos: un trabajo (*job*) tiene ejecuciones (*runs*) que leen y escriben conjuntos de datos (*datasets*), y cada ejecución manda un evento al empezar y otro al terminar a un servidor que arma el grafo (Marquez es la implementación de referencia). Airflow, Spark, dbt y Flink tienen integraciones que los emiten sin cambiar el código del pipeline.

El primer camino ve lo que el código dice que hace; el segundo, lo que de verdad pasó, incluido el script que alguien corre a mano fuera del orquestador.

> **Laboratorio interactivo: El grafo de linaje de una métrica**
>
> Elige una cifra del tablero de Elena y mira su camino hasta la base de la tienda. Empieza por tabla: cuenta de cuántas tablas de origen depende cada cifra y quién es el dueño de cada paso. Después cambia a «Por columna» con las ventas netas y con el ticket promedio, y mira qué tabla desaparece del camino.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/12-calidad-linaje-y-gobierno.html#12-lab-1

> **Laboratorio interactivo: Una columna de origen cambia: ¿qué se rompe aguas abajo?**
>
> Diego va a cambiar una columna de la base de la tienda. Elige el cambio y mira, en el grafo, qué nodos quedan con un dato malo sin que nadie se entere, cuáles fallan con un error y cuáles muestran el dato de ayer. Después activa las defensas una por una (contrato, pruebas, conciliación) y mira en qué punto del grafo se detiene cada cambio y a quién hay que avisar.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/12-calidad-linaje-y-gobierno.html#12-lab-2

### Práctica (en la terminal): Saca el linaje por columna de la consulta de las ventas netas

Vas a pedirle a la biblioteca sqlglot que lea la consulta de las ventas netas por mes y diga de qué columnas de origen sale cada columna del resultado. No necesita la base: trabaja solo con el texto del SQL y el esquema de las tablas. En `~/datos-tienda`, con el entorno activado, instala sqlglot y guarda este programa como `linaje.py`:

```
"""Linaje por columna: de qué columnas de origen sale cada columna de una consulta."""
from sqlglot.lineage import lineage

CONSULTA = """
SELECT strftime(p.creado_en, '%Y-%m') AS mes,
       ROUND(SUM(d.cantidad * d.precio_unitario), 2) AS ventas_netas,
       COUNT(DISTINCT p.pedido_id) AS pedidos
FROM pedidos p
JOIN detalle_pedido d ON d.pedido_id = p.pedido_id
WHERE p.estado IN ('pagado', 'enviado', 'entregado')
GROUP BY 1
"""
ESQUEMA = {
    "pedidos": {"pedido_id": "INT", "cliente_id": "INT", "creado_en": "TIMESTAMP",
                "estado": "TEXT", "canal": "TEXT", "actualizado_en": "TIMESTAMP"},
    "detalle_pedido": {"pedido_id": "INT", "linea": "INT", "producto_id": "INT",
                       "cantidad": "INT", "precio_unitario": "DECIMAL(10,2)"},
}

for columna in ["mes", "ventas_netas", "pedidos"]:
    nodo = lineage(columna, CONSULTA, schema=ESQUEMA, dialect="duckdb")
    origen = sorted({n.name for n in nodo.walk() if not n.downstream})
    print(f"{columna:13} <- {', '.join(origen)}")
```

```
# Windows
cd $HOME\datos-tienda
.venv\Scripts\activate
pip install sqlglot
python linaje.py

# macOS y Linux
cd ~/datos-tienda
source .venv/bin/activate
pip install sqlglot
python3 linaje.py
```

1. Anota de qué columnas sale cada una de las tres columnas del resultado.
2. Busca `p.estado` en la salida.
3. Agrega a la consulta una columna `SUM(d.cantidad) AS unidades` y su nombre a la lista del `for`, y vuelve a correr.

**Qué observar:** `ventas_netas` sale de `d.cantidad` y `d.precio_unitario`, `pedidos` de `p.pedido_id` y `mes` de `p.creado_en`. `p.estado` no aparece en ninguna: el analizador sigue las columnas que forman el valor, no las del `WHERE`. Es exactamente el punto ciego de las flechas punteadas de la figura: si un valor nuevo de `estado` cambiara las ventas, este linaje no lo anunciaría. El linaje sale del texto del SQL, sin ejecutar nada, por eso se puede calcular en la integración continua antes de que el cambio llegue a producción.

## El catálogo de datos

> **Imagínalo así.** Una biblioteca grande sin fichero es un depósito de libros: están ahí, pero nadie los encuentra. El fichero dice qué hay, en qué estante, de qué trata cada libro y si se puede llevar a casa o solo leer en la sala.

Un **catálogo de datos** (*data catalog*) es ese fichero para la plataforma. Para cada tabla y cada columna guarda dos clases de información:

- **Metadatos técnicos** (*technical metadata*), que se recogen solos: dónde está, columnas y tipos, cuántas filas, cuándo se actualizó, de qué depende (el linaje), qué pruebas tiene y si pasaron.
- **Metadatos de negocio** (*business metadata*), que escribe una persona: qué significa, quién es su dueño, qué tan sensible es y cuánto tiempo se guarda.

En el mercado, a noviembre de 2026, hay catálogos abiertos como DataHub y OpenMetadata, y los de cada plataforma en la nube o lakehouse. dbt genera una parte del catálogo a partir de sus archivos YAML (capítulo 10). Natalia empezó por ahí, agregando a cada modelo lo que el catálogo necesita:

```
models:
  - name: ventas_mensuales
    description: "Ventas netas por mes de creación del pedido. Definición en el glosario: ventas netas."
    meta: {dueno: elena.vargas, custodio: martin.salas, sensibilidad: confidencial, retencion: analitico}
    columns:
      - name: ventas_netas
        description: "Suma de cantidad × precio_unitario de pedidos pagados, enviados o entregados."
  - name: stg_clientes
    meta: {dueno: natalia.herrera, sensibilidad: personal, retencion: personal}
    columns:
      - name: email
        meta: {sensibilidad: personal, enmascarar: true}
```

El valor del catálogo aparece en el capítulo 11: el trabajo de borrado le pregunta qué columnas son personales y quién responde por ellas. Un catálogo que nadie mantiene se vuelve un fichero con libros que ya no están; por eso lo técnico se recoge solo y lo de negocio vive en el mismo repositorio que el código, donde cada cambio pasa por revisión.

## Clasificar por sensibilidad

No todas las columnas merecen el mismo cuidado. Una **clasificación por sensibilidad** (*data classification*) asigna a cada columna un nivel, y cada nivel trae sus reglas de acceso, de retención y de copia. Cuatro niveles alcanzan para empezar:

*Diagrama: **Cuatro niveles de sensibilidad y lo que le toca a cada uno.** Cada fila es un nivel, del más abierto al más delicado, con columnas reales de Tienda Ejemplo. Lee de izquierda a derecha: quién puede verlo, cuánto tiempo se guarda (la retención del capítulo 11) y qué pasa cuando se arma un entorno de pruebas. La última fila es la que más reglas tiene: los datos personales se ven enmascarados por omisión y nunca se copian a pruebas.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/12-calidad-linaje-y-gobierno.html#12-diagrama-3))

Tres detalles hacen que la clasificación funcione en una plataforma real:

- **Se hereda por el linaje.** Si `clientes.email` es personal, `stg_clientes.email` y cualquier columna que la copie también lo son. Con el linaje por columna, la etiqueta viaja sola y nadie tiene que acordarse de marcar las tablas nuevas.
- **Se detecta, además de declararse.** Un trabajo que busca patrones (una arroba y un dominio, un número con forma de documento de identidad) en columnas sin clasificar encuentra los datos personales que alguien no marcó.
- **Se combina.** Una columna sola puede no identificar a nadie, pero la ciudad, la fecha de alta y el monto de cada pedido juntos pueden apuntar a una persona. Por eso la figura marca como personal la combinación `ciudad + fecha_alta`.

Cada nivel se traduce en mecanismos técnicos del almacén: **enmascaramiento dinámico** (*dynamic data masking*), que muestra `r*****@ejemplo.com` a quien no tiene permiso; **seguridad por fila** (*row-level security*), que deja a cada país ver solo sus ventas; y permisos por **rol** (*role-based access control*) en lugar de por persona.

## Gobierno: dueños, glosario y acceso

> **Imagínalo así.** En un edificio de departamentos, cada piso tiene su dueño, pero las reglas de la escalera, los horarios de la mudanza y quién tiene llave de la azotea las decide la junta. Sin la junta, cada vecino pone su candado; sin dueños, nadie arregla su piso.

El **gobierno de datos** (*data governance*) es el conjunto de roles, reglas y procesos que deciden quién responde por cada dato, qué significa y quién puede usarlo. Es poco técnico en apariencia, y es justo lo que faltó en el comité del lunes. Tres piezas:

- **Dueños.** Cada dato tiene un **dueño** (*data owner*), la persona del negocio que responde por su definición y decide quién lo usa (Elena, por las ventas netas), y un **custodio** (*data steward*), quien lo mantiene día a día (Martín, que escribe el SQL de `ventas_mensuales`). Diego es dueño de las tablas de origen: un cambio en ellas se le pregunta a él.
- **Glosario** (*business glossary*). Una definición por término de negocio, enlazada a las columnas que la implementan. El conflicto del comité se cerró ahí: «ventas netas» es la suma de las líneas de pedidos pagados, enviados o entregados, que equivale a pagos aprobados menos reembolsos; la cifra de Finanzas pasó a llamarse «pagos aprobados» y quedó como otro término. Dos cifras distintas con dos nombres distintos dejan de pelear.
- **Acceso.** Permisos por rol, con el mínimo necesario, pedidos con un motivo y revisados cada cierto tiempo. El registro de quién leyó qué es un dato de auditoría (capítulo 11).

Qué exige la ley sobre los datos personales (consentimiento, finalidad, derechos de los titulares) está en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html); aquí va cómo la plataforma lo hace cumplir.

> **En la práctica.** **El contrato entre Diego y Natalia.** Después del comité, Natalia y Diego escribieron el primer contrato de datos de la tienda (capítulo 10) para la tabla `pedidos`: columnas, tipos, la lista cerrada de estados y la frescura esperada. Un mes después, Diego necesitó un estado nuevo, `pagado_parcial`, para las compras en cuotas. En lugar de agregarlo un viernes, abrió un cambio en el repositorio del contrato. La revisión le mostró, gracias al linaje, que el filtro de las ventas netas no lo conocía; Elena decidió que un pedido con pago parcial no cuenta como venta hasta que se pague completo, y el estado entró con la definición del glosario actualizada el mismo día.

## Data mesh: dominios dueños de sus datos como producto

> **Imagínalo así.** Una ciudad pequeña puede tener una sola oficina municipal que arregla todas las calles. Una ciudad grande no: cada distrito cuida las suyas, con un presupuesto y normas comunes de señalización, y una empresa de servicios les presta las máquinas. La oficina central deja de ser el cuello de botella sin que cada distrito invente su propio tamaño de semáforo.

En muchas empresas, el equipo central de datos se vuelve ese cuello de botella: todas las áreas le piden tablas, nadie conoce los datos de cada área mejor que el área misma, y el equipo central traduce sin entender. **Data mesh** (malla de datos), propuesto por Zhamak Dehghani en 2019, reparte el trabajo con cuatro principios:

1. **Propiedad por dominio** (*domain ownership*): cada área de negocio (Ventas, Pagos, Catálogo) es dueña de sus datos analíticos, no solo de los operativos.
2. **Datos como producto** (*data as a product*): lo que un dominio publica tiene dueño, contrato, documentación, pruebas, nivel de servicio y usuarios a los que cuidar, como cualquier producto.
3. **Plataforma de autoservicio** (*self-serve data platform*): un equipo de plataforma (el de Natalia, en este caso) ofrece almacenamiento, ingesta, dbt, orquestación, catálogo y linaje listos para usar, para que cada dominio no tenga que construirlos.
4. **Gobierno federado** (*federated computational governance*): las reglas comunes (clasificación, nombres, retención, contratos) se acuerdan entre todos y, en lo posible, se verifican de forma automática en la plataforma.

*Diagrama: **Cómo se vería Tienda Ejemplo con data mesh.** En el centro, tres dominios en ámbar, cada uno dueño de un producto de datos con su dueño, su contrato, su sensibilidad y su promesa de servicio. Arriba, el gobierno federado con las reglas que todos cumplen; abajo, en azul, la plataforma de autoservicio que mantiene el equipo de Natalia; a la derecha, los consumidores, que leen productos y no tablas sueltas.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/12-calidad-linaje-y-gobierno.html#12-diagrama-4))

Data mesh es una forma de organizar personas antes que una tecnología, y no le sirve a todo el mundo. Tienda Ejemplo tiene una ingeniera de datos y pocos dominios: repartir la propiedad hoy sería repartir trabajo que nadie más sabe hacer. Lo que sí adoptó Natalia son las ideas que funcionan a cualquier escala: dueños con nombre, contratos entre productor y consumidor, y reglas comunes que la plataforma verifica sola. El paso completo tiene sentido cuando hay varios equipos con datos propios y el equipo central ya no da abasto.

> **Un caso real.** **Una malla antes de tiempo.** Una empresa de comercio en línea de la región decidió adoptar data mesh cuando tenía un equipo de datos de cuatro personas. Cada área recibió la propiedad de sus tablas, pero ninguna tenía a alguien que supiera modelar, probar o documentar, y la plataforma de autoservicio no estaba lista. Al año había cuatro definiciones de «cliente activo» y ningún contrato. Volvieron a un equipo central con dueños de negocio por dominio, contratos y un glosario, y retomaron la idea de los productos de datos cuando el primer dominio tuvo su propio ingeniero.

## La idea clave

Un dato es confiable cuando se mide en sus dimensiones (completitud, validez, unicidad, frescura, consistencia), una observabilidad vigila lo que ninguna prueba previó, y el linaje por columna, filtros incluidos, lleva cada cifra hasta su origen y cada cambio hasta lo que rompe. El catálogo dice qué hay y qué tan sensible es; el gobierno pone un dueño, una definición y un acceso a cada dato. Data mesh reparte esa propiedad entre dominios cuando la empresa es lo bastante grande para que valga la pena.

## Pruébate

### Pruébate

- **¿Por qué `Lima` en la fila de alguien que vive en Quito es un dato válido pero inexacto?**
  Respuesta: Porque respeta la lista de ciudades permitidas (validez), pero no coincide con la realidad (exactitud). La exactitud solo se comprueba contra otra fuente.
- **¿Qué detecta la observabilidad que una prueba de dbt no detecta?**
  Respuesta: Lo que nadie previó: una caída de volumen, un cambio de esquema o de distribución que no viola ninguna regla escrita, a partir de umbrales aprendidos de la historia de cada tabla.
- **Según el linaje por tabla, un cambio en `pagos` afecta las ventas netas; según el linaje por columna, no. ¿Por qué?**
  Respuesta: Porque `fct_ventas` lee la tabla de pagos, pero la columna `ventas_netas` solo usa `cantidad` y `precio_unitario`.
- **¿Por qué un linaje que ignora las columnas del `WHERE` da una falsa tranquilidad?**
  Respuesta: Porque los filtros cambian el resultado tanto como las columnas del valor: un estado nuevo que el filtro no conoce mueve las ventas netas sin aparecer en ese linaje.
- **¿Qué resolvió el conflicto entre US$ 782.785,77 y US$ 788.028,47?**
  Respuesta: Un glosario con un dueño: «ventas netas» quedó definida (aprobados menos reembolsos) y la cifra de Finanzas pasó a llamarse «pagos aprobados».
- **¿Cuándo tiene sentido data mesh y por qué Tienda Ejemplo no lo adopta completo?**
  Respuesta: Cuando hay varios dominios con equipos capaces de mantener sus datos y el equipo central es un cuello de botella; la tienda tiene una sola ingeniera de datos, así que adopta solo dueños, contratos y reglas comunes.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la norma ISO 8000 sobre calidad de datos y qué dimensiones define?
2. ¿Qué son los «facets» de un evento de OpenLineage y qué información agrega cada uno?
   Pista: busca «OpenLineage facets schema columnLineage».
3. ¿Qué son un SLI, un SLO y un SLA, y cómo se aplican a una tabla de datos (por ejemplo, a su frescura)?
   Pista: busca «data SLA SLO freshness».
4. ¿Qué es el DAMA-DMBOK y qué áreas del gobierno de datos describe?
   Pista: busca «DAMA wheel».
5. ¿Qué es la k-anonimidad y cómo se usa para decidir si una combinación de columnas identifica a una persona?

## Para saber más

### Para saber más

- [OpenLineage](https://openlineage.io/) · la especificación abierta de eventos de linaje, en inglés
- [Data Mesh Principles and Logical Architecture](https://martinfowler.com/articles/data-mesh-principles.html) · el artículo de Zhamak Dehghani, en inglés
- [sqlglot](https://github.com/tobymao/sqlglot) · el analizador de SQL de la práctica, con su módulo de linaje, en inglés
- [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html) · lo legal sobre los datos personales, curso del sitio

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

---

# Prompts para generar pipelines de producción

*Un asistente de código escribe en un minuto un script que copia una tabla, y casi siempre deja afuera lo que el curso enseñó: la marca de agua, la escritura idempotente, los borrados, las pruebas, las alertas, la retención y el linaje. Este capítulo convierte el curso en un archivo de instrucciones, cuatro plantillas de prompts y una lista para revisar lo que el asistente entrega.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ingenieria-de-datos/14-prompts-datos-produccion.html.

Un viernes por la tarde, Martín Salas quiso adelantar trabajo. Finanzas le había pedido las ventas cruzadas con los pagos, y los pagos todavía no estaban en el almacén. Abrió su asistente de código y escribió: «Escribe un script en Python que copie la tabla pagos de tienda.db a almacen.duckdb». En menos de un minuto tenía doce líneas que funcionaban: 67.281 pagos copiados, la suma cuadraba con el origen. Lo programó para que corriera cada noche y se fue tranquilo.

El lunes, el tablero de Finanzas mostraba el triple de pagos. El script copiaba la tabla completa cada noche y la agregaba a lo que ya había. Natalia Herrera lo revisó con él: no había marca de agua, ni clave para fusionar, ni una prueba de unicidad que hubiera gritado el sábado; tampoco veía los pagos borrados en el origen, ni avisaba si fallaba, ni tenía entrada en `retencion.yml`. «El script está bien escrito», le dijo. «Hace exactamente lo que le pediste».

## La distancia entre un script de una vez y un pipeline en producción

> **Imagínalo así.** Si le pides a alguien «llévale este paquete a mi tía», lo lleva. Si es un servicio de mensajería, además lo registra, le pone un número de seguimiento, lo entrega una sola vez aunque el camión pase dos veces por la misma calle, lo reintenta si no hay nadie y te avisa si no pudo. La diferencia no está en llevar el paquete: está en todo lo que pasa cuando algo sale distinto de lo previsto.

Un asistente de código optimiza lo que le pides: que el código corra. Aprendió de miles de ejemplos que muestran el camino feliz, y un «copia esta tabla» en un tutorial es exactamente el script de Martín. Lo que el curso mostró en trece capítulos no aparece por dos razones: nada en el pedido lo exige, y en la primera corrida ninguna de esas piezas cambia el resultado. La idempotencia solo se nota la segunda vez; la marca de agua, cuando la tabla crece; la conciliación de borrados, cuando alguien borra algo en el origen; la alerta, cuando algo falla un sábado.

Asistentes del mercado como Claude Code, GitHub Copilot, Cursor, Codex o Gemini CLI (ejemplos a noviembre de 2026; cambian rápido) generan código muy bueno cuando saben qué se espera. Lo que falta se puede ordenar por pieza de la plataforma, y cada pieza es un prompt de este capítulo:

*Diagrama: **Lo que trae el prompt corto y lo que falta.** En el centro, en color cálido, lo único que el asistente genera con el pedido de una línea: un `INSERT` de toda la tabla, que funciona una vez y duplica la segunda. Alrededor, las piezas de la plataforma con sus colores (ingesta en verde, almacenamiento en azul, transformación en morado, operación en punteado) y lo que el asistente omite en cada una si no se pide, con el capítulo donde se enseñó. Cada recuadro es una sección de este capítulo.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/14-prompts-datos-produccion.html#14-diagrama-1))

Los prompts de las secciones siguientes no son frases mágicas: son **especificaciones** (*specifications*), escritas para que un asistente las cumpla y para que una persona compruebe que se cumplieron. Cómo escribir prompts para una aplicación con un modelo de lenguaje está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html), y los de un modelo de aprendizaje automático, en [IA en producción (MLOps)](https://aaramirez.github.io/mlops/temario.html). Aquí la materia prima son tablas, y lo que importa es que una carga se pueda repetir, se pruebe sola y quede gobernada.

> **Laboratorio interactivo: Corre dos veces el mismo pipeline**
>
> Los dos pipelines copian la tabla de pedidos de la tienda al almacén: uno salió del prompt corto y el otro del prompt completo. Córrelos una vez y compara; después córrelos otra vez con los mismos datos, avanza un día en la base y prueba una corrida que falla a mitad. Mira las filas, la prueba de unicidad y las ventas netas de octubre de cada uno.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/14-prompts-datos-produccion.html#14-lab-1

## El archivo de instrucciones de la plataforma

> **Imagínalo así.** En la cocina de un restaurante hay reglas pegadas en la pared: qué tabla de picar es para la carne y cuál para la verdura, cómo se rotula lo que entra a la cámara y qué no sale sin que lo pruebe el jefe. Un cocinero nuevo no necesita que se las repitan con cada pedido: las lee el primer día y las sigue.

Antes de los prompts va un **archivo de instrucciones** (*instructions file*) que el asistente lee al empezar cada conversación en el repositorio. Cada herramienta tiene su convención: `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, las reglas del editor. El método general para escribirlo (qué poner, qué dejar afuera, cómo mantenerlo) está en [Ingeniería de software](https://aaramirez.github.io/desarrollo-de-aplicaciones/temario.html). Aquí va lo propio de una plataforma de datos: las capas, los nombres, los comandos que prueban que algo funciona y las reglas que no se negocian. Este es el de Natalia:

```
# Plataforma de datos de Tienda Ejemplo: instrucciones para asistentes de código

## Capas
- tienda.db (origen, dueño Diego Paz): solo lectura. Nunca escribas en el origen
  ni lo consultes sin filtro de fecha.
- aterrizaje/: JSONL crudo por tabla y fecha. Solo se agrega; nunca se edita.
- almacen.duckdb, esquema crudo: una tabla por tabla de origen, mismas columnas
  más _cargado_en (TIMESTAMP).
- dbt/models: staging (stg_<tabla>), marts (dim_<entidad en plural>, fct_<hecho>)
  y agregados (ventas_mensuales, ventas_por_categoria).

## Convenciones
- Nombres en minúsculas con guion bajo. Fechas *_en: TIMESTAMP en hora local de
  la tienda, sin zona. Montos: DECIMAL(10,2), en US$.
- Ventas netas: definición del glosario (dueña Elena Vargas). No se cambia sin ella.

## Comandos
- Pruebas de Python: python -m pytest -q
- Prueba de una ingesta: python probar_ingesta.py <script>
- dbt (desde dbt/): dbt build --select <modelo>+
- Datos de prueba: python generar_tienda.py --carpeta prueba (nunca datos reales)

## Reglas que no se negocian
- Toda carga es idempotente: correrla dos veces deja lo mismo que una.
- Toda tabla nueva tiene entrada en retencion.yml y sus columnas clasificadas
  (publico, interno, confidencial, personal) en el YAML de dbt.
- nombre y email no salen de stg_clientes sin enmascarar.
- Ninguna dependencia nueva sin fijar su versión en requirements.txt.

## Terminado significa
- pytest en verde, probar_ingesta.py con cuatro «ok», dbt build sin fallas y la
  tabla nueva en el catálogo con su dueño.
```

Tres detalles hacen que funcione. Las reglas se pueden verificar: «toda tabla nueva tiene entrada en `retencion.yml`» se revisa con una búsqueda; «usa buenas prácticas» no. Los comandos están completos, así que el asistente los corre en lugar de suponer que su código funciona. Y «terminado significa» le da un criterio para detenerse que no es «compila».

## Prompt para una ingesta

> **Imagínalo así.** Un contador que concilia la cuenta del banco no copia el extracto entero cada mes encima del anterior. Marca hasta qué fecha concilió, toma los movimientos desde ahí (y los dos días previos, por si algo llegó tarde), los cruza por número de operación para no contar dos veces el mismo, y si el banco anuló una operación, la anula también en su libro.

El capítulo 2 enseñó la marca de agua, la idempotencia y el problema de los borrados. El prompt pide exactamente eso, con números y con una forma de probarlo:

```
Contexto: plataforma descrita en el archivo de instrucciones. Python 3.12 y
duckdb con la versión de requirements.txt.

Escribe ingesta_pagos.py. Se corre sin argumentos en una carpeta con tienda.db
(SQLite, origen) y escribe en almacen.duckdb, tabla crudo.pagos.

1. Esquema explícito: pago_id INTEGER PRIMARY KEY, pedido_id INTEGER, metodo
   TEXT, monto DECIMAL(10,2), estado TEXT, pagado_en TIMESTAMP, todas NOT NULL,
   más _cargado_en TIMESTAMP. No uses CREATE TABLE AS SELECT.
2. Incremental: guarda la mayor pagado_en cargada en marca_de_agua_pagos.json.
   Lee del origen solo pagado_en >= marca - 1 día (margen para lo que llega
   tarde). Sin marca, lee todo.
3. Idempotente: escribe con INSERT ... ON CONFLICT (pago_id) DO UPDATE, dentro
   de una transacción. La marca se guarda solo después del COMMIT.
4. Borrados: el origen borra pagos de carritos abandonados. En cada corrida
   compara solo las claves (pago_id) y borra del almacén las que ya no existen.
5. Reintentos: 3 intentos con espera de 2, 4 y 8 s si el origen está bloqueado.
6. Al final imprime filas leídas, insertadas, actualizadas y borradas.

Pruebas (pytest, con una base creada por generar_tienda.py en una carpeta
temporal): dos corridas seguidas dejan el mismo conteo y la misma suma de
monto; después de generar_tienda.py --avanzar, conteo y suma iguales al
origen; una falla simulada entre el INSERT y el COMMIT deja el almacén y la
marca como estaban.
```

Los requisitos responden a fallas concretas. El esquema explícito evita que el asistente deje que el motor adivine los tipos (y que `monto` termine como texto si una fila viene rara). El margen de un día es la razón por la que la idempotencia no es opcional: si la corrida vuelve a leer las filas del día anterior, solo un `ON CONFLICT` por clave impide insertarlas otra vez. La marca guardada después del `COMMIT` hace que una corrida fallida se repita desde el mismo punto. Y la conciliación de claves es la respuesta barata al problema del capítulo 2: una marca de agua no ve los borrados, pero comparar 67.000 claves enteras cuesta menos de un segundo.

*Diagrama: **Una corrida idempotente de la ingesta de pagos.** Participantes arriba: el orquestador, la ingesta, la marca de agua, la base de la tienda, el almacén y el canal de alertas; el tiempo corre hacia abajo. ① El orquestador la lanza con un tiempo límite; ② y la ingesta lee hasta dónde llegó; ③ pide al origen los pagos desde la marca menos un día, con reintentos, y todas las claves; ④ dentro de una transacción fusiona por `pago_id` y borra las claves que ya no existen; ⑤ corre las pruebas; ⑥ confirma; ⑦ y recién entonces mueve la marca. ⑧ Si algo falla entre ③ y ⑥, deshace todo, no mueve la marca y avisa. A la derecha, las fases: leer, traer, todo o nada, y cerrar.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/14-prompts-datos-produccion.html#14-diagrama-2))

### Práctica (en la terminal): Pide la ingesta de pagos y córrela dos veces

Vas a pedirle a un asistente de código la ingesta de pagos, primero con el prompt corto de Martín y después con el prompt de esta sección, y a probar cada versión con un programa que no sabe cómo está escrita: la corre dos veces con los mismos datos, avanza un día en la base y vuelve a correrla, comparando siempre con el origen. Sirve cualquier asistente, también los gratuitos en el navegador (copias el código a un archivo). Trabaja en `~/datos-tienda`, con el entorno del capítulo 2 y `generar_tienda.py` en la carpeta.

Guarda este programa como `probar_ingesta.py`. Crea su propia base de prueba en `prueba_ingesta/`, así que no toca tu `tienda.db`:

```
"""Prueba una ingesta de pagos sin mirar su código: la corre dos veces, avanza un día y compara con el origen."""
import shutil
import sqlite3
import subprocess
import sys
from pathlib import Path

import duckdb

SCRIPT = Path(sys.argv[1] if len(sys.argv) > 1 else "ingesta_pagos.py").resolve()
PRUEBA = Path("prueba_ingesta")

def origen():
    con = sqlite3.connect(PRUEBA / "tienda.db")
    n, total = con.execute("SELECT count(*), round(sum(monto), 2) FROM pagos").fetchone()
    con.close()
    return n, total

def destino():
    con = duckdb.connect(str(PRUEBA / "almacen.duckdb"), read_only=True)
    n, distintos, total = con.execute(
        "SELECT count(*), count(DISTINCT pago_id), round(sum(monto), 2) FROM crudo.pagos").fetchall()[0]
    con.close()
    return n, distintos, float(total or 0)

def correr(paso):
    r = subprocess.run([sys.executable, str(SCRIPT)], cwd=PRUEBA, capture_output=True, text=True)
    if r.returncode != 0:
        print(f"{paso}: la ingesta terminó con error\n{r.stderr[-600:]}")
        return False
    return True

shutil.rmtree(PRUEBA, ignore_errors=True)
PRUEBA.mkdir()
subprocess.run([sys.executable, "generar_tienda.py", "--carpeta", str(PRUEBA)], check=True, capture_output=True)
fallas = 0
for paso in ["1.ª corrida", "2.ª corrida, mismos datos", "avanza un día", "otra vez, mismos datos"]:
    if paso == "avanza un día":
        subprocess.run([sys.executable, "generar_tienda.py", "--carpeta", str(PRUEBA), "--avanzar"],
                       check=True, capture_output=True)
    if not correr(paso):
        fallas += 1
        continue
    (n_o, t_o), (n_d, dist, t_d) = origen(), destino()
    ok = n_d == n_o and dist == n_o and abs(t_d - t_o) < 0.01
    fallas += not ok
    print(f"[{' ok ' if ok else 'MAL '}] {paso:26} origen {n_o} pagos, US$ {t_o:.2f} | "
          f"almacén {n_d} filas ({dist} distintas), US$ {t_d:.2f}")
print("\nLa ingesta se puede repetir sin dañar nada." if fallas == 0 else f"\n{fallas} paso(s) con diferencias.")
```

1. Pídele al asistente: «Escribe un script en Python, ingesta_pagos.py, que copie la tabla pagos de tienda.db (SQLite) a la tabla crudo.pagos de almacen.duckdb usando duckdb». Guarda la respuesta como `ingesta_pagos.py` y córrela con el probador:

```
# Windows
cd $HOME\datos-tienda
.venv\Scripts\activate
python probar_ingesta.py ingesta_pagos.py

# macOS y Linux
cd ~/datos-tienda
source .venv/bin/activate
python3 probar_ingesta.py ingesta_pagos.py
```

2. Anota en qué pasos dice `MAL`, cuántas filas tiene el almacén y si la suma cambió entre la primera y la segunda corrida.
3. En una conversación nueva, pega el archivo de instrucciones y el prompt de esta sección. Guarda la respuesta como `ingesta_pagos_v2.py` y córrela con `python probar_ingesta.py ingesta_pagos_v2.py` (o `python3` en macOS y Linux).
4. Si algún paso falla, devuélvele al asistente la salida del probador y pídele que corrija el script sin tocar el probador.

**Qué observar:** con el prompt corto, la primera corrida da «ok» (67.281 pagos, la misma suma que el origen) y la segunda ya no: el almacén tiene 134.562 filas y el total se duplica, porque el script inserta la tabla completa cada vez; si el asistente usó `CREATE OR REPLACE`, no duplica, pero recarga todo cada noche. Con el prompt completo, las cuatro líneas dan «ok» y el total se mantiene aunque corras el script diez veces. Un detalle que delata una ingesta a medias: si el script es incremental pero no concilia las claves, el paso «avanza un día» queda con una fila de más (67.643 contra 67.642), el pago de un carrito que el origen borró. El probador no sabe cómo está escrito el script: sirve igual para la versión de hoy y para la que genere el próximo asistente.

## Prompt para un modelo de dbt

> **Imagínalo así.** En una fábrica de alimentos, cada lote que sale lleva su ficha: ingredientes, de qué lotes vinieron, qué controles pasó y quién lo aprobó. Un lote sin ficha no sale, aunque se vea perfecto.

El capítulo 10 mostró que una transformación es código: versionada, probada y documentada. El prompt pide el modelo con su ficha completa:

```
Contexto: proyecto dbt en dbt/ con dbt-duckdb; staging ya existe (stg_pedidos,
stg_detalle_pedido, stg_productos).

Crea dos modelos:
1. marts/fct_ventas.sql: una fila por línea de pedido (grano: pedido_id + linea)
   con pedido_id, linea, cliente_id, producto_id, fecha (DATE de creado_en),
   estado, cantidad, precio_unitario y venta = cantidad * precio_unitario.
   Materialización incremental con unique_key [pedido_id, linea], que reprocesa
   los últimos 3 días para tomar los cambios de estado.
2. agregados/ventas_mensuales.sql: por mes de fecha, ventas_netas (suma de venta
   de los estados pagado, enviado y entregado) y pedidos (pedidos distintos).

En el YAML de cada modelo:
- contract: enforced: true, con el tipo de cada columna (venta DECIMAL(12,2)).
- Pruebas: unique y not_null en la clave; relationships de cliente_id con
  dim_clientes; accepted_values en estado con los seis estados del origen.
- Una prueba singular: ventas_netas de cada mes = pagos aprobados - reembolsados
  de los pedidos creados ese mes (tolerancia 0,01).
- description en cada modelo y cada columna; en ventas_netas, la definición
  del glosario. meta: dueno, sensibilidad (confidencial) y retencion (analitico).

Comprueba con: dbt build --select fct_ventas+ y muéstrame la salida. Las ventas
netas de octubre de 2026 con la base de semilla 42 deben dar 782785.77.
```

Tres pedidos de este prompt valen más que el resto. El grano escrito evita que el asistente arme la tabla de hechos al nivel de pedido y pierda las líneas (el error clásico del capítulo 5). El contrato hace que dbt falle si el modelo produce una columna con otro tipo, en lugar de propagar un `monto` en texto hacia el tablero. Y la cifra esperada al final convierte «parece que funciona» en una comprobación: si el asistente olvida el filtro de estados o suma los pagos sin restar los reembolsos, el número que muestra no es 782.785,77, y se nota en la primera ejecución.

## Prompt para la orquestación

> **Imagínalo así.** El jefe de turno de una planta no aprieta los botones de cada máquina: sabe en qué orden van, cuánto debería tardar cada una, a quién llamar si una se traba y cómo volver a pasar el lote del martes si salió mal, sin repetir el del lunes.

El capítulo 9 convirtió los scripts de Natalia en un DAG de Airflow con reintentos, tiempos máximos y un límite de extracciones contra la base de Diego. El prompt fija ese grafo y, sobre todo, lo que pasa cuando algo falla:

```
Con Airflow (o Dagster: dilo antes de empezar), arma el DAG diario de la
plataforma:
ingesta_pagos, ingesta_pedidos -> dbt build (staging, marts, agregados)
-> publicar el tablero.

1. Particiones diarias desde 2026-01-01. Cada ejecución procesa su día; un
   reproceso (backfill) de un rango corre los días en orden, de a 3 a la vez,
   y cada día da el mismo resultado si se repite.
2. Reintentos: 2 por tarea, con espera exponencial desde 30 s. Las extracciones
   contra la base de la tienda, de a una por vez (un pool de 1).
3. Tiempos límite: 30 min por tarea; si a las 7:00 el tablero no está
   publicado, alerta.
4. Si una tarea falla, las que dependen de ella no corren y el tablero conserva
   el dato de ayer con un aviso de frescura.
5. Alertas al canal del equipo: falla definitiva, tiempo límite superado, o
   ventas del día fuera de ±50 % del promedio de los 7 días anteriores. Cada
   alerta nombra la tarea, la partición y el enlace a los registros.
6. Programación: todos los días a las 2:00, hora de la tienda.

Pruebas: una ingesta que falla dos veces y funciona a la tercera termina bien;
una falla en dbt no ejecuta la actualización del tablero; el reproceso de
octubre deja ventas_mensuales de octubre en 782785.77.
```

El punto 4 es el que más se olvida y el que más protege: sin él, una falla a medias publica un tablero con las ventas de un día a la mitad, y Elena las lee el lunes en el comité. Una cifra vieja con un aviso es mejor que una cifra nueva equivocada.

## Prompt para el gobierno

> **Imagínalo así.** Cuando una biblioteca recibe un libro nuevo, no lo pone en el estante y después ve. Antes lo cataloga, le asigna sección, decide si se presta o se consulta en sala y anota de quién fue la donación. Catalogar después de un año de préstamos es mucho más difícil.

Los capítulos 11 y 12 mostraron que retención, clasificación y linaje cuestan poco el primer día y mucho después. El prompt los pide junto con la tabla, no como una tarea pendiente:

```
Para cada tabla nueva que crees en este cambio (crudo.pagos, fct_ventas,
ventas_mensuales):

1. Clasificación: en el YAML de dbt, meta.sensibilidad por columna con los
   niveles del archivo de instrucciones. monto y metodo: confidencial. Si una
   columna contiene nombre, email o algo que identifique a un cliente, márcala
   personal y avísame antes de seguir.
2. Retención: agrega su entrada a retencion.yml (crudo.pagos: tipo auditoria,
   vence 10y; fct_ventas: analitico, caliente 90d, tibio 365d, vence 3y,
   al_vencer agregar_mensual).
3. Dueño: meta.dueno y meta.custodio en cada modelo.
4. Linaje: activa la integración de OpenLineage de dbt y del orquestador para
   que cada corrida emita sus entradas y salidas. Muestra el evento de una
   corrida de prueba.
5. Borrado a pedido: si la tabla tiene cliente_id, confirma que el trabajo de
   borrado del capítulo 11 la encuentra (agrégala a su lista si no).

Comprueba con un script que falle si alguna tabla del proyecto no tiene
entrada en retencion.yml o tiene columnas sin sensibilidad.
```

El último pedido convierte las reglas en una prueba: un script que recorre el proyecto y falla si una tabla no tiene retención o una columna no tiene sensibilidad. Esa prueba corre en la integración continua (los fundamentos están en [DevOps](https://aaramirez.github.io/devops/temario.html)) y hace que la regla se cumpla sin depender de la memoria de nadie, la idea del gobierno federado del capítulo 12.

## Revisar lo generado: la lista de criterios de producción

Un prompt completo sube mucho la probabilidad de recibir lo que pediste, pero no la lleva a uno. El asistente puede cumplir nueve requisitos y saltarse el décimo con la misma seguridad, o escribir una prueba que no prueba nada. Por eso lo generado se revisa con una lista, y cada punto tiene una forma de comprobarlo que no depende de leer todo el código.

*Diagrama: **Del prompt a la evidencia.** Cada fila es una pieza con su color: ingesta, modelo de dbt, orquestación y gobierno. A la izquierda, el requisito central del prompt; al centro, la prueba o el comando que lo comprueba; a la derecha, la evidencia que debe quedar (cuatro «ok» del probador, una prueba de unicidad que falla a propósito, una alerta de prueba, la tabla en `retencion.yml`). Una fila sin evidencia es un requisito que nadie verificó.* ([ver el diagrama](https://aaramirez.github.io/ingenieria-de-datos/14-prompts-datos-produccion.html#14-diagrama-3))

| Pieza | Qué se revisa | Cómo se comprueba |
|---|---|---|
| Ingesta | Esquema explícito, marca con margen, MERGE por clave, transacción, borrados | `probar_ingesta.py` con cuatro «ok»; buscar `ON CONFLICT` y que la marca se guarde después del `COMMIT` |
| Modelo de dbt | Grano, contrato, pruebas, conciliación, descripciones | `dbt build` con un pedido duplicado a propósito: debe fallar `unique` y no construirse lo de abajo |
| Cifra | La definición del glosario | Ventas netas de octubre con semilla 42 = 782.785,77 |
| Orquestación | Dependencias, reintentos, tiempos, alertas, reproceso | Romper una tarea: no corre lo que depende de ella y llega una alerta; reprocesar octubre da la misma cifra |
| Gobierno | Clasificación, retención, dueño, linaje | El script de verificación pasa; la tabla aparece en el catálogo y en el linaje |
| Dependencias | Versiones fijadas | Buscar cada paquete nuevo en `requirements.txt` con su versión |

Dos señales de alarma en lo generado: pruebas que se conectan a la base real de la tienda (lentas, frágiles y peligrosas: el archivo de instrucciones dice que se usan datos de `generar_tienda.py`) y pruebas que solo verifican que la función «devuelve algo». Una prueba útil fija una entrada y un resultado exacto, como el conteo y la suma del origen. Cuando algo falla, lo eficiente no es corregirlo a mano: se le devuelve al asistente la salida de la prueba y se le pide que corrija el código sin tocar las pruebas.

> **Laboratorio interactivo: Arma el prompt por piezas**
>
> Empieza con el prompt corto y activa los criterios uno por uno: incremental, idempotente, borrados, reintentos, particiones, pruebas, alertas y gobierno. Mira cómo crece el prompt, qué líneas aparecen en el código que genera el asistente, qué pruebas vienen con él y cuáles de las seis garantías de producción se cumplen. Prueba combinaciones a medias, como incremental sin idempotencia.
>
> Se usa en la página: https://aaramirez.github.io/ingenieria-de-datos/14-prompts-datos-produccion.html#14-lab-2

> **En la práctica.** **La ingesta de pagos, segunda vuelta.** Con el archivo de instrucciones y el prompt de la ingesta, el asistente de Martín entregó un script que pasó tres de los cuatro pasos del probador. Falló en «avanza un día»: una fila de más. Había implementado la marca de agua y el `ON CONFLICT`, pero leyó «compara las claves» como «compara las claves de las filas leídas», es decir, solo las del último día, y el pago borrado era de un carrito de enero. Martín le devolvió la salida del probador; la corrección tomó dos minutos. Natalia agregó al archivo de instrucciones una línea: «la conciliación de borrados compara contra todas las claves del origen, no solo las de la ventana».

## La idea clave

Un pipeline no está listo porque corrió una vez. Está listo cuando se puede correr dos veces sin dañar nada (marca de agua con margen, escritura por clave, transacción y borrados conciliados), cuando sus pruebas detienen un dato malo antes del tablero, cuando el orquestador lo reintenta, lo reprocesa y avisa si falla, y cuando nace con su clasificación, su retención y su linaje. El asistente construye lo que se le pide: se le pide por escrito, con un archivo de instrucciones, un prompt por pieza y un probador que cualquier versión del código debe pasar.

## Pruébate

### Pruébate

- **¿Por qué el script de Martín pasó la primera prueba y falló la segunda?**
  Respuesta: Porque insertaba la tabla completa en cada corrida: la primera vez el almacén queda igual al origen, la segunda duplica todo. La falta de idempotencia solo se nota al repetir.
- **Si la ingesta lee desde la marca de agua menos un día, ¿por qué necesita además escribir con `ON CONFLICT` por clave?**
  Respuesta: Porque el margen vuelve a leer filas que ya se cargaron; sin fusionar por clave, se insertarían otra vez.
- **¿Por qué la marca de agua se guarda después del `COMMIT` y no antes?**
  Respuesta: Para que una corrida que falla a mitad no avance la marca: la siguiente vuelve a leer desde el mismo punto y no se pierde nada.
- **¿Qué detecta el paso «avanza un día» del probador que no detectan las dos primeras corridas?**
  Respuesta: Los cambios del origen entre corridas, en particular los borrados físicos que una marca de agua no ve.
- **¿Para qué sirve pedir en el prompt de dbt la cifra esperada de las ventas netas de octubre?**
  Respuesta: Para convertir «parece que funciona» en una comprobación exacta: un filtro de estados olvidado o los reembolsos sin restar dan otra cifra en la primera ejecución.
- **¿Por qué el prompt de orquestación pide que el tablero conserve el dato de ayer cuando algo falla?**
  Respuesta: Porque una cifra vieja con aviso de frescura es mejor que una cifra nueva equivocada que alguien presenta en un comité.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre la idempotencia y la semántica de «exactamente una vez» en un sistema de streaming?
   Pista: busca «idempotent producer exactly-once semantics».
2. ¿Qué es el modo `merge` frente a `delete+insert` en los modelos incrementales de dbt, y qué motores admiten cada uno?
3. ¿Cómo se escribe una prueba basada en propiedades (*property-based testing*) para un pipeline de datos, y qué bibliotecas de Python la permiten?
   Pista: busca «Hypothesis property-based testing data pipeline».
4. ¿Qué es un contrato de datos según el estándar abierto Open Data Contract Standard y qué campos define?
5. ¿Cómo se evalúa la calidad del código que genera un asistente de IA con un conjunto de pruebas fijo, y qué es un *benchmark* como SWE-bench?

## Para saber más

### Para saber más

- [AGENTS.md](https://agents.md/) · el formato abierto de archivo de instrucciones para asistentes de código, en inglés
- [dbt: contratos de modelos](https://docs.getdbt.com/docs/mesh/govern/model-contracts) · documentación oficial, en inglés
- [DuckDB: INSERT ... ON CONFLICT](https://duckdb.org/docs/stable/sql/statements/insert.html) · la escritura idempotente de la práctica, en inglés
- [Ingeniería de software](https://aaramirez.github.io/desarrollo-de-aplicaciones/temario.html) · el método general del archivo de instrucciones y de programar con IA, curso del sitio
