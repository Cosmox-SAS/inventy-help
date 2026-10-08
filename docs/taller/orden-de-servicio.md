---
title: "¿Cómo recibo un vehículo y creo una orden de servicio?"
description: "Pasos para recibir un vehículo en el taller, facturar el trabajo y entregarlo, de principio a fin."
estado: borrador
tipo: rapida
modulo: taller
menu: "Taller › Órdenes de servicio"
permisos:
  - Ver órdenes de servicio
  - Crear órdenes de servicio
  - Crear vehículos de clientes
  - Cambiar el estado de órdenes de servicio
  - Facturar órdenes de servicio
revisado: 2026-10-08
tags:
  - Taller
  - Órdenes de servicio
---

# ¿Cómo recibo un vehículo y creo una orden de servicio?

<p class="tambien-se-busca">También se busca como: orden de servicio, orden de trabajo, recibir moto, recibir carro, ingreso al taller, facturar reparación, entregar vehículo.</p>

**Antes de empezar:** el módulo **Taller** debe estar activo (ver [Taller](index.md)) y el cliente debe existir ([¿Cómo creo un cliente?](../ventas/crear-cliente.md)).

## Pasos

**Recibir el vehículo**

**Paso 1.** Ingresa a <span class="ruta">Taller › Órdenes de servicio</span> y haz clic en **Nueva orden**.

![Paso 1: botón Nueva orden](../assets/capturas/taller/orden-de-servicio/paso-1.png)

**Paso 2.** En **Cliente y vehículo** elige la **Sede**, el **Cliente** y el **Vehículo**. Si el vehículo no está, haz clic en el botón **+** (**Nuevo vehículo**), llena **ID / número de motor**, **Marca**, **Tipo de vehículo** y **Tipo de uso**, y haz clic en **Guardar vehículo**. Si quieres, elige el **Técnico**.

![Paso 2: sección Cliente y vehículo](../assets/capturas/taller/orden-de-servicio/paso-2.png)

**Paso 3.** En **Ingreso** revisa la **Fecha de ingreso** y llena **Fecha de compromiso**, **Kilometraje / horas** y **Medio de llegada**. Completa **Observaciones** y **Accesorios recibidos**.

![Paso 3: secciones Ingreso, Observaciones y Accesorios recibidos](../assets/capturas/taller/orden-de-servicio/paso-3.png)

**Paso 4.** En **Servicios y repuestos** haz clic en **Agregar nueva línea** y agrega cada servicio o repuesto con su cantidad.

![Paso 4: sección Servicios y repuestos](../assets/capturas/taller/orden-de-servicio/paso-4.png)

**Paso 5.** Haz clic en **Crear orden**. La orden queda **Recibida**.

![Paso 5: botón Crear orden](../assets/capturas/taller/orden-de-servicio/paso-5.png)

**Hacer el trabajo**

**Paso 6.** En la orden, haz clic en **Cambiar estado**, elige el **Nuevo estado** (**En proceso**, **Esperando repuestos** o **Finalizada**) y haz clic en **Cambiar estado**. Repite hasta dejarla **Finalizada**.

![Paso 6: ventana Cambiar estado](../assets/capturas/taller/orden-de-servicio/paso-6.png)

**Facturar y entregar**

**Paso 7.** Con la orden **Finalizada**, haz clic en **Generar factura**. Elige la **Forma de pago** (**Contado** o **Crédito**); si es de contado, elige el **Medio de pago** y el **Monto**. Haz clic en **Generar factura**.

![Paso 7: ventana Generar factura](../assets/capturas/taller/orden-de-servicio/paso-7.png)

**Paso 8.** Al entregar el vehículo, haz clic en **Cambiar estado**, elige **Entregada** y haz clic en **Cambiar estado**. El acta se descarga en **Más acciones › PDF entrega**.

![Paso 8: orden Entregada y menú Más acciones](../assets/capturas/taller/orden-de-servicio/paso-8.png)

✅ **Listo:** la orden queda **Entregada** y su factura aparece en **Documentos enlazados**.

## Si algo falla

| Problema | Solución |
|---|---|
| El campo **Vehículo** dice *Seleccione primero el cliente* | Elige primero el **Cliente**. |
| *Ya existe un vehículo con este ID / número de motor.* | El vehículo ya está registrado: búscalo en **Vehículo**. |
| *El vehículo seleccionado no pertenece al cliente.* | Elige un vehículo de ese cliente o créalo con **Nuevo vehículo**. |
| No aparece **Generar factura** | La orden debe estar **Finalizada** y tu rol necesita **Facturar órdenes de servicio**. |
| *La orden no tiene líneas para facturar.* | Haz clic en **Editar** y agrega servicios o repuestos. |
| *La suma de los pagos debe ser igual al total de la factura.* | Ajusta los **Monto** hasta que *Por pagar* quede en cero. |
| El cliente retiró el vehículo sin reparar | Antes de facturar, usa **Anular** y escribe el **Motivo**. |

## Relacionados

- [¿Cómo creo un cliente?](../ventas/crear-cliente.md)
- [¿Cómo hago una factura de venta?](../ventas/crear-factura-venta.md)
- [¿Cómo creo un medio de pago?](../ventas/medios-de-pago.md)
