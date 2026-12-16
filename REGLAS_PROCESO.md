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

## Registro

| Fecha | Regla | Pedido por |
|---|---|---|
| 16-12-2026 | 1.1 Artículos que solo vende un proveedor bloqueado: no se usan ni se ofrecen en pedidos | JP (mismo chat) |
| 16-12-2026 | 1.1 Alcance: solo importación (Excel 2) y pedidos; no paneles, históricos, analítica ni consultas | JP (mismo chat) |
| 16-12-2026 | 1.1 Aclaraciones: `BLQPRO` no es obligatoria; los artículos no se quitan, solo lo del proveedor bloqueado | JP (mismo chat) |
| 16-12-2026 | 1.1 Aclaración: no se aplica a paneles que solo muestran información | JP (mismo chat) |
| 16-12-2026 | 1.1 Proveedores con `BLQPRO = S`: no se usan para nada (si solo encaja uno bloqueado, `9999`; tampoco sus referencias ni pedidos pendientes) | JP (chat «Excel2», Desarrollo IA; confirmado el mismo día) |
