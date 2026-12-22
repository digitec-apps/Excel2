# Excel 2 de WinSofys — Reglas del proceso

El Excel 2 no es solo un fichero: es la salida de un proceso que lee los **maestros de WinSofys** (proveedores, clientes,
artículos, pedidos…) para decidir qué se pone en él. [ESPECIFICACION.md](ESPECIFICACION.md) dice **cómo es el fichero**; este
documento dice **cómo hay que usar los maestros y los datos** antes de escribirlo, y lo que WinSofys espera al importar o exportar.

Vale para **cualquier proyecto que use WinSofys con IA**: lectura de facturas y albaranes de proveedor, pedidos por WhatsApp,
pedidos manuscritos, respuestas a consultas… genere o no un Excel 2, en cuanto lea un maestro de WinSofys. Lo normal es que
vengan de Sofys (Abelardo, Rosario, Gloria).

- **Al empezar un proyecto nuevo que use Excel 2 o los maestros de WinSofys, se lee este documento**, igual que la especificación.
- Una regla que solo afecta a un cliente no va aquí: va en su módulo de `digitec-apps/apps`.
- Cada regla nueva lleva fecha y quién la pidió, y una fila en el registro del final. Lo más reciente, arriba del registro.
- Estas reglas no cambian columnas: no suben la versión del formato.

## 1. Maestros

### 1.1 Proveedores bloqueados: `BLQPRO = S`

En el maestro de proveedores (`PRO.csv`), un proveedor con la columna **`BLQPRO` = `S`** está bloqueado y, **al importar y en los
pedidos**, no se usa para nada: se trata como si no estuviera en el maestro (alcance exacto, más abajo).

- No sirve para identificar al proveedor de un documento ni se propone como candidato, aunque coincidan el CIF o el nombre.
  Si el único que encaja es uno bloqueado, el proveedor queda sin identificar: `CODPRO` = `9999`, como dice la especificación.
- Tampoco se usan sus referencias de proveedor (`PRM.csv`) ni sus pedidos pendientes (`PEDPRO`).
- **Artículos**: un artículo que solo vende un proveedor bloqueado (todos sus proveedores están bloqueados) **tampoco se usa**: no se
  propone al leer facturas o albaranes de proveedor ni **se ofrece al cliente en los pedidos** (WhatsApp, correo…). Si también lo vende
  otro proveedor no bloqueado, sigue disponible, con las referencias de ese otro. (Pendiente de concretar con JP de dónde se saca el
  proveedor de un artículo: proveedor habitual de la ficha, `PROART`, referencias de proveedor, `PRM`, o los dos.)
- **La columna no es obligatoria**: si el maestro no trae `BLQPRO`, no hay bloqueados y se usa todo como siempre, sin aviso.
- **Dónde se aplica**: al importar facturas y albaranes de proveedor (Excel 2) y en los **pedidos de cliente en tiempo real**
  (WhatsApp, correo o lo que sea), también al ofrecer artículos. Si Alabau importa un día facturas o albaranes de proveedor, se aplica.
- **Dónde no: paneles de ventas, históricos, analítica y consultas.** Ahí los bloqueados siguen saliendo como cualquier otro (p. ej. el
  histórico de compras del panel de Alabau o las consultas de ventas de Dulmont).
- Sofys (Rosario) va a quitar los bloqueados del maestro que se exporta, pero **el filtro se aplica igualmente**, por si alguno
  sigue llegando.

### 1.2 Clientes bloqueados: `BLQ = S`

En el maestro de clientes (`CLI.csv`), la columna **`BLQ`** dice si el cliente está bloqueado (Rosario la añadió el 17-12-2026):

| `BLQ` | Significa | En pedidos |
|---|---|---|
| 22-12-2026 | 2.1 cambiada: en Digitec Media, Tech Data siempre al proveedor `75`, también con ISP; el `864` está bloqueado y ya no se usa. Sustituye a la del 19-12-2026 | JP; chat «Digitec Media - General» |
| 19-12-2026 | 2.1 Digitec Media: factura de Tech Data con parte de ISP y parte con IVA, partida en dos, ISP al proveedor `864` y el resto al `75` | Abelardo y Gloria (Sofys), por correo a JP; chat «Digitec Media - General» |
| `S` | Bloqueado | **No puede pedir**: se trata como si no estuviera en el maestro |
| `A` | Con avisos | **Sí puede pedir**, como cualquier otro |
| `N` o vacío | Normal | Sí puede pedir |

- Un cliente con `BLQ = S` no sirve para identificar al cliente de un pedido ni se propone como candidato, aunque coincidan el
  nombre, el CIF o la población. Si el único que encaja es uno bloqueado, el cliente queda sin identificar: `CODCLI` = `9999`,
  como dice la especificación.
- **Pedidos por teléfono** (WhatsApp, voz): si la persona que escribe está autorizada (`CLP.csv`) solo para clientes bloqueados,
  no se le toma el pedido; se le dice que no puede hacerlo por ahí y que llame a la empresa.
- **La columna no es obligatoria**: si el maestro no trae `BLQ`, no hay bloqueados y se usa todo como siempre, sin aviso.
- **Dónde se aplica y dónde no**: igual que la 1.1. Sí en los pedidos de cliente (WhatsApp, correo, manuscritos…) y al importar;
  no en paneles de ventas, históricos, analítica ni consultas, donde el cliente bloqueado sale como cualquier otro.

## 2. Reglas de una empresa sin módulo en `apps`

Las reglas de un solo cliente van en su módulo de `digitec-apps/apps`. Las empresas que no tienen módulo allí (sus facturas se
procesan fuera de la plataforma) llevan sus reglas aquí, cada una con el nombre de la empresa en el título.

### 2.1 Digitec Media: Tech Data va siempre al proveedor 75

En el WinSofys de **Digitec Media**, todas las facturas de Tech Data van con `CODPRO` = **`75`** (TECH DATA ESPAÑA, S.L.U.), también
las que llevan una parte o la totalidad con **inversión del sujeto pasivo** (ISP). No se parten en dos.

- El proveedor `864` (TECH DATA ESPAÑA S.L. UNIP) está bloqueado en WinSofys (`BLQPRO` = S) y no se usa (regla 1.1).
- Esto sustituye a la versión del 19-12-2026, que mandaba la parte con ISP al `864` y la parte con IVA al `75`. Las facturas de
  agosto y septiembre de 2026 que Sofys metió a mano en el `864` se quedan como están.
- Cada línea lleva su `TIPOIVA` (0 en las de ISP), y en `OBSERVACIONES` se dice qué parte va con ISP.

## Registro

| Fecha | Regla | Pedido por |
|---|---|---|
| 17-12-2026 | 1.2 Clientes con `BLQ = S` en `CLI.csv`: no pueden pedir (`A` = con avisos, sí pueden) | JP (chat de Utilpérez, Desarrollo IA), con la columna de Rosario |
| 16-12-2026 | 1.1 Artículos que solo vende un proveedor bloqueado: no se usan ni se ofrecen en pedidos | JP (mismo chat) |
| 16-12-2026 | 1.1 Alcance: solo importación (Excel 2) y pedidos; no paneles, históricos, analítica ni consultas | JP (mismo chat) |
| 16-12-2026 | 1.1 Aclaraciones: `BLQPRO` no es obligatoria; los artículos no se quitan, solo lo del proveedor bloqueado | JP (mismo chat) |
| 16-12-2026 | 1.1 Aclaración: no se aplica a paneles que solo muestran información | JP (mismo chat) |
| 16-12-2026 | 1.1 Proveedores con `BLQPRO = S`: no se usan para nada (si solo encaja uno bloqueado, `9999`; tampoco sus referencias ni pedidos pendientes) | JP (chat «Excel2», Desarrollo IA; confirmado el mismo día) |
