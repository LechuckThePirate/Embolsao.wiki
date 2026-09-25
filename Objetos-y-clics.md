# Objetos y clics

🇬🇧 *[[Items and Clicks]]*

## Qué hace cada clic

| Haces | Qué pasa |
|---|---|
| **Clic** en un ítem | Lo coges / lo sueltas, como en una bolsa normal. |
| **Clic derecho** en un ítem | Lo usas. Depende del contexto, igual que las bolsas de Blizzard: en un vendedor lo vende, en el buzón lo adjunta, en el banco lo deposita o lo retira, y si no, lo equipa o lo usa. |
| **Arrastrar** un ítem a una **pestaña** | Oculta ese ítem en esa pestaña (pregunta antes). |
| **Arrastrar** un ítem a un **contador de huecos vacíos** | Lo coloca en un hueco vacío de esa bolsa. |
| Clic en un **contador de huecos vacíos** | Abre esa bolsa. |
| **Pasar el ratón** por un ítem | Su tooltip, más las cantidades del banco y de tus otros personajes y las pistas de tus teclas modificadoras. |

## Stacks fusionados

Embolsao combina todos los stacks del mismo ítem en **una sola entrada con la cantidad total**. Sigue sabiendo cuáles son los stacks reales que hay detrás:

![Un stack fusionado desplegado en sus stacks reales](https://media.joanvilarino.online/embolsao/images/screencaps/super_stacks.png)

- **Ctrl+clic** en un stack fusionado abre una ventanita con sus **stacks reales**. Puedes coger, dividir, usar o mover cada uno. Ctrl+clic otra vez (o ciérrala) para plegarlo.
- Solo lo tienen las entradas fusionadas de varios stacks. Un stack suelto no tiene nada que desplegar.
- Si prefieres ver siempre cada stack por separado, desmarca **Consolidar stacks** en [[Preferencias]].

## Teclas modificadoras (Bindings)

Tú eliges qué tecla **mantienes mientras haces clic izquierdo** en un ítem para lanzar cada acción. Abre **Menú → Bindings**.

| Acción | Por defecto | Qué hace |
|---|---|---|
| **Ver pilas por separado** | Ctrl | Abre los stacks reales de una entrada fusionada. |
| **Dividir pila** | Mayús | Abre la ventana de dividir para el stack (solo stacks de 2 o más que no estén bloqueados). |
| **Menú de acciones del ítem** | Alt | Abre el menú del ítem, más abajo. |

Para cada acción elige entre: *Sin asignar*, Mayús, Ctrl, Alt, Ctrl+Mayús, Alt+Ctrl, Alt+Mayús, Alt+Ctrl+Mayús. Dos acciones no pueden compartir combinación: si eliges una que ya está en uso, las dos acciones se **intercambian**. **Restablecer valores** lo deja como venía.

El clic normal y el clic derecho no se pueden reasignar: son coger y usar.

Detalles útiles:

- El **tooltip del ítem lista los atajos que le aplican** (tecla en dorado, acción en gris). Mantén las teclas de uno y su línea se ilumina en verde, así sabes qué hará el clic.
- Mientras mantienes un modificador, los ítems sobre los que esa acción **no puede actuar se atenúan**.

## El menú de acciones del ítem

![El menú de acciones del ítem](https://media.joanvilarino.online/embolsao/images/screencaps/action_menu.png)

Alt+clic en un ítem (o la tecla que hayas asignado). Solo aparecen las entradas que tienen sentido para ese ítem:

| Entrada | Aparece cuando |
|---|---|
| **Ver pilas por separado / Ocultar pilas separadas** | El ítem es una entrada fusionada de varios stacks. |
| **Dividir pila** | El stack tiene 2 o más ítems y no está bloqueado. |
| **Enlazar en el chat** | Siempre. Lo pone en tu cuadro de chat (abriéndolo si hace falta). |
| **Ocultar en "&lt;pestaña&gt;"** | Siempre: oculta el ítem en la pestaña que estás viendo (pregunta antes). |
| **Marcar como basura / Quitar de basura** | Solo en las bolsas, para ítems que no son grises. Los grises siempre son basura. |
| **Quitar de Recientes** | El ítem está en el grupo Recientes. |
| **Vender** | Estás en un vendedor y el ítem tiene precio de venta. |

## Grupos fijados

Se sacan de la pestaña actual y se muestran arriba, cada uno bajo su cabecera. Eliges por pestaña, en el Menú o en el editor de la pestaña, cuáles se ven. Solo existen en las bolsas, nunca en el banco.

### Recientes

Lo que **acabas de recoger** se queda fijado arriba hasta que lo descartes, para que un ítem nuevo nunca se pierda en la cuadrícula. Sale de ahí cuando:

- haces clic en la pequeña **X del ítem**,
- haces clic en el botón de la cabecera para **quitar todo de Recientes**,
- usas **Quitar de Recientes** en el menú del ítem, o
- el ítem sale de tus bolsas.

Se recuerda por personaje.

### Basura

Reúne tus **ítems grises** y todo lo que hayas **marcado como basura**. La cabecera tiene un **botón de moneda**: haz clic en un vendedor para **vender toda la basura** de la lista. Lejos de un vendedor aparece atenuado (*Visita a un vendedor para vender la basura*). Al vender sale una línea en el chat: *Vendiendo N montón(es) de basura por X*.

¿La quieres automática? Marca **Vender basura automáticamente** en [[Preferencias]] y se vende cada vez que abres un vendedor.

### Objetos de Misión

Ítems que inician una misión e ítems ligados a una misión que tienes en curso.

## Huecos vacíos

**Huecos vacíos** es siempre su propia categoría. Muestra **un contador por cada tipo de bolsa**, con el nombre de la profesión en las bolsas especiales (Carcaj, Bolsa de munición, Bolsa de almas, Peletería, Inscripción, Herboristería, Encantamiento, Ingeniería, Joyería, Minería).

![Huecos vacíos, con el nombre de cada profesión y el tooltip de soltar/abrir](https://media.joanvilarino.online/embolsao/images/screencaps/empty_slot_professions.png)

- **Suelta un ítem** sobre un contador para colocarlo en un hueco vacío de esa bolsa.
- **Haz clic** en el contador para abrir esa bolsa por separado.

Siguiente: [[Preferencias]]
