# Pestañas personalizadas

🇬🇧 *[[Custom Tabs]]*

Puedes crear todas las pestañas que quieras, cada una con su nombre, icono y reglas. Pulsa **+** al final de la columna de pestañas.

## Paso 1 — elige el tipo

![Elegir el tipo de pestaña](https://media.joanvilarino.online/embolsao/images/screencaps/tab_type_choose.png)

| Tipo | Para qué sirve |
|---|---|
| **Filtro** | Reglas de categoría, ítems ocultos/forzados y filtros avanzados — una vista en vivo de tus bolsas. |
| **Equipación** | Una lista fija de ítems que te equipas como conjunto (pesca, una profesión, una segunda especialización…). Ver [[Equipaciones]]. |

## Paso 2 — construye una pestaña de Filtro

![Crear una pestaña personalizada](https://media.joanvilarino.online/embolsao/images/screencaps/new_custom_tab_form.png)

La ventana *Crear pestaña personalizada* tiene estas partes:

1. **Nombre** — obligatorio. Si lo dejas vacío dice *Ponle antes un nombre a la pestaña.*
2. **Icono** — haz clic en el botón del icono para abrir *Seleccionar icono* y busca por palabra clave en inglés (*potion, sword, ore…*). O **suelta un ítem** sobre el botón para usar el icono de ese ítem.
3. **Ítems ocultos** — arrastra ítems de tus bolsas a esta lista para ocultarlos en esta pestaña.
4. **Ítems forzados** — arrastra ítems aquí para que se vean siempre en esta pestaña, digan lo que digan las reglas.
5. **Filtro de categorías** — elige una **Categoría** (o *Todas las categorías*), una **Subcategoría** opcional (*Cualquiera* por defecto), elige **Mostrar** u **Ocultar** y pulsa **Añadir**. Si añades una regla que ya existe dice *Esa categoría ya tiene una regla.* Las reglas aparecen en la lista de abajo; quita una para deshacerla. Cómo se combinan las reglas se explica en [[Pestañas y filtros]].
6. **Filtros avanzados** — plegado por defecto. Calidad, nivel de objeto o una característica, con una comparación.
7. Opciones de la pestaña: agrupación (por categoría / subcategoría) y si los grupos **Recientes**, **Basura** y **Objetos de Misión** se muestran en esta pestaña. Son los mismos ajustes que en el Menú de la ventana.
8. **Crear** (o **Actualizar** al editar) y **Cancelar**.

Cuando la pestaña existe, clic derecho → **Editar** para cambiar cualquier cosa.

![Editar los ítems ocultos de una pestaña, con Restablecer](https://media.joanvilarino.online/embolsao/images/screencaps/hide_items.png)

## Recetas

**Una pestaña "Consumibles"**

- Nombre: *Consumibles*, con un icono de poción.
- Regla: **Mostrar → Consumible**.

**Una pestaña "Equipo para vender"** (armaduras y armas verdes o inferiores)

- Reglas: **Mostrar → Armadura**, **Mostrar → Arma**.
- Filtro avanzado: **Calidad <= Poco común**.

**"Todo menos materiales de oficio"**

- Reglas: **Mostrar → Todas las categorías**, **Ocultar → Comercio**.

**Una pestaña con un ítem raro dentro**

- Añade el ítem a **Ítems forzados**: se verá ahí aunque ninguna regla lo dejara pasar.

## Editar, ocultar, borrar, restablecer

- **Editar** — clic derecho en la pestaña → *Editar*.
- **Ocultar** — clic derecho → *Ocultar*. Se recupera con clic derecho en el espacio vacío de la barra, o desde *Gestionar pestañas* en [[Preferencias]].
- **Borrar** — clic derecho → *Borrar* (pregunta antes). Las pestañas integradas no se pueden borrar; usa **Restablecer** en su editor.
- **Reordenar** — arrastra las pestañas de la columna.

## Pestañas separadas para el banco

La ventana del banco puede tener su **propio** conjunto de pestañas, aparte del de las bolsas (así viene por defecto). Desmarca *Pestañas separadas banco/bolsas* en [[Preferencias]] y ambos paneles comparten un solo conjunto. Ver [[Banco y personajes]].

Siguiente: [[Equipaciones]]
