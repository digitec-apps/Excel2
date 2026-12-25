# Excel 2 de WinSofys

**Única fuente de verdad del formato Excel 2** con el que las aplicaciones de Digitec Media (apps.digitecmedia.com) entregan a
WinSofys los documentos leídos con IA (facturas y albaranes de proveedor, pedidos de cliente…).

**Versión vigente: 1.11 (25-12-2026).**

| Fichero | Qué es |
|---|---|
| [ESPECIFICACION.md](ESPECIFICACION.md) | Columnas de cada hoja, en orden: significado, si es obligatoria, formato y reglas por tipo de documento |
| [CAMBIOS.md](CAMBIOS.md) | Control de cambios: versión, fecha, quién lo pidió y qué cambió |
| [REGLAS_PROCESO.md](REGLAS_PROCESO.md) | Reglas del proceso: cómo usar los maestros de WinSofys antes de escribir un Excel 2 (p. ej. proveedores bloqueados), en todos los proyectos |
| [ejemplo/Excel2_ejemplo.xlsx](ejemplo/Excel2_ejemplo.xlsx) | Fichero de ejemplo de la versión vigente (facturas de proveedor, CFP), hojas Cabecera y Detalle con todas las columnas en su orden |
| [ejemplo/Excel2_ejemplo_CAP.xlsx](ejemplo/Excel2_ejemplo_CAP.xlsx) | El mismo, para albaranes de proveedor (CAP) |

Los ejemplos llevan datos inventados y están generados con el escritor real (`apps/core/winsofys.php` de `digitec-apps/apps`).

## Regla

1. **Nadie genera un Excel 2 sin leer antes este repositorio** (ESPECIFICACION.md, CAMBIOS.md, REGLAS_PROCESO.md y el ejemplo). Ni
   las aplicaciones de `digitec-apps/apps`, ni chats de Claude, ni personas. Un proyecto que solo lea los maestros de WinSofys
   (sin generar Excel 2) también sigue REGLAS_PROCESO.md.
2. **Cualquier cambio de formato se sube aquí en el mismo momento en que se acuerda**, en una sola confirmación con las tres cosas:
   - el **ejemplo** regenerado (`ejemplo/…xlsx`),
   - la **especificación** actualizada (y la «Versión vigente» de este README),
   - la **entrada en CAMBIOS.md**: versión nueva, fecha, quién lo pidió (con el correo o la conversación) y qué cambió.
   Mensaje de la confirmación: «Excel 2 X.Y: <qué cambia>».
3. Si el código (`digitec-apps/apps`) y este repositorio no dicen lo mismo, **se para** y se aclara con JP antes de generar nada.
4. Versiones: `1.N` para cambios compatibles (columnas nuevas al final, títulos, valores por defecto); `2.0` si un día cambia el orden
   o el significado de las columnas de forma que una lectura antigua deje de valer.
