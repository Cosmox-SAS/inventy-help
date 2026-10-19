---
title: "¿Cómo hago una nota débito a un cliente?"
description: "Pasos para cobrar un mayor valor sobre una factura electrónica de venta."
estado: borrador
tipo: rapida
modulo: ventas
menu: "Ventas › Notas débito"
permisos: []
revisado: 2026-10-19
tags:
  - Ventas
  - Nota débito
  - Facturación electrónica
---

# ¿Cómo hago una nota débito a un cliente?

<p class="tambien-se-busca">También se busca como: cobrar intereses, cobrar un mayor valor, ajuste a factura, aumentar valor de factura, gastos adicionales.</p>

**Antes de empezar:** la factura de venta debe ser electrónica y estar aceptada por la DIAN.

## Pasos

**Paso 1.** Ingresa a <span class="ruta">Ventas › Notas débito</span> y haz clic en **Nueva nota débito**.

![Paso 1: lista de notas débito con el botón Nueva nota débito](../assets/capturas/ventas/nota-debito/paso-1.png)

**Paso 2.** En **Información general**, elige el **Cliente**, la **Factura de referencia** y el **Concepto (DIAN)**. Revisa la **Fecha de emisión** y escribe las **Observaciones**.

![Paso 2: información general de la nota débito](../assets/capturas/ventas/nota-debito/paso-2.png)

**Paso 3.** En **Líneas**, haz clic en **Agregar nueva línea** y completa **Producto / Servicio**, **Cant.**, precio e **Impuestos**.

![Paso 3: líneas de la nota débito](../assets/capturas/ventas/nota-debito/paso-3.png)

**Paso 4.** Revisa el **Total nota débito**, haz clic en **Confirmar nota débito** y confirma en la ventana. Si aún no la vas a confirmar, usa **Guardar borrador**.

![Paso 4: botón Confirmar nota débito](../assets/capturas/ventas/nota-debito/paso-4.png)

**Paso 5.** En la nota confirmada, haz clic en **Enviar a la DIAN**.

![Paso 5: botón Enviar a la DIAN](../assets/capturas/ventas/nota-debito/paso-5.png)

✅ **Listo:** el saldo por cobrar de la factura aumenta por el total de la nota y la nota se envía a la DIAN.

## Si algo falla

| Problema | Solución |
|---|---|
| *El cliente no tiene facturas elegibles* | El cliente no tiene facturas electrónicas aceptadas. Revisa la factura en la DIAN. |
| No puedo editar la nota | Una nota confirmada ya no se puede editar ni eliminar. |
| No veo **Enviar a la DIAN** | La nota debe estar confirmada y debes tener permiso para gestionar facturas de venta. [PENDIENTE DE VALIDACIÓN FUNCIONAL: confirmar en qué casos la nota no permite el envío electrónico] |
| La nota fue rechazada | Ver [documento rechazado](../facturacion-electronica/documento-rechazado.md). Usa **Reintentar envío a la DIAN**. |

## Relacionados

- [¿Cómo hago una factura de venta?](crear-factura-venta.md)
- [¿Cómo registro una devolución de venta?](devolucion-venta.md)
