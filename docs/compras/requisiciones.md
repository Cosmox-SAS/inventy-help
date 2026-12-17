---
title: "¿Cómo pido mercancía a compras con una requisición?"
description: "Pasos para que una sede pida mercancía a compras y para que compras la gestione."
estado: borrador
tipo: rapida
modulo: compras
menu: "Compras › Operación › Requisiciones"
permisos: []
revisado: 2026-10-21
tags:
  - Compras
  - Requisiciones
---

# ¿Cómo pido mercancía a compras con una requisición?

<p class="tambien-se-busca">También se busca como: requisición, pedido interno, solicitud de compra, pedir mercancía, reabastecer sede, pedido a compras.</p>

**Antes de empezar:** el administrador debe activar **Habilitar requisiciones** en <span class="ruta">Configuración › Módulos</span> ([¿Cómo activo o desactivo módulos?](../primeros-pasos/activar-modulos.md)).

## Pasos

**Pedir** (sede)

**Paso 1.** Ingresa a <span class="ruta">Compras › Operación › Requisiciones</span> y haz clic en **Nueva requisición**.

![Paso 1: lista de requisiciones con el botón Nueva requisición](../assets/capturas/compras/requisiciones/paso-1.png)

**Paso 2.** En **Datos de la requisición**, selecciona la **Sede que solicita** y la **Fecha en que se necesita**.

![Paso 2: datos de la requisición](../assets/capturas/compras/requisiciones/paso-2.png)

**Paso 3.** En **Productos que se necesitan**, busca el producto y escribe la **Cantidad**. Para pedir otro producto, haz clic en **Agregar producto**.

![Paso 3: productos de la requisición](../assets/capturas/compras/requisiciones/paso-3.png)

**Paso 4.** Haz clic en **Enviar a compras**. Si aún no está lista, haz clic en **Guardar borrador**.

![Paso 4: botón Enviar a compras](../assets/capturas/compras/requisiciones/paso-4.png)

**Gestionar** (compras)

**Paso 5.** En <span class="ruta">Compras › Operación › Requisiciones</span>, haz clic en la requisición.

![Paso 5: requisición enviada en la lista](../assets/capturas/compras/requisiciones/paso-5.png)

**Paso 6.** En cada producto, revisa la **Cantidad a suministrar**, haz clic en **Agregar gestión** y elige la **Gestión** (**Traslado**, **Orden de compra**, **Preorden** o **Rechazo**) con su **Cantidad**.

![Paso 6: gestión de un producto de la requisición](../assets/capturas/compras/requisiciones/paso-6.png)

**Paso 7.** Haz clic en **Registrar gestión**.

![Paso 7: botón Registrar gestión](../assets/capturas/compras/requisiciones/paso-7.png)

✅ **Listo:** la requisición queda **En gestión** o **Resuelta**, según lo que se gestionó.

## Si algo falla

| Problema | Solución |
|---|---|
| No aparece **Requisiciones** en el menú de Compras. | Activa **Habilitar requisiciones** en Configuración › Módulos y revisa tus permisos. |
| Necesito cambiar una requisición enviada. | Solo se edita en **Borrador**; si ya no se necesita y compras aún no la gestiona, haz clic en **Anular**. |
| Elegí **Rechazo** y no me deja guardar. | Escribe el **Motivo del rechazo**. |

## Relacionados

- [¿Cómo creo un proveedor?](crear-proveedor.md)
- [¿Cómo hago un traslado entre sedes?](../productos-inventario/traslados.md)
- [¿Qué debo pedir? Sugerido de compras](sugerido-compras.md)
