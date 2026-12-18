---
title: "¿Cómo creo un medio de pago y por qué no me sale Crédito en el POS?"
description: "Pasos para crear medios de pago (Nequi, datáfono, transferencia, aliados de recaudo como Addi o Sistecrédito) y qué necesita el cliente para que el POS ofrezca Crédito."
estado: pendiente-validacion
tipo: rapida
modulo: ventas
menu: "Ventas › Ajustes › Medios de Pago"
permisos:
  - Ver medios de pago
  - Crear medios de pago
revisado: 2026-12-18
search:
  boost: 2
tags:
  - Ventas
  - POS
  - Medios de pago
  - Crédito
---

# ¿Cómo creo un medio de pago y por qué no me sale Crédito en el POS?

<p class="tambien-se-busca">También se busca como: medio de pago, forma de pago, agregar medio de pago, Nequi, Daviplata, datáfono, tarjeta, transferencia, vender a crédito, fiado, crédito en el POS, no aparece crédito, cupo del cliente, Addi, Sistecrédito, Payloo, aliado de recaudo como medio de pago.</p>

**Qué es:** las opciones con las que te pagan en el POS y en las facturas. Inventy ya trae **Efectivo**, **Transferencia**, **Crédito**, **Anticipo de cliente** y **Nota crédito**: solo creas los adicionales (ej. *Nequi*, *Datáfono Bancolombia*, *Addi*).

!!! info "¿Quieres vender a crédito?"
    **No crees un medio de pago Crédito:** ya existe y solo puede haber uno. Para que aparezca al cobrar, mira [¿Por qué no me sale Crédito en el POS?](#por-que-no-me-sale-credito-en-el-pos).

**Antes de empezar:** para transferencias y tarjetas, crea la cuenta bancaria donde entra el dinero en <span class="ruta">Tesorería › Cuentas bancarias</span>.

## Pasos

### Nequi, transferencia o tarjeta

**Paso 1.** Ingresa a <span class="ruta">Ventas › Ajustes › Medios de Pago</span> y haz clic en **Nuevo medio de pago**.

![Paso 1: lista de medios de pago y botón Nuevo medio de pago](../assets/capturas/ventas/medios-de-pago/paso-1.png)

**Paso 2.** Escribe el **Nombre** (ej. *Nequi*) y elige el **Tipo**: **Transferencia**, **Tarjeta de crédito** o **Tarjeta débito**. Deja marcado **Activo**.

![Paso 2: Nombre, Tipo y Activo](../assets/capturas/ventas/medios-de-pago/paso-2.png)

**Paso 3.** En **Cuentas bancarias por sede**, elige la cuenta de cada sede, o usa **Aplicar a todas las sedes**.

![Paso 3: Cuentas bancarias por sede](../assets/capturas/ventas/medios-de-pago/paso-3.png)

**Paso 4.** Haz clic en **Crear**.

![Paso 4: botón Crear](../assets/capturas/ventas/medios-de-pago/paso-4.png)

### Addi, Sistecrédito, Payloo u otro aliado de recaudo

Un **aliado de recaudo** cobra la venta por ti y te liquida después. Primero se crea el **aliado** y después su **medio de pago**. En el ejemplo, *Payloo*.

**Paso 5.** Activa la opción (una sola vez): ingresa a <span class="ruta">Configuración › Módulos</span>, elige **Ventas** y enciende **Aliados de recaudo**.

![Paso 5: opción Aliados de recaudo en Módulos › Ventas](../assets/capturas/ventas/medios-de-pago/paso-5.png)

**Paso 6.** Ingresa a <span class="ruta">Ventas › Ajustes › Aliados de recaudo</span> y haz clic en **Nuevo aliado**.

![Paso 6: botón Nuevo aliado](../assets/capturas/ventas/medios-de-pago/paso-6.png)

**Paso 7.** Escribe el **Nombre** (*Payloo*), elige el **Tipo** (**Crédito** para Addi, Sistecrédito o Payloo; **Contra entrega** para una transportadora) y escribe el **Plazo de consignación (días)**: los días que tarda el aliado en pagarte.

![Paso 7: Nombre, Tipo y Plazo de consignación del aliado](../assets/capturas/ventas/medios-de-pago/paso-7.png)

**Paso 8.** En **Proveedor** busca la empresa del aliado; si no existe, créala con el botón **+**. Deja marcado **Activo** y haz clic en **Crear**.

![Paso 8: Proveedor del aliado y botón Crear](../assets/capturas/ventas/medios-de-pago/paso-8.png)

!!! warning "Sin proveedor no hay medio de pago"
    El campo **Proveedor** no es obligatorio en el aliado, pero un aliado sin proveedor **no aparece** al crear el medio de pago. Las comisiones del aliado se registran como compras a ese proveedor.

**Paso 9.** Ingresa a <span class="ruta">Ventas › Ajustes › Medios de Pago</span> y haz clic en **Nuevo medio de pago**. Escribe el **Nombre** con el que lo verán los cajeros (*Payloo*), en **Tipo** elige **Aliado de recaudo** y en **Aliado de recaudo** elige el aliado que creaste. Este tipo no pide cuentas bancarias.

![Paso 9: medio de pago de tipo Aliado de recaudo](../assets/capturas/ventas/medios-de-pago/paso-9.png)

**Paso 10.** Deja marcado **Activo** y haz clic en **Crear**.

![Paso 10: botón Crear del medio de pago](../assets/capturas/ventas/medios-de-pago/paso-10.png)

Para el datáfono con comisión y retenciones, ver [¿Cómo configuro un aliado de recaudo y lo uso como medio de pago?](aliados-recaudo.md).

### Verlo en el POS

**Paso 11.** En el POS, al hacer clic en **Realizar venta**, el nuevo medio aparece en **Medio de pago** de la ventana **Cobrar venta**.

![Paso 11: medios de pago en Cobrar venta, con Crédito y el aliado](../assets/capturas/ventas/medios-de-pago/paso-11.png)

✅ **Listo:** el medio queda disponible en el POS y en las facturas de venta.

## ¿Por qué no me sale Crédito en el POS?

**Crédito** solo aparece en **Cobrar venta** cuando se cumplen las tres:

| Requisito | Dónde se revisa |
|---|---|
| Elegiste un **cliente** en la venta | En el POS, debajo del pedido. Sin cliente no se ofrece crédito. |
| El cliente tiene **Límite de crédito (COP)** mayor que 0 | <span class="ruta">Configuración › Contactos</span> › el contacto › pestaña **Rol Cliente**. Ver [rol de cliente](rol-de-cliente.md). También sirve activar **Crédito ilimitado para clientes** o **Requerir autorización para cupo de crédito adicional** en <span class="ruta">Configuración › Módulos › Ventas</span>. |
| El medio **Crédito** está **Activo** | <span class="ruta">Ventas › Ajustes › Medios de Pago</span>. Si dice *Inactivo*, actívalo. |

Al elegirlo verás el **Cupo disponible** del cliente. Si el saldo a crédito lo supera, el POS no deja confirmar (salvo que la empresa use la autorización del supervisor).

## Si algo falla

| Problema | Solución |
|---|---|
| No aparece **Cuentas bancarias por sede** | Solo lo piden **Transferencia**, **Tarjeta de crédito** y **Tarjeta débito**. |
| En **Aliado de recaudo** sale *No hay aliados activos con proveedor. Configúralos en Aliados de recaudo.* | Edita el aliado: elige su **Proveedor** y déjalo **Activo** (paso 8). |
| No aparece el tipo **Aliado de recaudo** o el menú **Aliados de recaudo** | Activa **Aliados de recaudo** en <span class="ruta">Configuración › Módulos › Ventas</span> (paso 5). |
| *Ya existe un medio de pago de tipo Crédito. Solo puede haber uno.* (o de tipo Efectivo) | Ya existe: no hace falta crearlo. |
| *Este medio de pago lo crea el sistema.* | **Anticipo de cliente** y **Nota crédito** los crea Inventy. |
| **Crédito** o **Efectivo** no tienen **Editar** ni **Eliminar** | Son medios del sistema: solo se pueden **Desactivar**. |
| *Este cliente no tiene cupo de crédito asignado. Configúralo antes de facturar a crédito.* | Ponle **Límite de crédito (COP)** en su **Rol Cliente**. |
| *El cliente no tiene cupo disponible suficiente para esta factura a crédito.* | Cobra una parte con otro medio o pide que paguen lo pendiente. |
| *No hay medios de pago configurados…* | Ver [No aparecen los medios de pago](../soluciones-rapidas/pos-caja.md#no-aparecen-los-medios-de-pago). |

## Relacionados

- [¿Cómo configuro un aliado de recaudo y lo uso como medio de pago?](aliados-recaudo.md)
- [¿Para qué sirve el rol de cliente y cuál elijo?](rol-de-cliente.md)
- [¿Cómo vendo en el POS?](../pos/vender-en-pos.md)
- [¿Qué es un anticipo y cómo se maneja en Inventy?](../finanzas/anticipos.md)
