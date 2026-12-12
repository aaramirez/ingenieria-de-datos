---
titulo: "Calidad, linaje y gobierno de datos"
curso: "Ingeniería de datos"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/ingenieria-de-datos/12-calidad-linaje-y-gobierno.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
