---
title: "¿Cómo calculo y pago las comisiones de los vendedores?"
description: "Pasos para crear un plan de comisión, asignarlo a cada vendedor, cerrar el mes y pagar la comisión por nómina o como cuenta por pagar."
estado: borrador
tipo: rapida
modulo: ventas
menu: "Ventas › Ajustes › Planes de comisión"
permisos:
  - Configurar comisiones de vendedores
  - Ver liquidación de comisiones
revisado: 2026-12-11
tags:
  - Ventas
  - Vendedores
  - Nómina
---

# ¿Cómo calculo y pago las comisiones de los vendedores?

<p class="tambien-se-busca">También se busca como: comisión de ventas, comisiones de vendedores, plan de comisión, liquidar comisiones, meta de ventas, comisión por recaudo, pagar comisión en nómina.</p>

**Antes de empezar:** el vendedor debe estar creado en <span class="ruta">Ventas › Ajustes › Vendedores</span> y cada venta debe tener su vendedor asignado. Inventy calcula la comisión sin IVA y descontando las devoluciones.

## Pasos

**Paso 1.** Ingresa a <span class="ruta">Ventas › Ajustes › Planes de comisión</span> y haz clic en **Nuevo plan**.

![Paso 1: botón Nuevo plan](../assets/capturas/recursos-humanos/comisiones-vendedores/paso-1.png)

**Paso 2.** En **Datos del plan**, escribe el **Nombre** y elige en **Comisión por** cómo se calcula:

- **Total de ventas** o **Utilidad de la venta**: escribe el **Porcentaje de comisión**.
- **Rangos de cumplimiento de meta**: en cada rango escribe **Desde cumplimiento (%)** y **Comisión (%)**. Para otro rango, haz clic en **Agregar rango**. Por debajo del primer rango no hay comisión.

Si las ventas a crédito solo deben pagar comisión cuando se cobran, activa **Condicionar al recaudo de cartera** y escribe el **Plazo máximo (días desde la factura)**. Lo que se cobre después de ese plazo pierde la comisión. En cada rango de recaudo, escribe **Pagada hasta (días de mora)** y cuánto **Gana (% de la comisión)**; si falta, Inventy agrega al guardar el rango de pago a tiempo (0 días) con el 100 %. Las ventas de contado siempre pagan la comisión completa. Haz clic en **Crear plan**.

![Paso 2: datos del plan de comisión](../assets/capturas/recursos-humanos/comisiones-vendedores/paso-2.png)

**Paso 3.** Abre la pestaña **Comisiones por vendedor** y haz clic en **Asignar comisión**.

![Paso 3: pestaña Comisiones por vendedor y botón Asignar comisión](../assets/capturas/recursos-humanos/comisiones-vendedores/paso-3.png)

**Paso 4.** Elige el **Vendedor**, el **Año** y, si tu empresa usa líneas de negocio, la **Línea de negocio**. En **Aplica a**, elige qué ventas cuentan (**Todas las ventas**, **Grupo**, **Subgrupo**, **Marca** o **Artículo**). En **Plan de comisión**, elige el plan. Si el plan es por rangos, escribe en **Metas mensuales** las ventas sin IVA que debe alcanzar cada mes. Haz clic en **Asignar comisión**.

![Paso 4: vendedor, alcance, plan y metas](../assets/capturas/recursos-humanos/comisiones-vendedores/paso-4.png)

**Paso 5.** Al terminar el mes, ingresa a <span class="ruta">Ventas › Reportes › Comisiones de vendedores</span>, elige el **Año** y el **Mes** y revisa lo **Causada**, **Ganada**, **Pendiente** y **Perdida** de cada vendedor. Cuando esté correcto, haz clic en **Cerrar mes** y confirma.

![Paso 5: liquidación del mes y botón Cerrar mes](../assets/capturas/recursos-humanos/comisiones-vendedores/paso-5.png)

**Paso 6.** Haz clic en **Liquidar comisiones**. Marca los vendedores, elige en **Pagar por** si se paga por **Nómina** o como **Cuenta por pagar** y haz clic en **Liquidar seleccionados**.

![Paso 6: vendedores a liquidar con Pagar por](../assets/capturas/recursos-humanos/comisiones-vendedores/paso-6.png)

✅ **Listo:** con **Nómina**, el vendedor recibe una novedad de comisión en el período de nómina. Con **Cuenta por pagar**, Inventy crea una factura de compra a su nombre con el servicio de comisiones.

## Si algo falla

| Problema | Solución |
|---|---|
| En **Pagar por** no aparece **Nómina**. | El tercero del vendedor debe estar registrado como [empleado](registrar-empleado.md), activo y con un contrato vigente en la fecha de la liquidación. |
| En **Pagar por** no aparece **Cuenta por pagar**. | Activa el módulo de **Compras** ([¿Cómo activo o desactivo módulos?](../primeros-pasos/activar-modulos.md)). |
| *Falta configurar el servicio, su cuenta de gasto o la cuenta por pagar de comisiones…* | En **Servicio de la cuenta por pagar**, elige el servicio de comisiones. Pide a tu contador que le configure la cuenta de gasto y que revise la cuenta por pagar de comisiones en <span class="ruta">Contabilidad › Configuración</span>. |
| Necesito corregir un mes cerrado. | En la liquidación del mes, haz clic en **Reabrir**. No se puede reabrir si la nómina ya procesó la novedad o si la cuenta por pagar tiene pagos. |
| Un vendedor solo debe ver su propia comisión. | Dale el permiso **Ver mi liquidación de comisiones** y vincula su usuario al vendedor. |
| Faltan ventas de un vendedor. | Solo cuentan las ventas con ese vendedor asignado y dentro del alcance de su comisión (**Aplica a**). |

## Relacionados

- [¿Cómo registro una novedad de nómina?](registrar-novedad.md)
- [¿Cómo liquido y pago la nómina?](liquidar-nomina.md)
- [¿Cómo veo cuánto vendió cada vendedor?](../ventas/ventas-por-vendedor.md)
