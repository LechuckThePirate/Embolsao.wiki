# Primeros pasos

🇬🇧 *[[Getting Started]]*

## Instalación

Instálalo desde CurseForge (o con tu gestor de addons habitual). Para instalarlo a mano, copia la carpeta `Embolsao` en la carpeta AddOns de tu versión del juego:

```
World of Warcraft/_retail_/Interface/AddOns/Embolsao/
World of Warcraft/_anniversary_/Interface/AddOns/Embolsao/
World of Warcraft/_classic_era_/Interface/AddOns/Embolsao/
World of Warcraft/_classic_beta_/Interface/AddOns/Embolsao/
```

No hay nada que configurar en archivos: todo se ajusta dentro del juego.

La primera vez que entres, y tras cada actualización, verás una pequeña **ventana de bienvenida** con las novedades de la versión. Marca *No volver a mostrar este mensaje* para silenciarla hasta la siguiente versión.

## Abrir y cerrar la ventana

- Pulsa la **tecla de bolsas** (B por defecto, o la que tengas asignada a las acciones de abrir la mochila y las bolsas en las teclas del juego). Embolsao toma el relevo: se abre su ventana en vez de las bolsas de Blizzard.
- Haz clic en el **botón del minimapa** (más abajo).
- Al visitar a un banquero, un buzón o un vendedor se abre sola, como las bolsas normales.

La tecla de bolsas funciona también **en combate** en Retail, TBC Anniversary y Classic Era, aunque la ventana contiene botones de ítems protegidos. Puedes desactivarlo con *Cerrar bolsas en combate* en [[Preferencias]]. La excepción de "Forever" está en [[Preguntas frecuentes]].

## La ventana

![Ventana principal](https://media.joanvilarino.online/embolsao/images/screencaps/main_window.png)

De izquierda a derecha y de arriba abajo:

- **Barra de pestañas** — filtros para lo que ves. Empiezas con *Todo*; el resto lo creas tú. Ver [[Pestañas y filtros]].
- **Cuadro de búsqueda** — escribe parte del nombre de un ítem y la cuadrícula se reduce mientras escribes. Busca solo en el nombre (no en el texto del tooltip) y no distingue mayúsculas. Se borra con la X del cuadro.
- **Botón Menú** — ordenar, agrupar, los grupos Recientes/Basura/Objetos de Misión y las puertas a *Preferencias*, *Bindings* y *Acerca de*.
- **Cuadrícula de ítems** — todo lo que llevas encima. Los ítems iguales de bolsas distintas se fusionan en una sola entrada con la cantidad total. Ver [[Objetos y clics]].
- **Pie** — tu dinero, la barra de experiencia (con experiencia de descanso) y la memoria que usa el addon.

Puedes **arrastrar** la ventana por su título y **redimensionarla** con el tirador de la esquina inferior derecha: al ensancharla se añaden columnas en vez de espacio vacío. La posición y el tamaño se recuerdan (se desactiva con *Recordar posición de la ventana*). En combate no se puede mover ni redimensionar.

### Se atenúa mientras caminas

Como el mapa del mundo, la ventana puede volverse transparente mientras tu personaje se mueve, para no taparte lo que tienes delante. Pasa el ratón por encima y vuelve a verse. Cuánto se atenúa lo decide el control *Opacidad al moverse* de [[Preferencias]]; ponlo al 100 % para quitar el efecto. *Opacidad de fondo* fija lo transparente que es la ventana cuando estás quieto.

![La ventana atenuándose al caminar](https://media.joanvilarino.online/embolsao/images/screencaps/transparency_walking.png)

## El botón Menú

Está junto al cuadro de búsqueda. La parte de arriba actúa sobre el panel que estás mirando (con el banco abierto hay un submenú para *Banco* y otro para *Bolsas*):

| Entrada | Qué hace |
|---|---|
| **Ordenar y agrupar** | Ordena por Nombre, Cantidad, Calidad o Categoría; Ascendente o Descendente; agrupa por categoría y/o subcategoría. Solo afecta a la pestaña actual. |
| **Mostrar Recientes / Basura / Objetos de Misión** | Activa o desactiva los grupos fijados en la pestaña actual (solo en las bolsas). |
| **Colapsar / Expandir todas las categorías** | Solo aparece cuando la pestaña está agrupada. |
| **Preferencias** | Ver [[Preferencias]]. |
| **Bindings** | Qué tecla modificadora hace qué al hacer clic en un ítem. Ver [[Objetos y clics]]. |
| **Acerca de** | La versión y el enlace a CurseForge. |

## El botón del minimapa

![Botón del minimapa](https://media.joanvilarino.online/embolsao/images/screencaps/minimap_button.png)

- **Clic izquierdo** abre Embolsao.
- **Clic derecho** muestra un menú: *Abrir*, *Preferencias*, *Abrir bolsas por defecto* (un vistazo puntual a las bolsas de Blizzard) y *Desactivar Embolsao*.
- Arrástralo alrededor del minimapa para colocarlo donde quieras.
- ¿No lo quieres? Desmarca *Activar botón de minimapa* en [[Preferencias]]; la tecla de bolsas sigue funcionando.

*Desactivar Embolsao* devuelve todo a las bolsas de Blizzard, incluida la tecla de bolsas, hasta que lo vuelvas a activar desde el mismo menú.

## Flechas de mejora de Pawn

Si usas [Pawn](https://www.curseforge.com/wow/addons/pawn), la flecha verde de *mejora* aparece también en los ítems de Embolsao. No hay que configurar nada; sin Pawn no cambia nada.

Siguiente: [[Pestañas y filtros]]
