---
titulo: "Transformación con dbt y pruebas de datos"
curso: "Ingeniería de datos"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/ingenieria-de-datos/10-transformacion-con-dbt.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
