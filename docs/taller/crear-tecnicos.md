---
title: "¿Cómo creo un técnico?"
description: "Pasos para registrar un técnico del taller y su porcentaje de mano de obra."
estado: borrador
tipo: rapida
modulo: taller
menu: "Taller › Técnicos"
permisos:
  - Gestionar técnicos del taller
revisado: 2026-10-09
tags:
  - Taller
  - Técnicos
---

# ¿Cómo creo un técnico?

<p class="tambien-se-busca">También se busca como: crear técnico, agregar mecánico, registrar mecánico, porcentaje de mano de obra, comisión del técnico.</p>

**Antes de empezar:** el técnico debe existir como contacto en <span class="ruta">Configuración › Contactos</span>.

## Pasos

**Paso 1.** Ingresa a <span class="ruta">Taller › Técnicos</span> y haz clic en **Nuevo técnico**.

![Paso 1: botón Nuevo técnico](../assets/capturas/taller/crear-tecnicos/paso-1.png)

**Paso 2.** En **Contacto** busca al técnico. Si usa Inventy, elígelo también en **Usuario (opcional)**.

![Paso 2: campos Contacto y Usuario](../assets/capturas/taller/crear-tecnicos/paso-2.png)

**Paso 3.** Escribe el **Porcentaje de mano de obra** (entre 0 y 100). Vacío = sin porcentaje.

![Paso 3: campo Porcentaje de mano de obra](../assets/capturas/taller/crear-tecnicos/paso-3.png)

**Paso 4.** Deja marcado **Técnico activo** y haz clic en **Crear técnico**.

![Paso 4: botón Crear técnico](../assets/capturas/taller/crear-tecnicos/paso-4.png)

✅ **Listo:** verás *Técnico creado exitosamente.* y el técnico aparece en la lista.

## Si algo falla

| Problema | Solución |
|---|---|
| El contacto no aparece en **Contacto** | Créalo primero en **Contactos**, o ya está registrado como técnico. |
| No puedo cambiar el **Contacto** al editar | El técnico ya tiene órdenes de servicio: el contacto queda fijo. |
| No aparece **Eliminar** en **Acciones** | El técnico ya tiene órdenes: usa **Desactivar**. |
| Cambié el porcentaje y no se reflejó en órdenes viejas | Las órdenes ya facturadas conservan el porcentaje que tenían al facturarse. |
| No veo **Técnicos** en el menú | Tu rol necesita el permiso **Gestionar técnicos del taller**. |

## Relacionados

- [¿Cómo liquido la mano de obra de los técnicos?](liquidacion-mano-de-obra.md)
- [Taller](index.md)
