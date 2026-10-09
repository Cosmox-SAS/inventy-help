---
title: "¿Cómo liquido la mano de obra de los técnicos?"
description: "Pasos para consultar y exportar cuánto se le paga a cada técnico por la mano de obra facturada."
estado: borrador
tipo: rapida
modulo: taller
menu: "Taller › Liquidación mano de obra"
permisos:
  - Ver liquidación de mano de obra
revisado: 2026-10-09
tags:
  - Taller
  - Técnicos
---

# ¿Cómo liquido la mano de obra de los técnicos?

<p class="tambien-se-busca">También se busca como: pago a técnicos, pago a mecánicos, comisión de mano de obra, liquidación de técnicos, cuánto le debo al técnico.</p>

**Antes de empezar:** cada técnico debe tener su **Porcentaje de mano de obra**. Ver [¿Cómo creo un técnico?](crear-tecnicos.md).

## Pasos

**Paso 1.** Ingresa a <span class="ruta">Taller › Liquidación mano de obra</span>.

![Paso 1: pantalla Liquidación de mano de obra](../assets/capturas/taller/liquidacion-mano-de-obra/paso-1.png)

**Paso 2.** Elige el rango de fechas, la sede y el técnico (**Técnico: todos**).

![Paso 2: filtros de fecha, sede y técnico](../assets/capturas/taller/liquidacion-mano-de-obra/paso-2.png)

**Paso 3.** Revisa en la tabla de técnicos la **Base sin IVA**, el **Porcentaje** y el **Valor a pagar**. Abajo, en **Detalle de líneas**, ves cada factura y orden.

![Paso 3: resumen por técnico](../assets/capturas/taller/liquidacion-mano-de-obra/paso-3.png)

**Paso 4.** Haz clic en **Exportar Excel**.

![Paso 4: botón Exportar Excel](../assets/capturas/taller/liquidacion-mano-de-obra/paso-4.png)

✅ **Listo:** tienes el **Total a pagar** de cada técnico en el periodo.

## Si algo falla

| Problema | Solución |
|---|---|
| *No hay mano de obra facturada en el periodo* | Cambia el rango de fechas o los filtros. |
| Falta una orden | Solo cuentan las líneas de servicio de facturas validadas o pagadas generadas desde una orden. |
| El técnico sale sin porcentaje | Edítalo en **Técnicos**. Las órdenes ya facturadas conservan el porcentaje que tenían al facturarse. |
| No veo **Liquidación mano de obra** en el menú | Tu rol necesita el permiso **Ver liquidación de mano de obra**. |

## Relacionados

- [¿Cómo creo un técnico?](crear-tecnicos.md)
- [¿Cómo veo la rentabilidad de las órdenes?](rentabilidad.md)
