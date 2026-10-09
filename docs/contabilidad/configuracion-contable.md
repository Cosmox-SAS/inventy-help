---
title: "¿Cómo hago la configuración contable inicial?"
description: "Pasos para configurar las cuentas que Inventy usa en compras, anticipos y notas crédito."
estado: pendiente-validacion
tipo: rapida
modulo: contabilidad
menu: "Contabilidad › Configuración"
permisos:
  - Ver configuración contable
revisado: 2026-10-09
tags:
  - Contabilidad
  - Configuración
---

# ¿Cómo hago la configuración contable inicial?

<p class="tambien-se-busca">También se busca como: configuración contable, cuentas a pagar, cuenta de proveedores, no hay cuentas configuradas, cuenta de anticipos, ajuste al peso, parametrizar contabilidad.</p>

**Antes de empezar:** carga primero las [cuentas auxiliares por defecto](cuentas-auxiliares.md): asignan casi todo solo.

## Pasos

**Paso 1.** Ingresa a <span class="ruta">Contabilidad › Configuración</span>.

![Paso 1: pantalla Configuración Contable](../assets/capturas/contabilidad/configuracion-contable/paso-1.webp)

**Paso 2.** En **Cuentas a Pagar (Compras)**, haz clic en **Agregar cuenta** y elige la cuenta de proveedores (ej. *Proveedores nacionales*). Puedes agregar varias: aparecerán en cada factura de compra.

![Paso 2: bloque Cuentas a Pagar](../assets/capturas/contabilidad/configuracion-contable/paso-2.webp)

**Paso 3.** En **Anticipos de Clientes**, revisa la **Cuenta de anticipos** (pasivo donde queda el dinero que el cliente paga por adelantado).

![Paso 3: bloque Anticipos de Clientes](../assets/capturas/contabilidad/configuracion-contable/paso-3.webp)

**Paso 4.** En **Notas Crédito de Clientes**, revisa la cuenta del saldo a favor que generan las devoluciones.

![Paso 4: bloque Notas Crédito de Clientes](../assets/capturas/contabilidad/configuracion-contable/paso-4.webp)

**Paso 5.** En **Anticipo a Proveedores**, revisa la **Cuenta de anticipo** (activo).

![Paso 5: bloque Anticipo a Proveedores](../assets/capturas/contabilidad/configuracion-contable/paso-5.webp)

✅ **Listo:** los cambios se guardan solos (verás *Configuración actualizada.*). Ya puedes registrar compras, anticipos y devoluciones con contabilidad.

!!! info "¿Y el ajuste al peso?"
    Ya no está en esta pantalla. Su cuenta y su tope ahora se configuran en los conceptos **Ajuste al peso (descuento)** y **Ajuste al peso (cargo)** de <span class="ruta">Tesorería › Cartera › Conceptos de ajuste de pagos</span>. Ver [¿Cómo creo un concepto de ajuste de pagos?](../finanzas/conceptos-ajuste-pagos.md).

## Si algo falla

| Problema | Solución |
|---|---|
| Al registrar una compra: *No hay cuentas configuradas. Configura las cuentas en Contabilidad → Configuración.* | Agrega al menos una cuenta en **Cuentas a Pagar (Compras)** (paso 2). |
| No aparecen cuentas para elegir | Carga las [cuentas auxiliares por defecto](cuentas-auxiliares.md) o crea la que necesites. |
| No veo el menú Configuración en Contabilidad | Tu rol necesita el permiso de configuración contable. |
| No encuentro **Ajuste al Peso** | Ahora está en <span class="ruta">Tesorería › Cartera › Conceptos de ajuste de pagos</span>. |

## Relacionados

- [¿Cómo se implementan las cuentas auxiliares?](cuentas-auxiliares.md)
- [¿Cómo funciona la contabilidad en Inventy?](como-funciona.md)
- [¿Cómo registro una factura de compra?](../compras/registrar-factura-compra.md)
