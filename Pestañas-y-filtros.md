# Pestañas y filtros

🇬🇧 *[[Tabs and Filters]]*

Las pestañas son la columna de iconos a la izquierda de la ventana. Cada pestaña es una **vista en vivo de tus bolsas**: muestra solo los ítems que cumplen sus reglas y se actualiza cuando cambian tus bolsas. La única pestaña que siempre existe es **Todo**.

## Usar las pestañas

- **Clic** en una pestaña para cambiar a ella. Pasa el ratón para ver su nombre.
- **Arrastra** una pestaña arriba o abajo para reordenarla.
- **Clic derecho** en una pestaña para su menú:
  - **Editar** — abre el editor de la pestaña (ver [[Pestañas personalizadas]]).
  - **Equipar / Quitar equipación** — solo en pestañas de Equipación (ver [[Equipaciones]]).
  - **Ocultar / Mostrar** — oculta la pestaña sin borrarla. *Todo* no se puede ocultar.
  - **Borrar** — solo en las pestañas que has creado. Pide confirmación.
- **Clic derecho en el espacio vacío** de la barra para ver la lista de pestañas ocultas; haz clic en una para recuperarla. Si no hay, dice *No hay pestañas ocultas*.
- **+** al final de la columna crea una pestaña nueva.
- Si tienes más pestañas de las que caben, la columna se desplaza.

Las listas de **Gestionar pestañas** en [[Preferencias]] muestran todas las pestañas (también las ocultas) con flechas arriba/abajo, una casilla de visibilidad y un botón de borrar, una para las bolsas y otra para el banco.

### Qué pestaña se abre primero

*Pestaña por defecto* en [[Preferencias]] lo decide: *Última seleccionada* (por defecto) reabre la última que usaste, o puedes fijar una pestaña concreta.

## Ordenar y agrupar

Abre **Menú → Ordenar y agrupar**. Estos ajustes pertenecen a **la pestaña que estás viendo**: cada pestaña recuerda los suyos.

![Ordenado y agrupado por tipo, con cabeceras de clase y subclase](https://media.joanvilarino.online/embolsao/images/screencaps/category_sort.png)

| Ajuste | Opciones |
|---|---|
| **Ordenar por** | Nombre, Cantidad, Calidad, Categoría |
| **Dirección** | Ascendente, Descendente |
| **Agrupar por categoría** | Pone una cabecera antes de cada clase de ítem (Arma, Armadura, Consumible…) |
| **Agrupar por subcategoría** | Añade una cabecera anidada por cada subclase (Espada, Placas, Poción…) |

Con la agrupación activada, haz clic en una **cabecera** para colapsarla o expandirla, o usa **Colapsar todas las categorías / Expandir todas las categorías** en el Menú. Por defecto (*Sincronizar visibilidad categorías* en [[Preferencias]]) al colapsar una categoría se colapsa en todas las pestañas; desmárcalo para que cada pestaña guarde su propio estado.

Junto al título del panel (*Bolsas* / *Banco*) una línea te recuerda el orden actual, por ejemplo *Ordenado por Categoría (Ascendente)*.

## Qué muestra una pestaña

El contenido de una pestaña lo deciden estas capas, en este orden:

1. **Ítems ocultos** — los ítems que arrastraste a la lista *Ítems ocultos* de la pestaña nunca se ven ahí. Esto siempre gana.
2. **Ítems forzados** — los ítems de la lista *Ítems forzados* se ven siempre, ignorando las reglas de categoría y los filtros avanzados (pero no la lista de ocultos).
3. **Reglas de categoría** — reglas *Mostrar* / *Ocultar* para una clase de ítem, o para una clase y una subclase.
4. **Filtros avanzados** — condiciones sobre calidad, nivel de objeto o una característica.

Después, los grupos fijados (Recientes, Basura, Objetos de Misión) se sacan de la pestaña y van a su propia cabecera arriba del todo. Ver [[Objetos y clics]].

### Reglas de categoría

Una regla dice *Mostrar* u *Ocultar* para una **categoría** (una clase de ítem como Arma, Armadura, Consumible, Comercio…) y, opcionalmente, una **subcategoría** (Espada, Placas, Poción…). También puedes elegir **Todas las categorías**.

Cómo se combinan:

- **Gana la regla más específica.** Una regla para *Arma → Espada* gana a una para *Arma*, que gana a *Todas las categorías*. El orden de la lista no importa.
- Si **ninguna regla coincide** con un ítem, la pestaña actúa como **lista de bloqueo** (el ítem se ve) — *salvo* que la pestaña tenga al menos una regla *Mostrar* en cualquier parte: entonces actúa como **lista de permitidos** y el ítem se oculta.
- Una pestaña sin reglas muestra todo.

Ejemplos:

- *Solo pociones y comida*: una regla — **Mostrar → Consumible**. (Una regla *Mostrar* convierte la pestaña en lista de permitidos.)
- *Todo menos armas*: **Ocultar → Arma**. (Solo hay reglas *Ocultar*, así que lo demás se sigue viendo.)
- *Todo menos espadas*: **Mostrar → Todas las categorías** y luego **Ocultar → Arma → Espada**.
- *Armas pero sin dagas*: **Mostrar → Arma**, **Ocultar → Arma → Daga**.

![Reglas de categoría Mostrar/Ocultar apiladas](https://media.joanvilarino.online/embolsao/images/screencaps/custom_category_filter.png)

### Filtros avanzados

Una sección plegada al final del editor (haz clic en su título para abrirla). Cada filtro es una condición sobre:

- **Calidad** — desde Pobre (gris) hasta Legendario.
- **Nivel de objeto**.
- **Característica** — Fuerza, Agilidad, Aguante, Intelecto, Espíritu, Golpe crítico, Celeridad, Maestría, Versatilidad, Armadura. Solo se ofrecen las que existen en tu versión del juego.

con una comparación: `>`, `>=`, `<`, `<=`, `==`, `~=` (distinto) y un valor. Ejemplos: *Calidad >= Raro*, *Nivel de objeto > 200*, *Intelecto == 0*.

**Todas las condiciones tienen que cumplirse a la vez** (se combinan con Y) y se comprueban después de las reglas de categoría. Un ítem que no tiene una característica cuenta como 0 en ella, así que "no tiene Intelecto" es simplemente *Intelecto == 0*.

### Ocultar un ítem en una pestaña

Cualquiera de estas formas:

- **Arrastra** el ítem de la cuadrícula a una pestaña. Pregunta *¿Ocultar "&lt;ítem&gt;" de la pestaña "&lt;pestaña&gt;"?* y lo oculta ahí.
- Usa **Alt+clic → Ocultar en "&lt;pestaña&gt;"** en el [[menú del ítem|Objetos y clics]].
- Arrástralo a la lista *Ítems ocultos* de la pestaña en el editor.

Para recuperarlo, abre el editor de la pestaña y quítalo de la lista *Ítems ocultos*.

## Personalizar "Todo"

Incluso **Todo** se puede editar: clic derecho → **Editar**. Su ventana se titula *Editar pestaña integrada* y funciona como cualquier otra, con un botón extra, **Restablecer**, que devuelve la configuración de fábrica (borra los ítems ocultos, reglas y filtros que añadiste; pregunta antes).

Siguiente: [[Pestañas personalizadas]]
