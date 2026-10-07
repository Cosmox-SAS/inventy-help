---
title: "¿Cómo configuro un aliado de recaudo?"
description: "Pasos para dejar listo un aliado como Addi, Sistecrédito o una transportadora contra entrega y usarlo como medio de pago."
estado: borrador
tipo: rapida
modulo: ventas
menu: "Ventas › Aliados de recaudo"
permisos:
  - Ver medios de pago
  - Crear medios de pago
  - Editar medios de pago
revisado: 2026-10-07
tags:
  - Ventas
  - Medios de pago
---

# ¿Cómo configuro un aliado de recaudo?

<p class="tambien-se-busca">También se busca como: Addi, Sistecrédito, contra entrega, pago contra entrega, Interrapidísimo, Servientrega, Coordinadora, Envía, venta financiada, recaudo por tercero.</p>

**Antes de empezar:** activa **Aliados de recaudo** en <span class="ruta">Configuración › Módulos › Ventas</span> ([ver opciones](../primeros-pasos/opciones-modulos.md)). El aliado necesita un proveedor: si no existe, [créalo](../compras/crear-proveedor.md) o créalo desde el mismo formulario.

## Pasos

**Paso 1.** Ingresa a <span class="ruta">Ventas › Aliados de recaudo</span>. Los aliados marcados **Predeterminado** ya vienen creados.

![Paso 1: listado de aliados de recaudo](../assets/capturas/ventas/aliados-de-recaudo/paso-1.png)

**Paso 2.** Haz clic en **Editar** en el aliado que usas, o en **Nuevo aliado** si no está en la lista.

![Paso 2: botones Editar y Nuevo aliado](../assets/capturas/ventas/aliados-de-recaudo/paso-2.png)

**Paso 3.** Completa **Nombre**, **Tipo** (**Crédito** o **Contra entrega**), **Plazo de consignación (días)** y **Proveedor**. Deja marcado **Activo**.

![Paso 3: formulario del aliado de recaudo](../assets/capturas/ventas/aliados-de-recaudo/paso-3.png)

**Paso 4.** Haz clic en **Guardar cambios** (o **Crear** si es nuevo).

![Paso 4: botón para guardar el aliado](../assets/capturas/ventas/aliados-de-recaudo/paso-4.png)

**Paso 5.** Ingresa a <span class="ruta">Ventas › Medios de Pago</span> y haz clic en **Nuevo medio de pago**.

![Paso 5: botón Nuevo medio de pago](../assets/capturas/ventas/aliados-de-recaudo/paso-5.png)

**Paso 6.** Escribe el **Nombre**, elige **Tipo** **Aliado de recaudo**, elige el **Aliado de recaudo** y haz clic en **Crear**.

![Paso 6: medio de pago con aliado de recaudo](../assets/capturas/ventas/aliados-de-recaudo/paso-6.png)

✅ **Listo:** el medio de pago ya se puede elegir al vender, y las ventas con ese aliado vencen según su plazo de consignación.

## Si algo falla

| Problema | Solución |
|---|---|
| No veo **Aliados de recaudo** en el menú | Activa la opción **Aliados de recaudo** en <span class="ruta">Configuración › Módulos › Ventas</span>. |
| El aliado dice **Sin proveedor** | Haz clic en **Editar** y elige el **Proveedor**. |
| *No hay aliados activos con proveedor.* | Activa el aliado y asígnale un proveedor en <span class="ruta">Ventas › Aliados de recaudo</span>. |
| *Ya existe un aliado con este nombre.* | Usa el aliado que ya existe o cambia el nombre. |
| No puedo eliminar un aliado **Predeterminado** | No se elimina: haz clic en **Desactivar**. |

## Relacionados

- [¿Cómo creo un proveedor?](../compras/crear-proveedor.md)
- [¿Cómo hago una factura de venta?](crear-factura-venta.md)
