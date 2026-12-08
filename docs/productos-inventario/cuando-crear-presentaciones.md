---
title: "¿Cuándo debo crear una presentación y cuándo no?"
description: "Los casos en los que un producto necesita una presentación (caja, paca, blíster) y en cuáles conviene usar variantes, listas de precios, un kit o un producto aparte."
estado: pendiente-validacion
tipo: concepto
modulo: productos-inventario
revisado: 2026-12-07
search:
  boost: 2
tags:
  - Productos
  - Presentaciones
  - Inventario
---

# ¿Cuándo debo crear una presentación y cuándo no?

<p class="tambien-se-busca">También se busca como: cuándo usar presentaciones, para qué sirven las presentaciones, presentación o variante, presentación o producto nuevo, caja o producto aparte, vender por paca, comprar por caja, empaque, diferencia entre presentación y variante.</p>

**Qué es una presentación:** el **mismo producto** en un empaque más grande (caja, paca, blíster), con su propio código de barras y su propio precio. Los pasos para crearla están en [¿Cómo manejo las presentaciones de compra y de venta?](presentaciones.md).

## La regla de oro

Crea una presentación cuando se cumplan **las tres** condiciones:

1. Es **el mismo producto**, no otro distinto.
2. Viene en un empaque que trae **varias unidades** (el factor siempre es mayor que 1).
3. El **inventario debe ser uno solo**: vender una caja de 12 debe descontar 12 unidades del mismo montón.

Si alguna de las tres no se cumple, lo que necesitas es otra cosa. Más abajo está la tabla de alternativas.

## Casos en los que sí se crea una presentación

| Caso | Ejemplo | Por qué una presentación |
|---|---|---|
| **Compras por caja y vendes por unidad** | Compras el café en cajas de 12 bolsas y lo vendes por bolsa. | Es el caso más común. Registras la compra en cajas y el inventario entra en bolsas, sin que tengas que multiplicar. |
| **Vendes lo mismo suelto y por paca** | Gaseosa de 400 ml a $2.500 la unidad y la paca de 24 a $52.000. | La paca tiene **su propio precio**, no es 24 × $2.500. Una presentación guarda ese precio aparte. |
| **El empaque tiene su propio código de barras** | La caja trae un código distinto al de la unidad. | El cajero escanea la caja y el POS cobra el precio de la caja. |
| **Necesitas saber cuántas cajas completas tienes** | Tienes 148 bolsas y quieres saber que son 12 cajas. | En <span class="ruta">Inventario › Stock</span> cada producto muestra un enlace con sus presentaciones y el **Disponible** ya convertido. |
| **El proveedor te factura en cajas** | La factura del proveedor dice "10 cajas × $132.000". | Registras 10 cajas al precio de la caja y el costo por bolsa queda correcto. |
| **Un mismo producto con varios empaques** | Unidad, caja de 12 y paca de 24. | Puedes crear todas las presentaciones que necesites; todas comparten el mismo inventario. |

## Casos en los que no, y qué usar en su lugar

| Lo que necesitas | Qué usar | Por qué no una presentación |
|---|---|---|
| Talla, color, sabor o medida, y **cada uno con su propio inventario** | [Variantes](variantes.md) | Una variante tiene costo y existencias propias; una presentación comparte el inventario del producto. Una camisa talla M y una talla L no son el mismo montón. |
| Otro precio **para un cliente o canal**, con el mismo empaque | [Listas de precios](../ventas/listas-de-precios.md) | La presentación cambia el empaque, no a quién le vendes. |
| Vender varios productos distintos **como un solo ítem** | **Kit de venta** (en **Comportamiento del producto**) | Un combo o un almuerzo descuenta de varios productos; una presentación descuenta de uno solo. |
| Regalar una unidad al vender otra | **Producto de obsequio** (en **Comportamiento del producto**) | Ver [¿Cómo regalo un producto al vender otro?](../ventas/regalar-producto.md). |
| Cambiar **la unidad en la que cuentas** el producto (de gramos a kilos) | La **Unidad de medida** del producto | Esa es la unidad base, se elige al [crear el producto](crear-producto.md). |
| Un artículo con **costo distinto** al del producto | Un **producto aparte** | Una presentación no tiene costo propio: el costo promedio es siempre por unidad base. |
| Vender la unidad suelta | **Nada** | El producto mismo ya es la unidad. No crees una presentación de factor 1. |

## Para decidir, hazte tres preguntas

1. **¿Es el mismo artículo o es otro?** Si al contarlo en la bodega lo sumarías en el mismo montón, es el mismo → presentación. Si lo contarías aparte, es otro producto o una variante.
2. **¿Lo único que cambia es cuántas unidades trae el empaque?** Si sí → presentación. Si cambia el color, la talla o el sabor → variante.
3. **¿El precio del empaque es distinto a multiplicar el de la unidad?** Si sí → presentación (ahí es donde se guarda ese precio). Si solo cambia según el cliente → lista de precios.

## Lo que conviene saber antes de crear una

- **El factor siempre es mayor que 1.** El producto por sí mismo ya representa la unidad suelta.
- **La unidad de la presentación debe ser distinta a la unidad base.** Si el producto se mide en *Unidad*, el empaque debe ser *Caja*, *Paca*, *Blíster*, etc.
- **El inventario es uno solo**, en la unidad base. No hay stock separado por empaque: Inventy solo muestra el equivalente.
- **La presentación no tiene costo propio.** El costo promedio del producto se lleva por unidad base.
- **En un producto con variantes, las presentaciones van en cada variante, no en el producto padre.** Si lo intentas en el padre, Inventy avisa *"Un producto padre de variantes no puede tener presentaciones"*.
- **Una presentación se puede desactivar** con la casilla **Activa**, sin borrarla ni perder el historial. Úsalo cuando el proveedor deje de traer ese empaque.
- Si el producto tiene peso, la columna **Peso calculado** sale sola: factor × peso de la unidad.
- Si vas a crear empaques para muchos productos, usa la [importación masiva](importar-presentaciones.md).

## Relacionados

- [¿Cómo manejo las presentaciones de compra y de venta?](presentaciones.md)
- [¿Cómo importo las presentaciones de varios productos a la vez?](importar-presentaciones.md)
- [¿Cómo creo productos con variantes (talla, color, medida)?](variantes.md)
- [¿Cómo creo un producto?](crear-producto.md)
- [¿Cómo manejo las listas de precios?](../ventas/listas-de-precios.md)
- [¿Cuánto inventario tengo?](consultar-existencias.md)
