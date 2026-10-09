---
title: "¿Cómo creo un concepto de ajuste de pagos?"
description: "Pasos para crear o editar los descuentos y cargos que se aplican a las facturas al registrar ingresos y egresos."
estado: borrador
tipo: rapida
modulo: finanzas
menu: "Tesorería › Cartera › Conceptos de ajuste de pagos"
permisos:
  - Ver conceptos de ajuste de pagos
  - Gestionar conceptos de ajuste de pagos
revisado: 2026-10-09
tags:
  - Cartera
  - Descuentos
---

# ¿Cómo creo un concepto de ajuste de pagos?

<p class="tambien-se-busca">También se busca como: ajuste al peso, descuento pronto pago, descuento máximo a clientes, descuento máximo a proveedores, cuenta de descuentos, comisión, cargo en un pago, tope del ajuste al peso.</p>

## Pasos

**Paso 1.** Ingresa a <span class="ruta">Tesorería › Cartera › Conceptos de ajuste de pagos</span>.

![Paso 1: pantalla Conceptos de ajuste](../assets/capturas/finanzas/conceptos-ajuste-pagos/paso-1.png)

**Paso 2.** Haz clic en **Nuevo concepto**. Para cambiar uno existente (por ejemplo **Ajuste al peso (descuento)** o **Descuento pronto pago clientes**), abre el menú de **Acciones** de su fila y haz clic en **Editar**.

![Paso 2: botón Nuevo concepto](../assets/capturas/finanzas/conceptos-ajuste-pagos/paso-2.png)

**Paso 3.** Escribe el **Nombre** y elige la **Naturaleza** (**Descuento** o **Cargo**) y **Se usa en** (**Ingresos**, **Egresos** o **Ambos**).

![Paso 3: Nombre, Naturaleza y Se usa en](../assets/capturas/finanzas/conceptos-ajuste-pagos/paso-3.png)

**Paso 4.** Elige la **Cuenta contable**. Este campo solo aparece si tienes el módulo de Contabilidad.

![Paso 4: campo Cuenta contable](../assets/capturas/finanzas/conceptos-ajuste-pagos/paso-4.png)

**Paso 5.** Si quieres un tope, completa **Monto máximo por pago (COP)** o **Máximo sobre el total de la factura (%)**. Vacío = sin límite.

![Paso 5: límites del concepto](../assets/capturas/finanzas/conceptos-ajuste-pagos/paso-5.png)

**Paso 6.** Marca **Solo para terceros con descuentos por pago habilitados** si aplica, deja marcado **Activo** y haz clic en **Guardar**.

![Paso 6: botón Guardar](../assets/capturas/finanzas/conceptos-ajuste-pagos/paso-6.png)

✅ **Listo:** verás *Concepto de ajuste creado exitosamente.* y el concepto queda disponible al registrar ingresos o egresos.

## Si algo falla

| Problema | Solución |
|---|---|
| No veo el botón **Nuevo concepto** ni las **Acciones** | Tu rol necesita el permiso **Gestionar conceptos de ajuste de pagos**. |
| No puedo cambiar **Naturaleza** ni **Se usa en** | Es un concepto del sistema (etiqueta **Sistema**): solo cambian su cuenta, límites y estado. |
| *Los conceptos del sistema no se pueden eliminar. Desactívalo en lugar de eliminarlo.* | Usa **Desactivar** en **Acciones**. |
| *Este concepto ya se usó en pagos y no se puede eliminar. Desactívalo en lugar de eliminarlo.* | Usa **Desactivar** en **Acciones**. |
| Los descuentos por pronto pago no me dejan aplicar nada | Vienen con **Máximo sobre el total de la factura (%)** en 0. Edítalos y pon el porcentaje permitido. |

## Relacionados

- [¿Cómo registro un pago de un cliente?](registrar-ingreso.md)
- [¿Cómo registro un pago a un proveedor?](registrar-egreso.md)
- [¿Cómo hago la configuración contable inicial?](../contabilidad/configuracion-contable.md)
