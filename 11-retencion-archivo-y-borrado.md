---
titulo: "Retención, archivo y borrado"
curso: "Ingeniería de datos"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/ingenieria-de-datos/11-retencion-archivo-y-borrado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
