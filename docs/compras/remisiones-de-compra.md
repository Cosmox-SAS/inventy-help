---
title: ¿Cómo registro una remisión de compra?
description: "Pasos para registrar la mercancía que entrega un proveedor antes de recibir su factura."
estado: borrador
tipo: rapida
modulo: compras
menu: Compras › Remisiones de compra
permisos: []
revisado: 2026-10-05
tags:
  - Compras
  - Remisiones
---

# ¿Cómo registro una remisión de compra?

<p class="tambien-se-busca">También se busca como: remisión del proveedor, recibir mercancía sin factura, entrada de mercancía, nota de entrega.</p>

**Antes de empezar:** activa **Habilitar remisiones de compra** en <span class="ruta">Configuración › Módulos › Compras</span>.

## Pasos

**Paso 1.** Ingresa a <span class="ruta">Compras › Remisiones de compra</span> y haz clic en **Nueva remisión**.

![Paso 1: lista de remisiones de compra y botón Nueva remisión](../assets/capturas/compras/remisiones-de-compra/paso-1.png)

**Paso 2.** Si la mercancía viene de una orden, búscala en **Desde orden de compra**. Si no, elige el **Proveedor** y la **Sede**.

![Paso 2: sección Datos de la remisión](../assets/capturas/compras/remisiones-de-compra/paso-2.png)

**Paso 3.** Revisa la **Fecha de recepción** y escribe el **N.º remisión del proveedor**.

![Paso 3: Fecha de recepción y N.º remisión del proveedor](../assets/capturas/compras/remisiones-de-compra/paso-3.png)

**Paso 4.** En **Productos recibidos**, haz clic en **Agregar producto** y escribe la **Cantidad** y el **Costo unitario**. Repite por cada producto.

![Paso 4: sección Productos recibidos](../assets/capturas/compras/remisiones-de-compra/paso-4.png)

**Paso 5.** Si hubo flete, elige el **Tipo** en la sección **Flete**; si no, deja **Sin flete**.

![Paso 5: sección Flete](../assets/capturas/compras/remisiones-de-compra/paso-5.png)

**Paso 6.** Haz clic en **Registrar remisión**.

![Paso 6: botón Registrar remisión](../assets/capturas/compras/remisiones-de-compra/paso-6.png)

✅ **Listo:** la mercancía entra al inventario. Cuando llegue la factura del proveedor, la cruzas con la remisión.

## Si algo falla

| Problema | Solución |
|---|---|
| No veo **Remisiones de compra** en el menú | Activa **Habilitar remisiones de compra** en <span class="ruta">Configuración › Módulos › Compras</span>. |
| No puedo cambiar el proveedor ni la sede | La remisión viene de una orden. Haz clic en **Quitar orden** para registrarla sin orden. |
| Me equivoqué en la remisión | Ábrela y anúlala: se revierte la entrada de inventario y lo recibido de la orden de compra. |

## Relacionados

- [¿Cómo registro una factura de compra?](registrar-factura-compra.md)
- [¿Cómo creo un proveedor?](crear-proveedor.md)
