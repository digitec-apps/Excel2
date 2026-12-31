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
- **Los cambios que pide Sofys (Abelardo, Rosario, Gloria) se hacen y se activan directamente**, sin preguntar antes si WinSofys ya los
  lee ni esperar su confirmación (JP, 28-12-2026). Se les avisa de lo que ha cambiado.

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

### 2.1 Digitec Media: facturas de Tech Data con inversión del sujeto pasivo

En el WinSofys de **Digitec Media**, Tech Data tiene **dos códigos de proveedor**: **`75`** (TECH DATA ESPAÑA, S.L.U.) para lo que
lleva IVA normal y **`864`** (TECH DATA ESPAÑA S.L. UNIP) para lo que va con **inversión del sujeto pasivo** (ISP).

- Cuando una factura de Tech Data tiene **una parte con ISP y otra con IVA**, en el Excel 2 salen **dos facturas**: una con
  `CODPRO` = `864` con las líneas de ISP y otra con `CODPRO` = `75` con las líneas con IVA.
- Las dos llevan el mismo `NUMFACPROVEEDOR`, la misma fecha y la misma `CARPETA`, y cada una su número IA (`NUMFACCAB`).
  `BASE_IMPONIBLE`, `CUOTA_IVA` y `TOTAL` son los de su parte; entre las dos suman los de la factura.
- El proveedor `864` estuvo bloqueado (`BLQPRO` = S) hasta el 23-12-2026; Sofys lo desbloqueó para esto.
- El canon LPI (copyright fee) va con su artículo, en la parte que le toque a ese artículo.
- En `OBSERVACIONES` de cada una se dice que es una factura partida y el número IA de la otra parte.
- Si **toda** la factura es de ISP, va entera al `864`. Así las metió Sofys en agosto y septiembre de 2026 (8283639475, 8284023162,
  8284704564 y el abono 8284874064).
- Ejemplo en WinSofys: la factura 8283639483 del 06-08-2026 está en el registro 2601017 (proveedor 864, 771,59) y en el registro
  2601016 (proveedor 75, 22,05).

### 2.2 Digitec Media: facturas de Esprinet con y sin IVA

Igual que Tech Data (2.1), Esprinet tiene **dos códigos** en el WinSofys de **Digitec Media**, los dos con el CIF B84443985: **`279`** para
lo que lleva IVA y **`131`** para lo que va **sin IVA** (inversión del sujeto pasivo, ISP; en la factura, código de IVA `RC`).

- Factura **toda sin IVA**: entera al `131`. Factura **toda con IVA**: entera al `279`.
- Factura **mixta**: sale partida en **dos facturas**, con las líneas `RC` al `131` y las demás al `279`, y las mismas condiciones que en la
  2.1 (mismo `NUMFACPROVEEDOR`, fecha y `CARPETA`; un número IA cada una; importes de su parte; aviso en `OBSERVACIONES`). El canon LPI va
  con su artículo.
- `IVA_PROVEEDOR` es `N` en la del `131` y `S` en la del `279`.
- El `131` tiene `BLQPRO` = A (con avisos: «USAR SÓLO PARA FACTURAS SIN IVA (PORTÁTILES)»), no S: se puede usar.
- Ejemplo en WinSofys: la factura M026029308 del 12-06-2026 está en el registro 2600802 (proveedor 131, 575,02) y en el registro
  2600803 (proveedor 279, 84,00).

### 2.3 Digitec Media, Sofys e Itelinova: `HORATECS` y `HORATECD`

Son las horas de técnico, y **solo las usan estas tres empresas** (en sus WinSofys y en las facturas que se hacen entre ellas). En los
demás clientes esta regla no existe.

- **Siempre que en una línea aparezca `HORATECS` o `HORATECD`, `CODART` es ese código**, en la columna del código o al principio del
  texto, aunque la descripción de la factura no se parezca a la de la ficha del artículo y aunque el artículo no venga en el maestro.
  Nunca `-` ni otro artículo parecido.
- **`DESCRIPCION` y `TEXTO_LEIDO` son los de la factura** (el trabajo hecho, sin el código delante), nunca la descripción de la ficha.
- Ejemplo: `HORATECS REVISIÓN Y MANTENIMIENTO SERVIDOR` → `CODART` = `HORATECS`, `DESCRIPCION` = `REVISIÓN Y MANTENIMIENTO SERVIDOR`.
- En Sofys lo aplica su módulo desde la 1.2.9. Digitec Media e Itelinova no tienen módulo: lo aplica quien prepare el Excel 2.

### 2.4 Digitec Media: facturas de proveedores no nacionales

Criterios de Gloria (Sofys) al revisar las de octubre y noviembre de 2026.

- **Manda el CIF de la factura, no el nombre.** Si el CIF de la factura no es el de la ficha, no es ese proveedor: es uno nuevo con
  ese CIF (la misma empresa puede facturar desde varias sucursales). `CODPRO` = `9999` y aviso en `OBSERVACIONES`.
  Ejemplo: Shenzhenshinanshanqu… con `N0288201G` no es el `329` (`FR52982062416`).
- **Comunitario que cobra IVA español → gasto** (`TIPO` = `GAS`, por el total con IVA). Ejemplo: Apple Distribution International.
- **Inversión del sujeto pasivo → `TIPO_PROVEEDOR` = `X`**, IVA no, moneda euro. Hay que leer el texto de la factura para saber si es comunitario,
  extracomunitario o de inversión. Ejemplos: `632` Hong Kong Ugreen, `871` Shenzhen Huajianli, `864` Tech Data y `131` Esprinet.
- **Facturas en dólares → extracomunitario**, con el importe en euros que se cobró en la tarjeta o PayPal. Ejemplo: `427` JetBackup.
- **Comunitario sin CIF en la factura**: se busca el CIF en internet. Si aparece, se usa y se dice en `OBSERVACIONES`; si no, va como gasto.
- **Lo que no pone «Factura» no se mete como factura: es gasto.** Recibos y notas de crédito de vendedores de Amazon (DHBTECH, CHLABS).
  Si la nota de crédito anula una factura del mismo vendedor, la factura va también a gasto, para que las dos queden a 0.
- **Factura de un vendedor chino sin CIF**: sí se mete como factura; proveedor extranjero, IVA no, moneda euro y CIF en blanco.
- **El alta de los proveedores nuevos la hace WinSofys al importar** (JP, 30-12-2026), no JP a mano. Sale de la cabecera: `CODPRO` = `9999` con
  `PROVEEDOR_LEIDO`, `NIF_LEIDO`, `TIPO_PROVEEDOR` e `IVA_PROVEEDOR`. Por eso `PROVEEDOR_LEIDO` lleva **solo el nombre**, sin aclaraciones
  («vendedor de Amazon» va en `OBSERVACIONES`), igual en todas las facturas del mismo proveedor.
- **Número de factura**: si la factura trae un número, se pone aunque la plantilla del vendedor esté mal rellenada, sin el «e.g.» de delante
  (`e.g.INV-ES-09565006-2026-50303` → `INV-ES-09565006-2026-50303`; Gloria, 30-12-2026), y se dice en `OBSERVACIONES`.

## Registro

| Fecha | Regla | Pedido por |
|---|---|---|
| 30-12-2026 | 2.4 El alta de proveedores nuevos la hace la importación de WinSofys; `PROVEEDOR_LEIDO`, solo el nombre | JP; chat «Digitec Media - General» |
| 30-12-2026 | 2.4 Digitec Media: facturas de proveedores no nacionales (manda el CIF de la factura, comunitario con IVA a gasto, inversión del sujeto pasivo `X`, recibos y notas de crédito a gasto…) | Gloria (Sofys), correo «RE: FACTURAS DIGITEC» del 29-12-2026; chat «Digitec Media - General» |
| 28-12-2026 | Los cambios que pide Sofys se hacen y se activan sin esperar confirmación | JP; chat «Digitec Media - General» |
| 28-12-2026 | 2.3 Digitec Media, Sofys e Itelinova: `HORATECS` y `HORATECD`, siempre con su código y con la descripción de la factura; solo las usan esas tres empresas | JP, por el correo de Gloria del 28-12 (factura 2601810); chat «Digitec Media - General» |
| 25-12-2026 | 2.2 Digitec Media: Esprinet sin IVA (ISP) al proveedor `131` y con IVA al `279`; las mixtas, partidas en dos | JP, por el aviso de la ficha del 131 en WinSofys; chat «Digitec Media - General» |
| 23-12-2026 | 2.1 vuelve a la versión del 19-12-2026: la parte con ISP de Tech Data al proveedor `864` (desbloqueado) y la parte con IVA al `75`. Anula el cambio del 22-12-2026, que fue un malentendido | Gloria (Sofys) a JP; chat «Digitec Media - General» |
| 22-12-2026 | 2.1 cambiada: en Digitec Media, Tech Data siempre al proveedor `75`, también con ISP; el `864` está bloqueado y ya no se usa. Sustituye a la del 19-12-2026 | JP; chat «Digitec Media - General» |
| 19-12-2026 | 2.1 Digitec Media: factura de Tech Data con parte de ISP y parte con IVA, partida en dos, ISP al proveedor `864` y el resto al `75` | Abelardo y Gloria (Sofys), por correo a JP; chat «Digitec Media - General» |
| 17-12-2026 | 1.2 Clientes con `BLQ = S` en `CLI.csv`: no pueden pedir (`A` = con avisos, sí pueden) | JP (chat de Utilpérez, Desarrollo IA), con la columna de Rosario |
| 16-12-2026 | 1.1 Artículos que solo vende un proveedor bloqueado: no se usan ni se ofrecen en pedidos | JP (mismo chat) |
| 16-12-2026 | 1.1 Alcance: solo importación (Excel 2) y pedidos; no paneles, históricos, analítica ni consultas | JP (mismo chat) |
| 16-12-2026 | 1.1 Aclaraciones: `BLQPRO` no es obligatoria; los artículos no se quitan, solo lo del proveedor bloqueado | JP (mismo chat) |
| 16-12-2026 | 1.1 Aclaración: no se aplica a paneles que solo muestran información | JP (mismo chat) |
| 16-12-2026 | 1.1 Proveedores con `BLQPRO = S`: no se usan para nada (si solo encaja uno bloqueado, `9999`; tampoco sus referencias ni pedidos pendientes) | JP (chat «Excel2», Desarrollo IA; confirmado el mismo día) |
