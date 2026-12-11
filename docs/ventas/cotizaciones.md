---
title: "¿Cómo hago una cotización y la convierto en factura?"
description: "Pasos para guardar una cotización de venta, enviarla al cliente y facturarla."
estado: borrador
tipo: rapida
modulo: ventas
menu: "Ventas › Cotizaciones"
permisos:
  - Ver cotizaciones de venta
  - Crear cotizaciones de venta
  - Crear facturas de venta
revisado: 2026-10-07
tags:
  - Ventas
  - Cotizaciones
---

# ¿Cómo hago una cotización y la convierto en factura?

<p class="tambien-se-busca">También se busca como: cotizar, presupuesto, proforma para cliente, propuesta de precios, oferta comercial, convertir cotización en factura.</p>

**Antes de empezar:** activa **Habilitar cotizaciones de venta** en <span class="ruta">Configuración › Módulos › Ventas</span> ([ver opciones](../primeros-pasos/opciones-modulos.md)). Sin esa opción no aparece el menú **Cotizaciones**.

## Pasos

**Paso 1.** Ingresa a <span class="ruta">Ventas › Facturas</span> y haz clic en **Nueva Factura**.

![Paso 1: botón Nueva Factura](../assets/capturas/ventas/cotizaciones/paso-1.png)

**Paso 2.** Elige el **Cliente** y agrega los productos en **Ítems de la Factura**, igual que en una [factura de venta](crear-factura-venta.md).

![Paso 2: cliente y productos de la cotización](../assets/capturas/ventas/cotizaciones/paso-2.png)

**Paso 3.** Haz clic en **Guardar como** y elige **Cotización**.

![Paso 3: opción Cotización del botón Guardar como](../assets/capturas/ventas/cotizaciones/paso-3.png)

**Paso 4.** En el detalle de la cotización, haz clic en **PDF** o **Tirilla** para entregársela al cliente.

![Paso 4: botones PDF y Tirilla de la cotización](../assets/capturas/ventas/cotizaciones/paso-4.png)

**Paso 5.** Cuando el cliente acepte, ingresa a <span class="ruta">Ventas › Cotizaciones</span> y abre la cotización.

![Paso 5: listado de cotizaciones](../assets/capturas/ventas/cotizaciones/paso-5.png)

**Paso 6.** Haz clic en **Facturar**. Se abre la factura con el cliente y los productos de la cotización.

![Paso 6: botón Facturar](../assets/capturas/ventas/cotizaciones/paso-6.png)

**Paso 7.** Revisa la forma de pago y haz clic en **Validar factura**.

![Paso 7: factura creada desde la cotización](../assets/capturas/ventas/cotizaciones/paso-7.png)

✅ **Listo:** la factura queda validada y la cotización pasa a **Convertida**.

!!! tip "Desde el POS"
    Con un cliente y productos en el carrito, usa **Cotizaciones › Cotizar**. Para cobrar una cotización pendiente, usa **Cotizaciones › Cargar cotización**.

## Si algo falla

| Problema | Solución |
|---|---|
| No veo **Cotizaciones** ni **Guardar como** | Activa **Habilitar cotizaciones de venta** y pide el permiso **Crear cotizaciones de venta**. |
| *La cotización … venció el …* | Una cotización vence a los 15 días, pero se puede facturar. Revisa los precios antes de validar. |
| No aparece **Facturar** | La cotización ya está **Convertida** o **Anulada**, o no tienes permiso para crear facturas. |
| El cliente no aceptó | En el detalle, haz clic en **Anular**. Una cotización anulada ya no se puede facturar. |

## Relacionados

- [¿Cómo hago una factura de venta?](crear-factura-venta.md)
- [¿Cómo vendo en el POS?](../pos/vender-en-pos.md)
