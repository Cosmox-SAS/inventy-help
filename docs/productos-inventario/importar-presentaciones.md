---
title: "¿Cómo importo las presentaciones de varios productos a la vez?"
description: "Pasos para cargar con un archivo de Excel los empaques (caja, paca, blíster) de muchos productos, revisar la vista previa y corregir las filas con error."
estado: pendiente-validacion
tipo: rapida
modulo: productos-inventario
menu: "Inventario › Presentaciones › Importar presentaciones"
permisos:
  - Importar presentaciones
revisado: 2026-12-07
search:
  boost: 2
tags:
  - Productos
  - Presentaciones
  - Inventario
---

# ¿Cómo importo las presentaciones de varios productos a la vez?

<p class="tambien-se-busca">También se busca como: importar presentaciones, cargar presentaciones, presentaciones masivas, subir empaques, plantilla de presentaciones, importar cajas, carga masiva de presentaciones, Excel de presentaciones.</p>

**Antes de empezar:** la opción **Presentaciones** debe estar activada en <span class="ruta">Configuración › Módulos › Inventario</span> y necesitas el permiso **Importar presentaciones**. Los productos ya deben existir, con su código de barras. Si no tienes claro si tu caso necesita presentaciones, mira [¿Cuándo debo crear una presentación y cuándo no?](cuando-crear-presentaciones.md).

## Pasos

**Paso 1.** Ingresa a <span class="ruta">Inventario › Presentaciones › Importar presentaciones</span>.

![Paso 1: pantalla Importar presentaciones](../assets/capturas/productos-inventario/importar-presentaciones/paso-1.png)

**Paso 2.** En **Paso 1 — Descarga la plantilla**, haz clic en **Descargar plantilla**.

![Paso 2: botón Descargar plantilla](../assets/capturas/productos-inventario/importar-presentaciones/paso-2.png)

**Paso 3.** Llena la plantilla: **una fila por cada empaque**. Borra la fila de ejemplo (la que viene en gris y cursiva). Las columnas **Unidad** y **Activa** traen lista desplegable. Si un producto tiene dos empaques (caja y paca), escribe dos filas con el mismo código de barras del producto.

![Paso 3: plantilla de presentaciones en Excel](../assets/capturas/productos-inventario/importar-presentaciones/paso-3.png)

**Paso 4.** Vuelve a Inventy, en **Paso 2 — Sube el archivo completado** arrastra el archivo al recuadro (o haz clic para seleccionarlo) y haz clic en **Subir archivo**.

![Paso 4: recuadro para subir el archivo](../assets/capturas/productos-inventario/importar-presentaciones/paso-4.png)

**Paso 5.** Revisa la **Vista previa**. Arriba verás **Presentaciones válidas** y **Con errores**; en la tabla, cada fila sale con ✔ o con ✖ y el motivo. Las filas con ✖ **no se importan**.

![Paso 5: vista previa con filas válidas y con errores](../assets/capturas/productos-inventario/importar-presentaciones/paso-5.png)

**Paso 6.** Corrige sin salir de la pantalla: haz clic sobre el dato que está mal, escríbelo de nuevo y presiona <kbd>Enter</kbd>. La fila se vuelve a revisar sola. Si una fila no la quieres, bórrala con el botón de la papelera.

![Paso 6: corregir una celda en la vista previa](../assets/capturas/productos-inventario/importar-presentaciones/paso-6.png)

**Paso 7.** Haz clic en **Importar N presentaciones** (el botón dice cuántas filas válidas va a crear).

![Paso 7: botón Importar presentaciones](../assets/capturas/productos-inventario/importar-presentaciones/paso-7.png)

✅ **Listo:** aparece **Importación completada** con cuántas presentaciones se registraron, y ya puedes comprar y vender por empaque.

## Las columnas de la plantilla

| Columna | ¿Obligatoria? | Qué va |
|---|---|---|
| **Código de barras del producto** | Sí | El código del producto al que le creas el empaque. En productos con variantes, el de **cada variante**. |
| **Nombre de la presentación** | No | Por ejemplo *CAJA X 12*. Si lo dejas vacío, Inventy lo arma con la unidad y el factor (*Caja x12*). |
| **Unidad** | Sí | La unidad del empaque (*Caja*, *Paca*, *Blíster*). Debe ser **distinta** a la unidad del producto. |
| **Factor** | Sí | Cuántas unidades base trae el empaque. Siempre **mayor que 1**, con hasta cuatro decimales. |
| **Código de barras de la presentación** | No | El código del empaque, si tiene uno propio para escanear. |
| **Precio de venta** | No | El precio del **empaque completo**, no el de la unidad. |
| **Activa** | No | *Sí* o *No*. Si lo dejas vacío, queda activa. |

!!! warning "La importación activa las presentaciones del producto"
    Si el producto todavía no tiene las presentaciones activadas en su ficha, la importación las activa al crear la primera. **Los productos padre de variantes no se pueden importar:** usa el código de barras de cada variante.

!!! tip "Límites y vigencia"
    Solo archivos **.xlsx**, máximo **10 MB** y **5.000 filas**. Una importación subida queda disponible **24 horas**; después hay que volver a subir el archivo.

## Si algo falla

| Problema | Solución |
|---|---|
| No veo **Importar presentaciones** en el menú | Activa **Presentaciones** en <span class="ruta">Configuración › Módulos › Inventario</span> y pide el permiso **Importar presentaciones**. |
| *Solo se aceptan archivos .xlsx.* | Guarda el archivo como **.xlsx** (no .xls ni .csv). |
| *El archivo no puede superar los 10 MB.* / *El archivo no puede tener más de 5,000 filas.* | Divide tu información en varias cargas. |
| *No fue posible leer el archivo. Verifica que sea un .xlsx válido y vuelve a intentarlo.* | Vuelve a descargar la plantilla y copia tus datos dentro de ella. No cambies los títulos de las columnas ni el nombre de la hoja **Presentaciones**. |
| *No existe un producto con el código de barras '…'.* | Búscalo en <span class="ruta">Inventario › Productos</span> y cópialo igual. Revisa que Excel no lo haya convertido en algo como *7,7E+12*: la columna debe quedar como texto. |
| *El código de barras '…' corresponde a más de un producto.* | Tienes dos productos cuyos códigos solo se diferencian en mayúsculas. Corrige uno de los dos en su ficha. |
| *Este producto tiene variantes; selecciona una variante específica.* | Usa el código de barras de la variante (ej. *CASCO / Negro / M*), no el del producto padre. |
| *La unidad '…' no existe.* | Escríbela igual que en <span class="ruta">Inventario › Unidades de medida</span>, o mejor elígela de la lista desplegable de la plantilla. |
| *La presentación debe usar una unidad diferente a la unidad base del producto.* | Si el producto se mide en *Unidad*, el empaque debe ser *Caja*, *Paca*, etc. |
| *El factor debe ser mayor a 1 — una presentación es siempre un empaque, nunca la unidad.* | El producto por sí mismo ya representa la unidad suelta. Quita esa fila. |
| *Este producto ya tiene una presentación con esta unidad y factor.* | Ese empaque ya existe. Borra la fila. |
| *El producto ya tiene una presentación llamada '…'.* | Cambia el nombre en esa fila o bórrala. |
| *El código de barras ya existe en el sistema.* | Ese código está en otro producto o en otra presentación. Usa uno distinto o déjalo vacío. |
| El botón **Importar** está apagado | No hay ninguna fila válida. Corrige al menos una. |
| *Esta importación ha expirado* | Pasaron más de 24 horas. Haz clic en **Subir un archivo nuevo**. |
| Terminó con **Filas fallidas** | Haz clic en **Descargar reporte de errores**, corrige esas filas en tu archivo y vuelve a subirlo. |

## Relacionados

- [¿Cuándo debo crear una presentación y cuándo no?](cuando-crear-presentaciones.md)
- [¿Cómo manejo las presentaciones de compra y de venta?](presentaciones.md)
- [¿Cómo creo un producto?](crear-producto.md)
- [¿Cómo creo productos con variantes (talla, color, medida)?](variantes.md)
