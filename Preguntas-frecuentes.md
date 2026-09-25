# Preguntas frecuentes

🇬🇧 *[[FAQ and Troubleshooting]]*

## Combate

**¿Puedo abrir y cerrar las bolsas en combate?**
Sí en Retail, TBC Anniversary y Classic Era: la tecla de bolsas abre y cierra la ventana incluso en combate (Embolsao comprueba al entrar que el juego lo permite). Marca *Cerrar bolsas en combate* en [[Preferencias]] si prefieres que se cierre sola al empezar el combate y siga cerrada hasta que termine.

**"La ventana de bolsas no se puede cerrar en combate; se cerrará al terminar."**
El juego no deja que los addons oculten ciertas ventanas durante el combate. Embolsao lo esquiva con una tecla segura, pero donde eso no es posible la ventana espera y se cierra cuando acaba el combate. Lo mismo pasa con *"no se puede mover ni redimensionar en combate"*.

**La ventana no se actualiza en combate.**
Reorganizar la cuadrícula está prohibido durante el combate, así que el diseño se refresca en cuanto termina.

## Versiones del juego

**Classic "Forever": ¿qué es distinto?**
Su cliente no puede ejecutar los *snippets seguros* que Embolsao usa para la tecla de bolsas en combate, así que allí la tecla sigue siendo la de Blizzard: abre y cierra la ventana con normalidad fuera de combate, pero no durante él. Todo lo demás funciona.

**¿Qué funciones son solo de Retail?**
El botón *Depositar reactivos / Depositar de banda* del banco. El banco de hueste existe en Retail y Forever. Los botones de compra de pestañas del banco dependen de lo que ofrezca el banco de tu versión.

## Desactivarlo

**¿Cómo vuelvo a las bolsas de Blizzard?**
Clic derecho en el botón del minimapa → marca **Desactivar Embolsao**. Las bolsas, el banco (y la tecla de bolsas) vuelven a ser los de Blizzard hasta que lo desmarques. Para un vistazo puntual, usa **Abrir bolsas por defecto** en el mismo menú.

**Desactivé el botón del minimapa y no encuentro los ajustes.**
Botón Menú (en la ventana) → *Preferencias*, o vuelve a activarlo en *Activar botón de minimapa*.

## Mis datos

**¿Dónde se guardan mis ajustes?**
En dos archivos dentro de `WTF`: `EmbolsaoDB` (de la cuenta: pestañas compartidas, ajustes, copias del banco) y `EmbolsaoCharDB` (por personaje: ítems recientes, y las pestañas y ajustes de los personajes que tienen los suyos). Para reiniciarlo todo, cierra el juego y borra `Embolsao.lua` / `Embolsao.lua.bak` en `WTF/Account/<nombre>/SavedVariables/` y en los `SavedVariables` del personaje.

**Mi personaje secundario no aparece en el tooltip de un ítem.**
Los personajes guardan sus cantidades mientras juegan. Entra una vez con ese personaje con esta versión y aparecerá.

**Quiero las mismas pestañas en todos mis personajes.**
Es lo que ocurre por defecto: los personajes comparten un conjunto. Solo si marcaste *Personalización específica de este personaje* tiene uno el suyo; usa **Copiar preferencias de** para duplicar la configuración de un personaje en otro.

## Dudas comunes

**Faltan ítems en una pestaña.**
Revisa, por orden: los **Ítems ocultos** de la pestaña, sus **reglas de categoría** (una sola regla *Mostrar* convierte la pestaña en lista de permitidos), sus **filtros avanzados** y el **cuadro de búsqueda**. Ver [[Pestañas y filtros]]. Puede que los ítems estén también en los grupos **Recientes / Basura / Objetos de Misión** fijados arriba.

**Marqué algo como basura por error.**
Alt+clic en él → *Quitar de basura*.

**Ctrl+clic / Mayús+clic no hacen lo que espero.**
Puede que hayas cambiado los [[Bindings|Objetos y clics]] (*Menú → Bindings → Restablecer valores*), o que otro addon use el mismo modificador.

**¿Puedo traducirlo?**
Vienen incluidos inglés y español. ¿Falta tu idioma? Abre una incidencia o un pull request en GitHub.

## Informar de un fallo

Abre una [incidencia en GitHub](https://github.com/LechuckThePirate/Embolsao/issues) con:

- Tu versión del juego (Retail / TBC Anniversary / Era / Forever) y la del addon (*Menú → Acerca de*).
- Qué hiciste, qué esperabas y qué pasó.
- Si salió una ventana de error, su texto. Si tienes *BugSack* o *!BugGrabber*, el informe es aún mejor.
- Si sigue pasando con tus otros addons desactivados.

Gracias por jugar con Embolsao!!
