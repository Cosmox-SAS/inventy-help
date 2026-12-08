---
title: "¿Cómo descargo un reporte de ventas?"
description: "Pasos para filtrar el reporte de ventas por fecha, sede, cliente, vendedor o estado y descargarlo en Excel."
estado: pendiente-validacion
tipo: rapida
modulo: ventas
menu: "Ventas › Reportes › Ventas"
permisos:
  - Ver reporte de ventas
  - Exportar reporte de ventas a Excel
revisado: 2026-12-04
tags:
  - Ventas
  - Reportes
---

# ¿Cómo descargo un reporte de ventas?

<p class="tambien-se-busca">También se busca como: exportar ventas a Excel, informe de ventas, ventas del mes, cuánto vendí, ventas por vendedor, ventas por cliente, descargar ventas, ventas por sede.</p>

**Antes de empezar:** el reporte trae solo las facturas **Validada** y **Pagada**. Las facturas en **Borrador** y las **Anulada** no aparecen. Para descargar el archivo necesitas el permiso **Exportar reporte de ventas a Excel**.

## Pasos

**Paso 1.** Ingresa a <span class="ruta">Ventas › Reportes › Ventas</span>.

![Paso 1: pantalla Reporte de ventas](../assets/capturas/ventas/reporte-ventas/paso-1.png)

**Paso 2.** El reporte se abre mostrando solo las ventas **de hoy**. Haz clic en el botón de fechas —el del icono de calendario, que muestra el rango activo— y elige el período: en el calendario haz clic en el día inicial, luego en el día final y haz clic en **Aplicar**.

![Paso 2: selector de rango de fechas](../assets/capturas/ventas/reporte-ventas/paso-2.png)

**Paso 3.** En **Sede** elige la sede que quieres ver, o **Todas las sedes**. Este filtro siempre está aplicado: si no lo cambias, el reporte muestra la sede del usuario.

![Paso 3: selector de sede](../assets/capturas/ventas/reporte-ventas/paso-3.png)

**Paso 4.** Haz clic en **Filtros** y usa los que necesites: **Código**, **Cliente**, **Vendedor** y **Estado**. Puedes llenar varios a la vez. Haz clic en **Aplicar**.

![Paso 4: ventana de Filtros con Cliente, Vendedor y Estado](../assets/capturas/ventas/reporte-ventas/paso-4.png)

**Paso 5.** Revisa en la tabla que las facturas y la fila **Totales** sean las que esperas. Si buscas una factura puntual, escríbela en **Buscar por código, consecutivo DIAN o cliente…**.

![Paso 5: tabla del reporte con la fila Totales](../assets/capturas/ventas/reporte-ventas/paso-5.png)

**Paso 6.** Haz clic en **Exportar Excel**.

![Paso 6: botón Exportar Excel](../assets/capturas/ventas/reporte-ventas/paso-6.png)

✅ **Listo:** se descarga un archivo de Excel con exactamente las mismas facturas que ves en pantalla.

## Los filtros que puedes usar

| Filtro | Dónde está | Para qué sirve |
|---|---|---|
| **Fechas** | Barra de arriba, el botón con el icono de calendario | Limita el reporte a un período (por ejemplo, del 1 al 30 de noviembre). Al entrar siempre viene en el día de hoy. |
| **Sede** | Barra de arriba | Muestra solo las ventas de una sede, o de **Todas las sedes**. |
| **Buscar** | Barra de arriba | Busca por código de la factura, consecutivo DIAN o nombre del cliente. |
| **Código** | Ventana **Filtros** | Trae una factura por su código. |
| **Cliente** | Ventana **Filtros** | Solo las ventas de un cliente. |
| **Vendedor** | Ventana **Filtros** | Solo las ventas de un vendedor. |
| **Estado** | Ventana **Filtros** | Solo **Validada** o solo **Pagada**, en vez de las dos. |

**Los filtros se suman entre sí.** Si eliges noviembre + sede *Principal* + vendedor *Ana*, tanto la pantalla como el Excel traen únicamente las ventas de Ana en la sede Principal durante noviembre. El número de facturas encontradas aparece a la derecha de la barra de filtros, y el botón **Filtros** muestra cuántos tienes activos.

Para volver a empezar, abre **Filtros** y haz clic en **Limpiar filtros**.

!!! tip "Qué trae el archivo de Excel"
    Dos hojas: **Reporte de Ventas**, con una fila por factura y una fila final **TOTALES**, y **Resumen por sede**, con las cifras de cada sede. Los valores van como números, así que puedes sumarlos y hacer tablas dinámicas.

## Si algo falla

| Problema | Solución |
|---|---|
| No veo la opción **Ventas** dentro de **Reportes** | Te falta el permiso **Ver reporte de ventas**. Pídelo al administrador en <span class="ruta">Configuración › Roles y Permisos</span>. |
| No veo el botón **Exportar Excel** | Te falta el permiso **Exportar reporte de ventas a Excel**. |
| *El reporte tiene … facturas y el límite de exportación es de 200000* | Reduce el rango de fechas o agrega más filtros, y vuelve a exportar. |
| El archivo no baja de inmediato y aparece *Estamos generando el reporte de ventas* | Son más de 5.000 facturas. Inventy lo arma aparte y te avisa en las notificaciones cuando esté listo para descargar. |
| *Sin facturas* al entrar, aunque sabes que hubo ventas | El reporte arranca en el día de hoy. Amplía el rango de fechas y revisa la sede. Las facturas en **Borrador** y las **Anulada** nunca entran al reporte. |
| Falta una factura que sí hiciste | Si se numeró con una resolución de documento de entrega, está en <span class="ruta">Ventas › Reportes › Reporte de ventas documentos de entrega</span>, no en este. |
| Aviso amarillo *No se pudieron resolver a un nombre legible los siguientes filtros* | El filtro sigue aplicado y el resultado es válido. Si quieres quitar la duda, vuelve a elegir el cliente o el vendedor en **Filtros**. |
| El total no coincide con lo que esperabas | Compara con **Venta Neta** (el total menos las devoluciones), no con **Total**. El **Domicilio** y la **Propina** ya están sumados dentro del **Total**. |

## Relacionados

- [¿Cómo hago una factura de venta?](crear-factura-venta.md)
- [¿Cómo registro una devolución de venta?](devolucion-venta.md)
- [¿Cómo veo cuánto me deben mis clientes?](../finanzas/cartera-clientes.md)
- [¿Cómo creo un rol y le doy permisos?](../primeros-pasos/roles-y-permisos.md)
