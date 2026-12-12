---
titulo: "Tabla de contenido"
curso: "Ingeniería de datos"
url: https://aaramirez.github.io/ingenieria-de-datos/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
