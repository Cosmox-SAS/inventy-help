---
title: "¿Cómo hago la configuración contable inicial?"
description: "Dónde configurar cada cuenta de Contabilidad › Configuración: compras, anticipos, notas crédito y débito, aliados, datáfono, averías, ajuste al peso, créditos a empleados y comisiones."
estado: borrador
tipo: rapida
modulo: contabilidad
menu: "Contabilidad › Configuración"
permisos:
  - Ver configuración contable
  - Crear configuración contable
revisado: 2026-12-15
tags:
  - Contabilidad
  - Configuración
---

# ¿Cómo hago la configuración contable inicial?

<p class="tambien-se-busca">También se busca como: configuración contable, cuentas a pagar, cuenta de proveedores, no hay cuentas configuradas, cuenta de anticipos, anticipo a proveedores, notas crédito, notas débito, Addi, Sistecrédito, recargo por datáfono, cuenta de averías, ajuste al peso, redondeo, créditos a empleados, cuenta de comisiones, asientos en el PDF, retenciones por catálogo, parametrizar contabilidad.</p>

**Antes de empezar:** carga primero las [cuentas auxiliares por defecto](cuentas-auxiliares.md): así encontrarás casi todas las cuentas listas para elegir.

## Pasos

**Paso 1.** Ingresa a <span class="ruta">Contabilidad › Configuración</span>. Verás un bloque por cada cuenta u opción. En cada bloque, escribe en **Buscar cuenta auxiliar...** parte del código o del nombre y elige la cuenta: se guarda sola y verás *Configuración actualizada.* Si la cuenta no existe, usa el botón **+** (**Crear cuenta auxiliar**); el lápiz (**Editar cuenta auxiliar**) aparece cuando ya hay una elegida.

![Paso 1: pantalla Configuración Contable](../assets/capturas/contabilidad/configuracion-contable/paso-1.png)

### Compras y clientes

**Paso 2.** En **Cuentas a Pagar (Compras)**, haz clic en **Agregar cuenta** y elige la cuenta de pasivo donde queda lo que le debes al proveedor (ej. *220515 — Proveedores nacionales*). Puedes agregar varias, por ejemplo una para mercancía y otra para servicios: todas aparecen en el campo **Cuenta a Pagar (Neto)** de cada factura de compra.

![Paso 2: bloque Cuentas a Pagar (Compras)](../assets/capturas/contabilidad/configuracion-contable/paso-2.png)

**Paso 3.** En **Anticipos de Clientes**, elige la **Cuenta de anticipos** (ej. *280505 — Anticipos de clientes*): pasivo donde queda lo que el cliente te paga antes de facturarle.

![Paso 3: bloque Anticipos de Clientes](../assets/capturas/contabilidad/configuracion-contable/paso-3.png)

**Paso 4.** En **Notas Crédito de Clientes**, elige la **Cuenta de notas crédito a favor de clientes**: pasivo donde queda el saldo a favor que genera una devolución de venta, hasta que el cliente lo usa.

![Paso 4: bloque Notas Crédito de Clientes](../assets/capturas/contabilidad/configuracion-contable/paso-4.png)

**Paso 5.** Si vendes con Addi o Sistecrédito, en **Saldos a favor de aliados de recaudo** elige la **Cuenta de saldos a favor de aliados**: pasivo para cuando devuelves una venta que el aliado ya te pagó. Si la dejas vacía, Inventy usa la cuenta **238095**.

![Paso 5: bloque Saldos a favor de aliados de recaudo](../assets/capturas/contabilidad/configuracion-contable/paso-5.png)

**Paso 6.** Si cobras recargo con datáfono, en **Recargos por pago con datáfono** elige la **Cuenta de recargos por datáfono**: ingreso donde queda el recargo sobre el valor pagado con tarjeta. Si la dejas vacía, Inventy usa la cuenta **429595**.

![Paso 6: bloque Recargos por pago con datáfono](../assets/capturas/contabilidad/configuracion-contable/paso-6.png)

### Averías

**Paso 7.** En **Inventario de averías**, elige la **Cuenta de inventario de averías**: donde queda el costo de la mercancía averiada (la que cambias al cliente en un despacho, la devuelta como defectuosa o la que pasas a averías a mano) mientras se envía al proveedor o se da de baja. **Es obligatoria** para liquidar despachos con reposiciones y para pasar productos a averías.

![Paso 7: bloque Inventario de averías](../assets/capturas/contabilidad/configuracion-contable/paso-7.png)

**Paso 8.** En **Gasto por averías**, elige la **Cuenta de gasto por averías**: recibe el costo de las averías que se dan de baja y la diferencia cuando la nota crédito del proveedor vale menos que las averías.

![Paso 8: bloque Gasto por averías](../assets/capturas/contabilidad/configuracion-contable/paso-8.png)

**Paso 9.** En **Ingreso por averías**, elige la **Cuenta de ingreso por averías**: recibe la diferencia cuando la nota crédito del proveedor vale más que las averías que le enviaste.

![Paso 9: bloque Ingreso por averías](../assets/capturas/contabilidad/configuracion-contable/paso-9.png)

### Opciones de los documentos

**Paso 10.** Si quieres que el contador vea el registro en el documento, en **Asientos en los PDF** activa **Mostrar asientos contables en los PDF**: el PDF de las facturas de compra, los egresos y los ingresos incluirá la tabla de asientos. Aplica a los PDF que se descarguen o envíen desde ese momento, también de documentos ya validados.

![Paso 10: bloque Asientos en los PDF](../assets/capturas/contabilidad/configuracion-contable/paso-10.png)

**Paso 11.** Si usas el [catálogo de impuestos](../impuestos/catalogo-impuestos.md) para las retenciones, en **Retenciones por catálogo de impuestos** activa **Elegir retenciones desde el catálogo de impuestos**: en ingresos y egresos eliges la retención y su cuenta ya viene incluida (los ingresos usan las retenciones de Ventas y los egresos las de Compras). Desactivado, eliges la retención y luego su cuenta.

![Paso 11: bloque Retenciones por catálogo de impuestos](../assets/capturas/contabilidad/configuracion-contable/paso-11.png)

### Ajuste al peso

**Paso 12.** Si quieres totales sin centavos, en **Ajuste al peso** activa **Redondear totales al peso**: el total de ventas, compras, notas y devoluciones se redondea al peso (desde ,50 sube; por debajo de ,50 baja). Aplica a los documentos que se guarden o validen desde ese momento.

![Paso 12: bloque Ajuste al peso](../assets/capturas/contabilidad/configuracion-contable/paso-12.png)

**Paso 13.** En **Ingreso por ajuste al peso**, elige la cuenta que recibe el redondeo a favor de la empresa (una venta que sube o una compra que baja). Si la dejas vacía, Inventy usa la cuenta **429581**.

![Paso 13: bloque Ingreso por ajuste al peso](../assets/capturas/contabilidad/configuracion-contable/paso-13.png)

**Paso 14.** En **Gasto por ajuste al peso**, elige la cuenta que recibe el redondeo en contra de la empresa (una venta que baja o una compra que sube). Si la dejas vacía, Inventy usa la cuenta **429581**.

![Paso 14: bloque Gasto por ajuste al peso](../assets/capturas/contabilidad/configuracion-contable/paso-14.png)

### Nómina y vendedores

**Paso 15.** En **Créditos a empleados**, elige la **Cuenta por pagar al empleado** (ej. *2335*): donde queda lo que le debes desembolsar al aprobarle un crédito, hasta que se lo pagas en Egresos.

![Paso 15: bloque Créditos a empleados](../assets/capturas/contabilidad/configuracion-contable/paso-15.png)

**Paso 16.** Si pagas comisiones como cuenta por pagar, en **Comisiones de vendedores** elige la **Cuenta por pagar al vendedor** (ej. *2335*): donde queda la comisión liquidada hasta que se la pagas en Egresos. Ver [¿Cómo calculo y pago las comisiones de los vendedores?](../recursos-humanos/comisiones-vendedores.md).

![Paso 16: bloque Comisiones de vendedores](../assets/capturas/contabilidad/configuracion-contable/paso-16.png)

### Proveedores

**Paso 17.** En **Anticipo a Proveedores**, elige la **Cuenta de anticipo** (ej. *133005 — Anticipos a proveedores*): activo donde queda lo que le entregas a un proveedor antes de que te facture, hasta que lo usas en un pago o lo anulas.

![Paso 17: bloque Anticipo a Proveedores](../assets/capturas/contabilidad/configuracion-contable/paso-17.png)

**Paso 18.** En **Notas débito a Proveedores**, elige la **Cuenta de notas débito**: activo donde queda el saldo a tu favor cuando una devolución de compra vale más de lo que le debes al proveedor en esa factura, hasta que la aplicas en un pago.

![Paso 18: bloque Notas débito a Proveedores](../assets/capturas/contabilidad/configuracion-contable/paso-18.png)

✅ **Listo:** cada cambio queda guardado al momento (verás *Configuración actualizada.*). Ya puedes registrar compras, anticipos, devoluciones y averías con contabilidad.

!!! info "Ajuste al peso: dos cosas distintas"
    El **Ajuste al peso** de esta pantalla redondea el **total del documento**. Las diferencias pequeñas al **cobrar o pagar** una factura se manejan con los conceptos **Ajuste al peso (descuento)** y **Ajuste al peso (cargo)** de <span class="ruta">Tesorería › Cartera › Conceptos de ajuste de pagos</span>. Ver [¿Cómo creo un concepto de ajuste de pagos?](../finanzas/conceptos-ajuste-pagos.md).

## Si algo falla

| Problema | Solución |
|---|---|
| Al registrar una compra: *No hay cuentas configuradas. Configura las cuentas en Contabilidad → Configuración.* | Agrega al menos una cuenta en **Cuentas a Pagar (Compras)** (paso 2). |
| No puedo liquidar un despacho con reposiciones ni pasar productos a averías | Elige la cuenta de **Inventario de averías** (paso 7). |
| No aparece la cuenta que busco | Solo salen cuentas auxiliares. Cárgalas con las [cuentas auxiliares por defecto](cuentas-auxiliares.md) o créala con el botón **+**. |
| Los buscadores e interruptores no me dejan cambiar nada | Tu rol necesita el permiso **Crear configuración contable**. |
| No veo **Configuración** en el menú Contabilidad | Tu rol necesita el permiso **Ver configuración contable**. |

## Relacionados

- [¿Cómo cargo y creo cuentas auxiliares?](cuentas-auxiliares.md)
- [¿Cómo funciona la contabilidad en Inventy?](como-funciona.md)
- [¿Cómo parametrizo la contabilidad de una empresa nueva?](parametrizar-empresa-nueva.md)
- [¿Cómo registro una factura de compra?](../compras/registrar-factura-compra.md)
- [¿Cómo creo un concepto de ajuste de pagos?](../finanzas/conceptos-ajuste-pagos.md)
