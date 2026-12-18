---
title: "¿Cómo configuro un aliado de recaudo y lo uso como medio de pago?"
description: "Pasos para crear un aliado de recaudo (Sistecrédito, Addi, Interrapidísimo, datáfono) y luego crearlo como medio de pago para cobrar con él."
estado: pendiente-validacion
tipo: rapida
modulo: ventas
menu: "Ventas › Ajustes › Aliados de recaudo"
permisos:
  - Ver medios de pago
  - Crear medios de pago
revisado: 2026-12-17
tags:
  - Ventas
  - POS
  - Medios de pago
---

# ¿Cómo configuro un aliado de recaudo y lo uso como medio de pago?

<p class="tambien-se-busca">También se busca como: aliado de recaudo, Addi, Sistecrédito, Payloo, Interrapidísimo, contra entrega, pago contra entrega, datáfono, comisión del datáfono, recaudo de terceros, medio de pago Addi, medio de pago Sistecrédito, aliado como medio de pago.</p>

**Qué es:** un tercero que **cobra la venta por ti y te liquida después**, cobrando una comisión. Hay tres tipos:

| Tipo | Qué hace | Ejemplos |
|---|---|---|
| **Crédito** | Le presta al cliente, le paga la factura a Inventy y le cobra la cuota al cliente. | Addi, Sistecrédito, Payloo |
| **Contra entrega** | Recoge el pedido, le cobra al cliente al entregarlo y te consigna después. | Interrapidísimo, otra transportadora |
| **Datáfono** | Procesa el pago con tarjeta y te liquida neto de comisión y retenciones. | El datáfono de tu banco |

Se configura en dos partes: primero **creas el aliado** y luego **lo creas como medio de pago**, que es lo que aparece al cobrar. Si solo necesitas una forma de pago sin un tercero que recaude por ti (Nequi, transferencia…), ver [¿Cómo creo un medio de pago?](medios-de-pago.md).

**Antes de empezar:** activa **Aliados de recaudo** en <span class="ruta">Configuración › Módulos › Ventas</span> (desactivado por defecto). Sin esto, la opción no aparece en el menú ni en el buscador.

## Pasos

### Crear el aliado

**Paso 1.** Ingresa a <span class="ruta">Ventas › Ajustes › Aliados de recaudo</span> y haz clic en **Nuevo aliado**.

![Paso 1: lista de aliados y botón Nuevo aliado](../assets/capturas/ventas/aliados-recaudo/paso-1.png)

**Paso 2.** Escribe el **Nombre** (ej. *Sistecrédito*, *Interrapidísimo*) y elige el **Tipo**: **Crédito**, **Contra entrega** o **Datáfono**.

![Paso 2: campos Nombre y Tipo](../assets/capturas/ventas/aliados-recaudo/paso-2.png)

**Paso 3.** Escribe el **Plazo de consignación (días)**: las ventas con este aliado vencen ese número de días después de la fecha de la factura.

![Paso 3: campo Plazo de consignación](../assets/capturas/ventas/aliados-recaudo/paso-3.png)

**Paso 4.** Si el tipo es **Datáfono**: escribe el **Recargo al cliente (%)** (se cobra solo sobre lo pagado con ese datáfono, como un cargo sin IVA; déjalo vacío si no cobras recargo) y agrega la **Comisión y retenciones del datáfono** con **Agregar tarifa** — cada factura pagada con este aliado se precarga con esos porcentajes, y los puedes corregir según el reporte real del datáfono.

![Paso 4: Recargo al cliente y Comisión y retenciones del datáfono](../assets/capturas/ventas/aliados-recaudo/paso-4.png)

**Paso 5.** Elige el **Proveedor**: el aliado liquida como proveedor y sus comisiones se registran como compras a ese tercero. Aunque el campo no es obligatorio, **sin proveedor el aliado no aparece al crear el medio de pago**.

![Paso 5: campo Proveedor](../assets/capturas/ventas/aliados-recaudo/paso-5.png)

**Paso 6.** Deja marcado **Activo** y haz clic en **Crear**.

![Paso 6: botón Crear](../assets/capturas/ventas/aliados-recaudo/paso-6.png)

### Crearlo como medio de pago

**Paso 7.** Ingresa a <span class="ruta">Ventas › Ajustes › Medios de Pago</span> y haz clic en **Nuevo medio de pago**.

![Paso 7: lista de medios de pago y botón Nuevo medio de pago](../assets/capturas/ventas/aliados-recaudo/paso-7.png)

**Paso 8.** Escribe el **Nombre** con el que lo verán los cajeros (ej. *Interrapidísimo*). En **Tipo** elige **Aliado de recaudo** y en **Aliado de recaudo** elige el aliado que creaste. Deja marcado **Activo**.

![Paso 8: tipo Aliado de recaudo y campo Aliado de recaudo](../assets/capturas/ventas/aliados-recaudo/paso-8.png)

**Paso 9.** Haz clic en **Crear**.

![Paso 9: botón Crear del medio de pago](../assets/capturas/ventas/aliados-recaudo/paso-9.png)

**Paso 10.** En el POS, al hacer clic en **Realizar venta**, el aliado aparece en **Medio de pago** de la ventana **Cobrar venta**.

![Paso 10: el aliado como medio de pago en Cobrar venta](../assets/capturas/ventas/aliados-recaudo/paso-10.png)

✅ **Listo:** al cobrar con ese medio, la venta queda a cargo del aliado hasta que te liquide. El aliado también aparece como destino al registrar un [ingreso](../finanzas/registrar-ingreso.md).

## Si algo falla

| Problema | Solución |
|---|---|
| No aparece **Aliados de recaudo** en el menú | Actívalo en <span class="ruta">Configuración › Módulos › Ventas</span>. |
| Al crear el medio de pago, *No hay aliados activos con proveedor. Configúralos en Aliados de recaudo.* | Edita el aliado, elige su **Proveedor** (paso 5) y verifica que esté **Activo**. |
| No veo el aliado en **Cobrar venta** del POS | Falta crearlo como medio de pago (pasos 7 a 9), o el medio está inactivo. |
| No veo **Recargo al cliente** ni **Comisión y retenciones** | Esos campos solo aplican al tipo **Datáfono**. |
| *Crea primero los conceptos de ajuste de ingresos* | Antes de agregar una tarifa de comisión, crea los conceptos en [Tesorería › Cartera › Conceptos de ajuste de pagos](../contabilidad/configuracion-contable.md). |
| No sé qué cuenta contable usa | Ver [Saldos a favor de aliados de recaudo](../contabilidad/configuracion-contable.md) en la configuración contable. |

## Relacionados

- [¿Cómo creo un medio de pago y por qué no me sale Crédito en el POS?](medios-de-pago.md)
- [¿Cómo hago la configuración contable inicial?](../contabilidad/configuracion-contable.md)
- [¿Cómo registro un pago de un cliente?](../finanzas/registrar-ingreso.md)
