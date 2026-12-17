---
title: "¿Cómo aplico un descuento por pronto pago de un proveedor?"
description: "Pasos para configurar el descuento por pronto pago, habilitarlo en el proveedor y aplicarlo al pagarle una factura de compra en Egresos."
estado: borrador
tipo: rapida
modulo: finanzas
menu: "Tesorería › Egresos"
permisos:
  - Gestionar egresos
  - Gestionar configuración de cartera
  - Editar proveedores
revisado: 2026-12-15
tags:
  - Tesorería
  - Proveedores
  - Descuentos
---

# ¿Cómo aplico un descuento por pronto pago de un proveedor?

<p class="tambien-se-busca">También se busca como: descuento pronto pago proveedores, descuento por pago anticipado, descuento financiero, descuento condicionado, pagar con descuento, descuento en egreso, el proveedor no tiene habilitados los descuentos por pago, no tiene un porcentaje máximo configurado.</p>

**Antes de empezar:** la factura del proveedor debe estar registrada ([factura de compra](../compras/registrar-factura-compra.md)). Los pasos 1 a 4 se hacen una sola vez; después, cada pago empieza en el paso 5.

## Pasos

**Paso 1.** Ingresa a <span class="ruta">Tesorería › Cartera › Conceptos de ajuste de pagos</span>. En la fila **Descuento pronto pago proveedores**, abre el menú de **Acciones** y haz clic en **Editar**.

![Paso 1: concepto Descuento pronto pago proveedores](../assets/capturas/finanzas/descuento-pronto-pago-proveedores/paso-1.png)

**Paso 2.** En **Máximo sobre el total de la factura (%)**, escribe el porcentaje más alto que tus proveedores te descuentan (ej. *2*). Viene en 0, y con 0 no deja aplicar ningún descuento. Revisa la **Cuenta contable**, el ingreso donde queda el descuento (por defecto *421040 — Descuentos comerciales condicionados recibidos*), deja marcada **Solo para terceros con descuentos por pago habilitados** y haz clic en **Guardar**.

![Paso 2: máximo sobre el total de la factura](../assets/capturas/finanzas/descuento-pronto-pago-proveedores/paso-2.png)

**Paso 3.** Ingresa a <span class="ruta">Compras › Proveedores</span> y abre para editar el proveedor que te da el descuento.

![Paso 3: lista de proveedores](../assets/capturas/finanzas/descuento-pronto-pago-proveedores/paso-3.png)

**Paso 4.** En **Datos del proveedor**, marca **Habilitar descuentos por pronto pago** y haz clic en **Actualizar proveedor**.

![Paso 4: casilla Habilitar descuentos por pronto pago](../assets/capturas/finanzas/descuento-pronto-pago-proveedores/paso-4.png)

**Paso 5.** Ingresa a <span class="ruta">Tesorería › Egresos</span>, haz clic en **Nuevo egreso** y elige **Tipo de movimiento**: **Pago a proveedor** y el **Proveedor**. Completa la información del pago como en [¿Cómo registro un pago a un proveedor?](registrar-egreso.md).

![Paso 5: egreso con el proveedor elegido](../assets/capturas/finanzas/descuento-pronto-pago-proveedores/paso-5.png)

**Paso 6.** En **Distribución del egreso**, en la columna **Ajustes** de la factura, haz clic en **+ Agregar**.

![Paso 6: columna Ajustes de la factura](../assets/capturas/finanzas/descuento-pronto-pago-proveedores/paso-6.png)

**Paso 7.** Haz clic en **Agregar ajuste**, elige el **Concepto** **Descuento pronto pago proveedores**, escribe el **Valor** del descuento (debajo verás cuánto tienes **Disponible**) y haz clic en **Aplicar**.

![Paso 7: ventana de ajustes con el descuento](../assets/capturas/finanzas/descuento-pronto-pago-proveedores/paso-7.png)

**Paso 8.** Escribe el **Valor abono**, que es lo que de verdad pagas: el saldo menos el descuento. Por ejemplo, una factura de $1.170.000 con 2 % de descuento: **Valor** del descuento $23.400 y **Valor abono** $1.146.600 (el mismo **Egreso Total**). Revisa que abajo diga **Distribución completa** y haz clic en **Finalizar**.

![Paso 8: distribución con el descuento aplicado](../assets/capturas/finanzas/descuento-pronto-pago-proveedores/paso-8.png)

✅ **Listo:** la factura del proveedor baja por el valor pagado más el descuento, y el descuento queda registrado como ingreso en la cuenta del concepto.

!!! note "No confundir con el descuento del proveedor"
    El campo **Descuento del proveedor (%)** de la ficha del proveedor es otra cosa. El descuento por pronto pago se aplica al **pagar** la factura, en Egresos, y solo si el proveedor tiene marcada **Habilitar descuentos por pronto pago**.

## Si algo falla

| Problema | Solución |
|---|---|
| En **Conceptos no disponibles**: *El proveedor no tiene habilitados los descuentos por pago.* | Marca **Habilitar descuentos por pronto pago** en el proveedor (paso 4). |
| En **Conceptos no disponibles**: *No tiene un porcentaje máximo configurado.* | Pon el **Máximo sobre el total de la factura (%)** del concepto (paso 2). |
| *Configura la cuenta contable del concepto…* | Elige la **Cuenta contable** del concepto (paso 2). |
| No veo **Editar** en el concepto | Tu rol necesita el permiso **Gestionar configuración de cartera**. |
| *Supera el disponible del concepto* | El descuento pasa del porcentaje máximo sobre el total de la factura, contando los descuentos ya aplicados en pagos anteriores. Baja el **Valor**. |
| *El monto, los ajustes y las retenciones exceden el saldo pendiente de la factura.* | Baja el **Valor abono**: con el descuento, pagas el saldo menos el descuento. |

## Relacionados

- [¿Cómo registro un pago a un proveedor?](registrar-egreso.md)
- [¿Cómo creo un proveedor?](../compras/crear-proveedor.md)
- [¿Cómo registro una factura de compra?](../compras/registrar-factura-compra.md)
