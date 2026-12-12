---
titulo: "Prompts para generar pipelines de producción"
curso: "Ingeniería de datos"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/ingenieria-de-datos/14-prompts-datos-produccion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
