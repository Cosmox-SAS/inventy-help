---
title: "¿Cómo reviso los productos con costo anómalo?"
description: "Pasos para encontrar productos con costo promedio sospechoso y corregirlos."
estado: borrador
tipo: rapida
modulo: productos-inventario
menu: "Inventario › Costos anómalos"
permisos:
  - Ver ajustes de costo
  - Crear ajustes de costo
revisado: 2026-10-07
tags:
  - Inventario
  - Costos
---

# ¿Cómo reviso los productos con costo anómalo?

<p class="tambien-se-busca">También se busca como: costos anómalos, costo en cero, productos sin costo, margen negativo, costo raro, revisar costos, venta a pérdida.</p>

## Pasos

**Paso 1.** Ingresa a <span class="ruta">Inventario › Costos anómalos</span>.

![Paso 1: reporte de costos anómalos](../assets/capturas/productos-inventario/costos-anomalos/paso-1.png)

**Paso 2.** Elige la sede (si manejas varias) y, si quieres, ajusta el **Umbral de desviación** (%).

![Paso 2: sede y umbral de desviación](../assets/capturas/productos-inventario/costos-anomalos/paso-2.png)

**Paso 3.** Filtra por señal: **Promedio en $0**, **Primera entrada a $0**, **Alejado del costo real** o **Venta a $0 o sin margen**.

![Paso 3: filtros por señal](../assets/capturas/productos-inventario/costos-anomalos/paso-3.png)

**Paso 4.** Marca los productos a corregir y haz clic en **Corregir seleccionados** (o en **Corregir** en un solo producto).

![Paso 4: botón Corregir seleccionados](../assets/capturas/productos-inventario/costos-anomalos/paso-4.png)

**Paso 5.** Se abre el ajuste de costo con esos productos. Termínalo con [la guía de ajuste de costo](ajustes-de-costo.md) desde el **Paso 4**.

![Paso 5: ajuste de costo con los productos elegidos](../assets/capturas/productos-inventario/costos-anomalos/paso-5.png)

✅ **Listo:** al confirmar el ajuste, el producto sale del reporte si su costo ya no tiene señales de error.

## Si algo falla

| Problema | Solución |
|---|---|
| *No hay costos anómalos* | Los costos de esa sede no muestran señales de error. Revisa otra sede. |
| No veo **Corregir** ni **Corregir seleccionados** | Pide el permiso **Crear ajustes de costo**. |
| *El umbral no puede superar 1000 %.* | Usa un umbral entre 1 y 1000. |
| Quiero ver por qué un producto aparece | Haz clic en su nombre para abrir el **Kardex**. |

## Relacionados

- [¿Cómo corrijo el costo promedio de un producto?](ajustes-de-costo.md)
- [¿Cuánto inventario tengo?](consultar-existencias.md)
