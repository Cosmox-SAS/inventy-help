---
title: "¿Cómo manejo un plan separe?"
description: "Pasos para recibir los abonos de un plan separe como anticipos y entregar el producto cuando el cliente termine de pagar."
estado: borrador
tipo: rapida
modulo: finanzas
menu: "Tesorería › Ingresos"
permisos:
  - Gestionar ingresos
  - Ver cartera de clientes
revisado: 2026-12-17
search:
  boost: 2
tags:
  - Anticipos
  - Tesorería
  - POS
---

# ¿Cómo manejo un plan separe?

<p class="tambien-se-busca">También se busca como: plan separe, separado, apartado, sistema separe, abonos de un cliente, pagar por cuotas antes de llevarse el producto.</p>

**Qué es:** el cliente aparta un producto y lo paga en varios abonos; se lo lleva cuando completa el valor. En Inventy, **cada abono es un anticipo de cliente** y la venta se hace al final, usando ese saldo a favor.

**Antes de empezar:** debe existir un medio de pago de tipo **Anticipo de cliente** en <span class="ruta">Ventas › Ajustes › Medios de Pago</span> (ver [¿Cómo creo un medio de pago?](../ventas/medios-de-pago.md)).

!!! warning "El inventario no queda apartado"
    Mientras el cliente abona, el producto sigue disponible en Inventy y se puede vender a otra persona. Apártalo físicamente o márcalo en tu bodega. Si quieres dejar por escrito qué separó el cliente y a qué precio, hazle una [cotización](../ventas/cotizaciones.md): sirve de soporte, pero tampoco reserva el inventario.

## Pasos

### Recibir cada abono

**Paso 1.** Ingresa a <span class="ruta">Tesorería › Ingresos</span> y haz clic en **Nuevo ingreso**.

![Paso 1: botón Nuevo ingreso](../assets/capturas/finanzas/plan-separe/paso-1.png)

**Paso 2.** En **Tipo de movimiento** elige **Anticipo de cliente**. Elige el **Cliente**, el **Centro de costo**, la **Fecha del pago** y el **Destino** (**Banco** o **Caja**). Escribe el valor del abono en **Ingreso Total**.

![Paso 2: abono registrado como anticipo de cliente](../assets/capturas/finanzas/plan-separe/paso-2.png)

**Paso 3.** En **Observación** escribe qué separó el cliente (por ejemplo, *Plan separe: moto XYZ, abono 1*). Así lo identificas después en la lista de ingresos.

![Paso 3: campo Observación con el producto separado](../assets/capturas/finanzas/plan-separe/paso-3.png)

**Paso 4.** Haz clic en **Finalizar** y confirma con **Finalizar**. El abono queda con número **ING-** y se suma al **saldo a favor** del cliente.

![Paso 4: botón Finalizar](../assets/capturas/finanzas/plan-separe/paso-4.png)

Repite los pasos 1 a 4 con cada abono.

### Consultar lo que lleva abonado

**Paso 5.** Ingresa a <span class="ruta">Tesorería › Cartera › Saldos de clientes</span>, busca al cliente con **Buscar cliente...** y haz clic en su nombre. En **Anticipos** verás cada abono con su **Total**, lo **Aplicado** y el **Saldo** que le queda.

![Paso 5: anticipos del cliente en Saldos de clientes](../assets/capturas/finanzas/plan-separe/paso-5.png)

### Entregar el producto

**Paso 6.** Cuando el cliente complete el pago, ve al POS: agrega el producto, elige el cliente y haz clic en **Realizar venta**. En **Cobrar venta** elige **Anticipo de cliente**. Verás el **Saldo anticipo**.

![Paso 6: medio Anticipo de cliente en el POS](../assets/capturas/finanzas/plan-separe/paso-6.png)

**Paso 7.** Haz clic en **Agregar Anticipo de cliente**. En **Distribuir anticipo** haz clic en el **Saldo disponible** de cada abono (o escribe el valor en **Aplicar**) y haz clic en **Confirmar distribución**.

![Paso 7: ventana Distribuir anticipo con los abonos](../assets/capturas/finanzas/plan-separe/paso-7.png)

**Paso 8.** Si aparece **Faltante**, elige otro medio de pago (por ejemplo **Efectivo**) y haz clic en **Exacto**. Luego haz clic en **Confirmar cobro**.

![Paso 8: botón Confirmar cobro](../assets/capturas/finanzas/plan-separe/paso-8.png)

✅ **Listo:** la venta queda pagada con los abonos, el inventario sale en ese momento y el saldo a favor del cliente baja en lo que usaste.

!!! info "¿Y en la contabilidad?"
    Cada abono queda como un **anticipo de cliente**: es plata que le debes al cliente, no una venta. El ingreso por la venta y la salida del inventario se registran solo cuando haces la venta del paso 6.

!!! tip "Si el cliente desiste"
    Los abonos siguen como saldo a favor y puede usarlos en otra compra. Si le devuelves el dinero, regístralo en <span class="ruta">Tesorería › Egresos</span> con el tipo **Devolución a cliente**, que descuenta el saldo de sus anticipos.

## Si algo falla

| Problema | Solución |
|---|---|
| No aparece **Anticipo de cliente** en el POS | El cliente no tiene saldo, o no existe el medio de pago de ese tipo. |
| *Selecciona a qué anticipos aplicar el pago.* | Haz clic en **Agregar Anticipo de cliente** y completa **Distribuir anticipo** (paso 7). |
| *Este cliente no tiene anticipos disponibles* | Los abonos no se finalizaron o se registraron con otro cliente. Revisa sus anticipos en **Saldos de clientes** (paso 5). |
| El producto ya no está cuando el cliente termina de pagar | Inventy no aparta el inventario. Sepáralo físicamente desde el primer abono. |
| En la factura de venta no me deja usar solo una parte del saldo | En **Facturas** el anticipo debe cubrir el total. Para completar con otro medio, usa el POS. |

## Relacionados

- [¿Qué es un anticipo y cómo se maneja en Inventy?](anticipos.md)
- [¿Cómo registro un pago de un cliente?](registrar-ingreso.md)
- [¿Cómo veo cuánto me deben mis clientes?](cartera-clientes.md)
- [¿Cómo vendo en el POS?](../pos/vender-en-pos.md)
