# Excel 2 de WinSofys — Control de cambios

Lo más reciente, arriba. Cada cambio de formato tiene versión, fecha, quién lo pidió y qué cambió. Las versiones del formato son
independientes de las de las aplicaciones; entre paréntesis, la versión del núcleo (`apps/core` de `digitec-apps/apps`) que lo aplica.
Regla común a todas: los cambios valen para los lotes nuevos; los que ya están en `FICHEROS_IA\EXCEL` no se tocan.

| Versión | Fecha | Pedido por | Qué cambió |
|---|---|---|---|
| **1.11** (vigente) | 25-12-2026 | Abelardo (correo «Bon dia i bon nadal») y JP | **CFP, hoja Cabecera: tres columnas nuevas detrás de `PROVEEDOR_LEIDO`**: **`NIF_LEIDO`** (CIF o DNI del proveedor), **`TIPO_PROVEEDOR`** (`N` nacional, `C` comunitario, `E` extracomunitario) e **`IVA_PROVEEDOR`** (`S`/`N`). `NUMFACPROVEEDOR` y las siguientes pasan de F–Q a I–T; `CIF` se mantiene. Detalle, CAP y los demás tipos no cambian. (Núcleo 1.26, **pendiente de instalar**: hasta entonces los lotes de Sofys siguen saliendo en 1.10) |
| 1.10 | 09-12-2026 | Abelardo (correo «Entrenamiento IA sofys», factura 4858/26 de Asempreses salió sin importes) y JP | **Cantidad 1** si el documento no la dice y la línea tiene precio o importe (todos los proyectos). **PRECIO sacado del importe** si falta: importe / (cantidad × (1 − DTO/100)), para que TOTAL_LINEA dé lo que pone el documento. Si cantidad, precio e importe no cuadran, no se toca y se avisa en OBSERVACIONES. Las líneas de texto siguen con 0. (Núcleo 1.20; Sofys 1.2.6) |
| 1.9 | 25/26-11-2026 | Abelardo (correos «Varies coses», «Más cambios en CAPDAP», «Cambio general en ficheros excel2 IA») | **LINEA de 10 en 10** dentro de cada documento. **0 en las casillas vacías** de CANTIDAD, PRECIO, DTO y TOTAL_LINEA. **TOTAL_LINEA = fórmula** `=CANTIDAD*PRECIO*(1-DTO/100)` (`=H2*I2*(1-J2/100)` en CFP y CAP) con su valor guardado; el importe leído deja de usarse. (Núcleo 1.19) |
| 1.8 | 24-11-2026 | JP (visto en Utilpérez) | **Importado = `BAK<nombre>`** (WinSofys renombra así el lote importado), en todos los proyectos; `_BAK_<nombre>` se sigue reconociendo. Solo transporte: el contenido no cambia. (Núcleo 1.18) |
| 1.7 | 22-11-2026 (instalado el 24-11) | Abelardo (correo «Potser ver açò?») | Las tres primeras columnas llevan el nombre de su hoja: **`SERIECAB`, `NUMFACCAB`/`NUMALBCAB`/`NUMPEDCAB`, `FECHACAB`** en Cabecera y **`SERIEDET`, `NUMFACDET`/`NUMALBDET`/`NUMPEDDET`, `FECHADET`** en Detalle. Solo títulos. (Núcleo 1.16) |
| 1.6 | 20-11-2026 | Abelardo (correo «SUPER IMPORTANTE») y JP | **`CODPRO`/`CODCLI` nunca vacío**: `9999` (varios) si no se identifica el proveedor o el cliente, en todos los clientes que usan WinSofys. (Núcleo 1.14) |
| 1.5 | 20-11-2026 | Abelardo (correo «sorry más cambios»: CFP, aplicable a CAP) | Hoja Detalle de **CFP y CAP**: **`DTO` justo detrás de `PRECIO`** y columna nueva **`TOTAL_LINEA`** (importe de la línea) detrás de DTO. Los demás tipos, sin cambio. (Núcleo 1.13) |
| 1.4 | 19-11-2026 (mediodía) | Abelardo (correos «cambios importantes en ficheros excel2 CFP*», «Facturas proveedor»); JP lo extiende a CAP | **CFP**: `NUMPED` → **`NUMFAC`** (en las dos hojas) y `NUMHOJA` → **`NUMFACPROVEEDOR`**. **CAP**: **`NUMALB`** y **`NUMALBPROVEEDOR`**. Misma posición. (Núcleo 1.11) |
| 1.3 | 19-11-2026 | Abelardo (correos «Cambios ficheros, nomenclaturas, etc.», «Formato Excel2 de CFP») y JP | **Tipo de documento** en el nombre del lote y en la SERIE: `CRC/CPC/CAC/CFC` (cliente) y `CRP/CPP/CAP/CFP` (proveedor), SERIE PRE/PEI/ALB/FAC, nombre `<TIPO>-AAAAMMDD-HHMMSS.xlsx` con guion. En los de **proveedor**, `CODCLI` → **`CODPRO`** y `CLIENTE_LEIDO` → **`PROVEEDOR_LEIDO`**. Columnas nuevas al final: **`PEDIDO_PROVEEDOR`** (Cabecera) y **`TIPOIVA`** (Detalle). (Núcleo 1.10) |
| 1.2 | 18-11-2026 | JP (albaranes de proveedor de Dulmont) | 7 columnas nuevas al final de Detalle: **`LOTEPROVEED`, `CADUPROVEED`, `CAJAS`, `PESO`, `UNIDADES`, `DTO`, `PEDPROVEED`** (PRECIO bruto + % de descuento). (Núcleo 1.9) |
| 1.1 | 17-11-2026 | JP | 4 columnas nuevas al final de Cabecera: **`CIF`, `BASE_IMPONIBLE`, `CUOTA_IVA`, `TOTAL`**. **`TIPO = GAS`** para gastos (tickets y facturas que no van a nombre de la empresa): base = total, IVA 0. Transporte sin FTP: carpetas `FICHEROS_IA\EXCEL`, `DOCUMENTOS`, `MAESTROS` por el agente; nº de documento **`IA-0000024`** (7 cifras); **CARPETA = ruta local** del original; importado = `_BAK_<nombre>`. (Núcleo 1.7–1.8) |
| 1.0 | 16-11-2026 | Rosario (Sofys, correo «formato de excel» con Excel1.xlsx y Excel2.xlsx) y JP | Formato inicial: un `.xlsx` por **lote** con varios documentos, hojas **`Cabecera`** (`SERIE, NUMPED, FECHA, CODCLI, CLIENTE_LEIDO, NUMHOJA, TIPO, COMERCIAL, OBSERVACIONES, NOTA, NIVEL, CARPETA`) y **`Detalle`** (`SERIE, NUMPED, FECHA, LINEA, CODART, DESCRIPCION, TEXTO_LEIDO, CANTIDAD, PRECIO, OBSERVACIONES, NOTA, NIVEL`), enlazadas por NUMPED; nombre único por fecha y hora (`PEI-…`). Sustituye a los dos ficheros CAB/DET por pedido de Utilpérez 1.12. Las adaptaciones a cada cliente las hace Sofys al leer. |

## Reglas de contenido de las aplicaciones (no cambian columnas)

Para saber qué esperar en los ficheros; no son versiones del formato.

| Fecha | Aplicación | Pedido por | Regla |
|---|---|---|---|
| 22-12-2026 | Sofys 1.2.8 | Gloria (correo «FACTURAS», factura 2322 de Asempreses, IA-0000083) | `TEXTO_LEIDO` sin la referencia del proveedor (`CUOTA ASESORAMIENTO NOVIEMBRE`, no `CSS30 CUOTA…`). `DESCRIPCION` no cambia. Solo Sofys (JP): Dulmont sigue con referencia + descripción. El ejemplo CFP ya va así. |
| 01-12-2026 | Sofys 1.2.5 | Gloria | Línea en blanco (artículo `-`) antes de cada pedido de una factura que agrupa varios, menos el primero. |
| 20-11-2026 | Sofys 1.2.4 | Gloria | Un renglón impreso de la factura = una línea (no se juntan N/PED, «Cliente:», etc.). |
| 19-11-2026 | Sofys 1.2.3 | JP | Pasan todas las líneas de la factura; HORATECS, HORATECD y `-` llevan en DESCRIPCION el texto de la factura. |
| 22-11-2026 | Utilpérez 1.14 | Sofys y JP | Utilpérez sigue con el formato 1.0 (`PEI-…`, sin CAB/DET ni columnas nuevas); 01/02-12: PRECIO 0 y LINEA de 10 en 10. |
