---
title: "¿Cómo veo cuánto inventario tenía en una fecha pasada?"
description: "Pasos para consultar las existencias y el valor del inventario al cierre de una fecha de corte, por producto y sede."
estado: borrador
tipo: rapida
modulo: productos-inventario
menu: "Inventario › Inventario a una fecha"
permisos:
  - Ver inventario
  - Exportar stock a Excel
revisado: 2026-12-08
tags:
  - Inventario
  - Reportes
---

# ¿Cómo veo cuánto inventario tenía en una fecha pasada?

<p class="tambien-se-busca">También se busca como: inventario a una fecha, inventario a fecha de corte, inventario al cierre del mes, saldo de inventario a una fecha, valor del inventario en una fecha, inventario histórico.</p>

## Pasos

**Paso 1.** Ingresa a <span class="ruta">Inventario › Inventario a una fecha</span>.

![Paso 1: pantalla Inventario a una fecha](../assets/capturas/productos-inventario/inventario-a-una-fecha/paso-1.png)

**Paso 2.** Elige la **Fecha de corte** en el calendario.

![Paso 2: campo de fecha de corte](../assets/capturas/productos-inventario/inventario-a-una-fecha/paso-2.png)

**Paso 3.** (Opcional) Busca un producto en **Producto, código de barras...** o filtra por sede y por categoría (**Todas las categorías**).

![Paso 3: buscador y filtros](../assets/capturas/productos-inventario/inventario-a-una-fecha/paso-3.png)

**Paso 4.** Revisa arriba **Productos con existencia** y **Valor del inventario**, y en la tabla la **Cantidad**, el **Costo promedio** y el **Valor** de cada producto por **Sede**.

![Paso 4: totales y tabla de existencias a la fecha](../assets/capturas/productos-inventario/inventario-a-una-fecha/paso-4.png)

**Paso 5.** (Opcional) Haz clic en **Exportar Excel**.

![Paso 5: botón Exportar Excel](../assets/capturas/productos-inventario/inventario-a-una-fecha/paso-5.png)

✅ **Listo:** ves las existencias y el valor del inventario al cierre de la fecha elegida.

## Si algo falla

| Problema | Solución |
|---|---|
| *Sin existencias a esta fecha* | Ningún producto tenía existencias ese día con esos filtros: cambia la fecha, la sede o la categoría. |
| No aparece **Exportar Excel** | Pide a un administrador el permiso **Exportar stock a Excel**. |
| No deja elegir una fecha futura | El reporte solo muestra fechas hasta hoy; para el inventario actual usa [¿Cuánto inventario tengo?](consultar-existencias.md). |

## Relacionados

- [¿Cuánto inventario tengo?](consultar-existencias.md)
- [¿Cómo hago un ajuste de inventario?](ajuste-inventario.md)
