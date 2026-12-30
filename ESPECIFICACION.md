# Excel 2 de WinSofys — Especificación

**Versión vigente: 1.14 (30-12-2026).** Historial en [CAMBIOS.md](CAMBIOS.md). Ejemplos: [ejemplo/Excel2_ejemplo.xlsx](ejemplo/Excel2_ejemplo.xlsx)
(facturas de proveedor, CFP) y [ejemplo/Excel2_ejemplo_CAP.xlsx](ejemplo/Excel2_ejemplo_CAP.xlsx) (albaranes de proveedor, CAP).

El Excel 2 es el formato con el que las aplicaciones de Digitec Media (apps.digitecmedia.com) entregan documentos leídos con IA a
WinSofys. Lo acordaron Digitec Media y Sofys (Rosario, Abelardo) el 16-11-2026. Es una estructura común para todos los documentos y
clientes: **cada cliente se adapta en la lectura de Sofys, no en el fichero**. Hoy lo escriben `apps/core/winsofys.php` del
repositorio `digitec-apps/apps` (Sofys con CFP, Dulmont con CAP) y, con su escritor propio, Utilpérez (ver «Excepción: Utilpérez»).

## 1. El fichero (lote)

- Un `.xlsx` es un **lote**: uno o varios documentos. Dos hojas, en este orden: **`Cabecera`** (una fila por documento) y
  **`Detalle`** (una fila por línea). Fila 1 de cada hoja = títulos (en negrita, fija, con filtro). Se enlazan por el nº del documento.
- **Nombre**: `<TIPO>-AAAAMMDD-HHMMSS.xlsx`, con guion, por la fecha y hora de escritura (p. ej. `CFP-20261209-182203.xlsx`). Si ya
  existe, `-2`, `-3`… Nunca se reutiliza un nombre.
- **Dónde**: el agente lo deja en `<sofysdat>\FICHEROS_IA\EXCEL` del servidor del cliente, escrito con nombre temporal
  (`.<nombre>.tmp`) y renombrado al final: el `.xlsx` solo aparece completo. Los originales van a `<sofysdat>\FICHEROS_IA\DOCUMENTOS`
  **antes** que el lote que los nombra.
- **Importado**: WinSofys renombra el lote a **`BAK<nombre>`** (p. ej. `BAKCFP-20261209-182203.xlsx`) en la misma carpeta. También se
  reconoce `_BAK_<nombre>` (lo acordado al principio).
- **Sustitución**: un documento que se vuelve a mandar (reprocesado o corregido) conserva su número `IA-…` y sale en un **lote
  nuevo**; WinSofys lo trata como sustitución del anterior.
- **Cambios de formato**: solo para los lotes nuevos. Los que ya están en `FICHEROS_IA\EXCEL` no se tocan nunca.

## 2. Tipos de documento

| Tipo (prefijo del lote) | Documento | SERIE | Lado | Quién lo usa |
|---|---|---|---|---|
| `CRC` | Presupuesto de cliente | PRE | cliente | — |
| `CPC` | Pedido de cliente | PEI | cliente | Utilpérez (con su formato propio y prefijo `PEI-`, ver abajo) |
| `CAC` | Albarán de cliente | ALB | cliente | — |
| `CFC` | Factura de cliente | FAC | cliente | — |
| `CRP` | Presupuesto de proveedor | PRE | proveedor | — |
| `CPP` | Pedido de proveedor | PEI | proveedor | — |
| **`CAP`** | **Albarán de proveedor** | ALB | proveedor | **Dulmont** |
| **`CFP`** | **Factura de proveedor** (también gastos y tickets) | FAC | proveedor | **Sofys** |

Títulos que dependen del tipo (misma posición, distinto nombre):

| Columna base | Cliente (y sin tipo) | Proveedor | CFP | CAP |
|---|---|---|---|---|
| nº de documento IA | `NUMPED` | `NUMPED` | **`NUMFAC`** | **`NUMALB`** |
| código del tercero | `CODCLI` | **`CODPRO`** | `CODPRO` | `CODPRO` |
| nombre leído | `CLIENTE_LEIDO` | **`PROVEEDOR_LEIDO`** | `PROVEEDOR_LEIDO` | `PROVEEDOR_LEIDO` |
| nº del documento del tercero | `NUMHOJA` | `NUMHOJA` | **`NUMFACPROVEEDOR`** | **`NUMALBPROVEEDOR`** |

Y las **tres primeras columnas llevan el nombre de su hoja**: `CAB` en Cabecera y `DET` en Detalle → `SERIECAB`, `NUMFACCAB`,
`FECHACAB` / `SERIEDET`, `NUMFACDET`, `FECHADET` (en CAP `NUMALBCAB` / `NUMALBDET`; sin tipo `NUMPEDCAB` / `NUMPEDDET`).

## 3. Formatos

- **Fechas** (`FECHA…`, `CADUPROVEED`): celda de fecha de Excel, formato `dd/mm/aaaa`.
- **Números** (cantidades, precios, importes, %, NOTA, LINEA): celda numérica, punto decimal interno, sin símbolo de moneda ni
  separador de miles; sin redondeo forzado (precios calculados, hasta 4 decimales). `DTO` y `TIPOIVA` en % (12.5 = 12,5 %).
- **Textos**: celda de texto. Los **códigos** (CODART, CODPRO, CODCLI, NUMPED…) siempre como texto: conservan ceros a la izquierda y
  puntos (`0191010300305`, `0202`). Saltos de línea dentro de un texto se cambian por espacios.
- **Tamaño máximo de los textos** (1.12): WinSofys no importa una línea cuya descripción no quepa en su campo.
  - **`DESCRIPCION` y `TEXTO_LEIDO`: 65 caracteres.** Si el texto es más largo, **no se recorta: se trocea en varias líneas**, cortando
    entre palabras. La primera lleva el artículo, la cantidad, el precio y todo lo demás; las siguientes, artículo `-`, el resto del
    texto y 0 en CANTIDAD, PRECIO y DTO. `LINEA` sigue de 10 en 10.
  - `NUMFACPROVEEDOR` (`NUMALBPROVEEDOR`, `NUMHOJA`): 30. `LOTEPROVEED`: 40. Se recortan y el valor completo va en OBSERVACIONES.
  - `CODART`: 15. No se recorta nunca, porque un código cortado es otro código.
  - El 65 lo ha fijado Abelardo; los demás salen de los campos de la base de WinSofys de Digitec Media (28-12-2026) y están pendientes
    de que Sofys los confirme.
- **Importes** siempre **sin IVA** (base). Un abono o rectificativa negativa lleva importes negativos.
- Nº de documento IA: **`IA-` + 7 cifras** (`IA-0000024`), único por cliente y nunca reutilizado; es también el nombre de su original
  (`IA-0000024.pdf`; si hay más, `IA-0000024-2.jpg`, `-3`…).

## 4. Hoja `Cabecera` (una fila por documento)

Orden fijo: **21 columnas (A–U) en CFP** y 17 (A–Q) en los demás tipos, CAP incluido. De las cuatro de más, `NIF_LEIDO`,
`TIPO_PROVEEDOR` e `IVA_PROVEEDOR` van detrás de `PROVEEDOR_LEIDO` desde la versión 1.11, así que en CFP las siguientes están tres sitios
más a la derecha que antes, y `NREFERENCIA` va la última desde la 1.13. La primera letra de la tabla es la de CFP y la segunda, la de los demás tipos. Títulos para CFP; en otros tipos, ver la
tabla del apartado 2.

| CFP | Otros | Columna | Contenido | Obligatoria | Formato |
|---|---|---|---|---|---|
| A | A | `SERIECAB` | Serie del tipo: PRE, PEI, ALB o FAC | Sí | texto |
| B | B | `NUMFACCAB` (`NUMALBCAB`, `NUMPEDCAB`) | Nº de documento IA, `IA-0000024` | Sí | texto |
| C | C | `FECHACAB` | Fecha del documento (albaranes: la del albarán, o la de recepción si el cliente lo pide) | Sí (vacía si no se lee) | fecha |
| D | D | `CODPRO` (`CODCLI`) | Código del proveedor / cliente en WinSofys. **Nunca vacío: si no se identifica, `9999`** (varios) | Sí | texto |
| E | E | `PROVEEDOR_LEIDO` (`CLIENTE_LEIDO`) | Nombre tal como se leyó | Sí | texto |
| F | — | `NIF_LEIDO` | CIF, NIF o DNI del proveedor tal como se leyó (el mismo valor que `CIF`, que sigue en su sitio) | Si consta | texto |
| G | — | `TIPO_PROVEEDOR` | **`N`** nacional, **`C`** comunitario (UE), **`E`** extracomunitario, **`X`** inversión del sujeto pasivo (1.14). Es la clave de la ficha del proveedor (`ClaPro`). Ver las reglas de CFP en el apartado 6 | Sí, salvo que no se pueda saber | texto (1 letra) |
| H | — | `IVA_PROVEEDOR` | **`S`** si el proveedor factura con IVA español, **`N`** si no | Sí, salvo que no se pueda saber | texto (1 letra) |
| I | F | `NUMFACPROVEEDOR` (`NUMALBPROVEEDOR`, `NUMHOJA`) | Nº de factura / albarán del proveedor (pedidos: nº de hoja del cliente) | Si consta | texto |
| J | G | `TIPO` | `FACTURA`, `ABONO`, **`GAS`** (gasto), `ALBARAN`, `PEDIDO`… | Sí | texto |
| K | H | `COMERCIAL` | Quién lo envió: remitente del correo, carpeta de entrada o `api` | No | texto |
| L | I | `OBSERVACIONES` | Dudas de la lectura y datos útiles (albaranes: sello de recepción, nº escrito a mano) | No | texto (máx. 500) |
| M | J | `NOTA` | 0–10, la peor de cabecera y líneas | Sí | número |
| N | K | `NIVEL` | `PERFECTO` (10), `ALTO` (7–9), `MEDIO` (4–6), `BAJO` (0–3) | Sí | texto |
| O | L | `CARPETA` | Ruta local del original tal como la ve WinSofys: `C:\SOFYSDAT\EMPRESA\FICHEROS_IA\DOCUMENTOS\IA-0000024.pdf` (varios, separados por `;`) | Sí | texto |
| P | M | `CIF` | CIF/NIF del emisor | Facturas y albaranes de proveedor, si consta | texto |
| Q | N | `BASE_IMPONIBLE` | Suma de bases. En un gasto (`GAS`), el total | Facturas | número |
| R | O | `CUOTA_IVA` | Suma de cuotas de IVA y recargo. En un gasto, 0 | Facturas | número |
| S | P | `TOTAL` | Total del documento | Facturas | número |
| T | Q | `PEDIDO_PROVEEDOR` | Nº de pedido **propio del proveedor** (su pedido de venta), distinto del nuestro (`PEDPROVEED`) | Si consta | texto |
| U | — | `NREFERENCIA` | Lo que va en la casilla **N/REFERENCIA** de la factura en WinSofys (`NRECFP`). En Sofys, el cliente final de las facturas de Digitec Media e Itelinova. Ver las reglas de CFP en el apartado 6 | Si consta | texto (máx. 30) |

## 5. Hoja `Detalle` (una fila por línea)

### Orden en CFP y CAP (21 columnas, A–U)

| # | Columna | Contenido | Obligatoria | Formato |
|---|---|---|---|---|
| A | `SERIEDET` | La de su cabecera | Sí | texto |
| B | `NUMFACDET` (`NUMALBDET`) | El de su cabecera | Sí | texto |
| C | `FECHADET` | La de su cabecera | Sí | fecha |
| D | `LINEA` | **10, 20, 30…** dentro de cada documento, por el orden de las líneas (para poder insertar entre medias) | Sí | número |
| E | `CODART` | Código del artículo en WinSofys. Sin artículo que encaje: **`-`** (texto libre) | Sí | texto |
| F | `DESCRIPCION` | Descripción del artículo elegido en el maestro. Para los genéricos (HORATECS, HORATECD…) y `-`, el texto del documento | Sí | texto |
| G | `TEXTO_LEIDO` | Lo que pone el documento en esa línea (referencia + descripción). **Sofys (CFP): solo la descripción, sin la referencia del proveedor** (Gloria, 22-12-2026) | Sí | texto |
| H | `CANTIDAD` | En la unidad del artículo en WinSofys. **Si el documento no la dice y la línea tiene precio o importe: 1.** Líneas de texto: 0 | Sí | número |
| I | `PRECIO` | Precio **bruto** (antes del descuento). Si falta y hay importe: importe / (cantidad × (1 − DTO/100)). Sin precio ni importe: 0 | Sí | número |
| J | `DTO` | % de descuento de la línea. Vacío → 0 | Sí | número |
| K | `TOTAL_LINEA` | **Fórmula** `=H*I*(1-J/100)` de su fila, con el valor ya calculado guardado | Sí | fórmula numérica |
| L | `OBSERVACIONES` | Dudas de la línea y lo que se ha completado («Sin cantidad en el documento: 1», «Precio sacado del importe», «Cantidad × precio no da el importe…») | No | texto (máx. 250) |
| M | `NOTA` | 0–10 | Sí | número |
| N | `NIVEL` | PERFECTO / ALTO / MEDIO / BAJO | Sí | texto |
| O | `LOTEPROVEED` | Lote del proveedor. **Un artículo con dos lotes = dos líneas** | Albaranes, si consta | texto |
| P | `CADUPROVEED` | Caducidad del lote (si solo pone mes y año, el último día del mes, con aviso) | Albaranes, si consta | fecha |
| Q | `CAJAS` | Cajas / bultos | Si consta | número |
| R | `PESO` | Kilos | Si consta | número |
| S | `UNIDADES` | Unidades | Si consta | número |
| T | `PEDPROVEED` | Nº de **nuestro** pedido al proveedor (pedido de WinSofys) de esa línea; si el documento no lo cita, el pendiente deducido de `PEDPRO`, con aviso | Albaranes, si consta | texto |
| U | `TIPOIVA` | % de IVA de la línea (21, 10, 4, 0). Facturas: el de la línea o el único de la factura; gastos: 0; albaranes: solo si lo trae | Facturas | número |

### Orden en los demás tipos (CPC, CRC… y sin tipo)

`SERIEDET, NUMPEDDET, FECHADET, LINEA, CODART, DESCRIPCION, TEXTO_LEIDO, CANTIDAD, PRECIO, OBSERVACIONES, NOTA, NIVEL, LOTEPROVEED,
CADUPROVEED, CAJAS, PESO, UNIDADES, DTO, PEDPROVEED, TIPOIVA` (20 columnas; sin `TOTAL_LINEA`; DTO entre UNIDADES y PEDPROVEED).
Vacías → 0 en CANTIDAD, PRECIO y DTO.

## 6. Reglas por tipo de documento

**Todos**
- `CODCLI`/`CODPRO` nunca vacío: `9999` si no se identifica.
- `LINEA` de 10 en 10; 0 en CANTIDAD, PRECIO, DTO (y TOTAL_LINEA) vacíos.
- Cantidad 1 si el documento no la dice y la línea tiene precio o importe; precio sacado del importe si falta. Si cantidad, precio e
  importe no cuadran, no se toca nada y se avisa en OBSERVACIONES.
- No se inventa nada: lo que no está en el documento va vacío (o 0 donde se ha dicho), con aviso si importa.

**Facturas de proveedor (CFP)**
- `TIPO`: `FACTURA`; `ABONO` si es abono o el total es negativo; **`GAS`** para tickets (parking, taxi, peajes…) y facturas que no
  van a nombre de la empresa (se decide por el CIF del destinatario; un ticket sin destinatario es gasto): BASE = TOTAL, CUOTA_IVA 0,
  TIPOIVA 0.
- **Todas las líneas del detalle pasan**, tengan o no código, cantidad, precio o importe; solo quedan fuera el pie (base, IVA,
  total, vencimientos) y los subtotales. **Un renglón impreso = una línea** (no se juntan renglones; solo se une la descripción de un
  artículo o trabajo cortada a la mitad). Una **nota de varios renglones** son varias líneas, una por renglón (Gloria, 28-12-2026).
- Sofys: cuando una factura agrupa varios pedidos («****** N/PED …»), una línea en blanco con artículo `-` antes de cada pedido menos
  el primero (ajuste de Sofys, activado).
- Sofys: `TEXTO_LEIDO` lleva solo la descripción de la línea, sin la referencia o código del artículo del proveedor (p. ej. `CUOTA
  ASESORAMIENTO NOVIEMBRE`, no `CSS30 CUOTA ASESORAMIENTO NOVIEMBRE`). `DESCRIPCION` no cambia: en las líneas `-` sigue con el texto
  completo de la factura. Dulmont (CAP) sigue con referencia + descripción.
- CIF, BASE_IMPONIBLE, CUOTA_IVA y TOTAL rellenos.
- **`NREFERENCIA`** (1.13): en las facturas de **Digitec Media e Itelinova**, el nombre del cliente de la línea «Cliente: CÓDIGO NOMBRE», sin
  el código: `Cliente: SENCH123 SENCHERMES` → `SENCHERMES`. Si la factura es de dos clientes, los dos separados por « / ». Máximo 30
  caracteres. En las facturas de los demás proveedores, vacía.
- **`TIPO_PROVEEDOR`** es el del país del proveedor: España = `N`, otro país de la UE = `C`, cualquier otro = `E`. Si no se lee el país,
  sale del NIF: CIF/DNI/NIE español = `N` (también los que empiezan por `W`, sucursales en España), prefijo de un país de la UE = `C`,
  otro prefijo = `E`. Un NIF español que empieza por `N` es de una entidad extranjera: decide el país de su dirección. Sin país ni
  NIF, vacía.
- **`TIPO_PROVEEDOR` = `X`** (1.14; Gloria, 29-12-2026): factura con **inversión del sujeto pasivo** de un proveedor con CIF español (nacional) o con
  NIF español de entidad extranjera (`N…`, `ESN…`), aunque su dirección sea de fuera de la UE. Se lee en el texto de la factura («Inversión del sujeto
  pasivo», art. 84.Uno.2º o art. 194 de la Directiva 2006/112/CE). Manda sobre `N` y `E`; `IVA_PROVEEDOR` = `N`. Un proveedor con NIF-IVA de otro país
  de la UE sigue siendo `C` aunque ponga «reverse charge» (art. 196: Google, Anthropic, Elementor).
- **`IVA_PROVEEDOR`** sigue el mismo criterio que `IVAPRO` de la ficha: `S` si la factura lleva cuota de IVA y `N` si no la lleva
  (inversión del sujeto pasivo, intracomunitaria, extranjero sin IVA). En un gasto (`GAS`), donde la cuota va siempre a 0: `S` si el
  proveedor es nacional y `N` si no. Sin datos para saberlo, vacía.

**Albaranes de proveedor (CAP)**
- `TIPO` `ALBARAN`. Sello de recepción y nº escrito a mano en OBSERVACIONES de la cabecera.
- Cantidad en la unidad del artículo en WinSofys (kilos si el artículo es de kilos, la caja si el artículo es la caja…).
- Lote y caducidad por línea; un artículo con dos lotes, dos líneas.
- Aviso «YA ENTRADO» si el albarán ya está en WinSofys (mismo proveedor y nº, o nº de entrada a mano).

**Pedidos de cliente (CPC)**: ver «Excepción: Utilpérez».

## 7. Excepción: Utilpérez

Utilpérez (pedidos de cliente) escribe con su propio `apps/utilperez/lib/winsofys.php` y **no sigue todavía este formato completo**
(decisión con Sofys, 22-11-2026): lotes `PEI-AAAAMMDD-HHMMSS.xlsx`, títulos sin `CAB`/`DET` y solo las columnas de la versión 1.0:
- Cabecera: `SERIE, NUMPED, FECHA, CODCLI, CLIENTE_LEIDO, NUMHOJA, TIPO, COMERCIAL, OBSERVACIONES, NOTA, NIVEL, CARPETA`.
- Detalle: `SERIE, NUMPED, FECHA, LINEA, CODART, DESCRIPCION, TEXTO_LEIDO, CANTIDAD, PRECIO, OBSERVACIONES, NOTA, NIVEL`.
- Desde el 01/02-12: PRECIO 0 si no hay precio y LINEA de 10 en 10.

Pasarlo al formato completo (`CPC-…`) es un cambio de formato pendiente: cuando se haga, se apunta aquí y en CAMBIOS.md.

## 8. Maestros que deja WinSofys (para leer, no forman parte del Excel 2)

CSV con `;` y fila de títulos en `<sofysdat>\FICHEROS_IA\MAESTROS`, subidos por el agente: `PRO.csv` (proveedores), `ART.csv`
(artículos: CODART, DESART, KOU, UNICAJ, EAN…), `PRM.csv` (referencias de proveedor), `CLI.csv` (clientes) y, en compras,
`PEDPRO`/`PEDPROP.csv` (pedidos a proveedor pendientes) y `COMPRAS`/`ALBPRO.csv` (histórico). Los nombres exactos son un ajuste de cada
aplicación.

Cómo hay que usar estos maestros (qué registros no se usan, etc.): [REGLAS_PROCESO.md](REGLAS_PROCESO.md). Por ejemplo, los
proveedores con `BLQPRO = S` no se usan nunca y los clientes con `BLQ = S` no pueden pedir.
