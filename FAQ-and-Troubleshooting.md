# FAQ and Troubleshooting

🇪🇸 *[[Preguntas frecuentes]]*

## Combat

**Can I open and close the bags in combat?**
Yes on Retail, TBC Anniversary and Classic Era: the bags key opens and closes the window even in combat (Embolsao checks at login that the game allows it). Tick *Close bags in combat* in [[Preferences]] if you'd rather it closes itself when combat starts and stays shut until it ends.

**"The bags window can't be closed in combat; it will close when combat ends."**
The game doesn't let addons hide certain windows during combat. Embolsao works around it with a secure key, but where that isn't possible the window simply waits and closes once combat ends. The same goes for *"can't be moved or resized in combat"*.

**The window doesn't update in combat.**
Rearranging the grid is forbidden during combat, so the layout is refreshed the moment combat ends.

## Game versions

**Classic "Forever": what's different?**
Its client can't run the *secure snippets* that Embolsao uses for the bags key in combat, so there the key stays Blizzard's: it opens and closes the window normally out of combat, but not during combat. Everything else works.

**Which features are Retail-only?**
The *Deposit Reagents / Deposit Warbound* button at the bank. The Warband Bank is available on Retail and Forever. Bank tab purchase buttons depend on what your version's bank offers.

## Turning it off

**How do I go back to Blizzard's bags?**
Right-click the minimap button → tick **Disable Embolsao**. Bags and bank (and the bags key) are Blizzard's again until you untick it. For a one-off look, use **Open Default Bags** in the same menu.

**I disabled the minimap button and can't find the settings.**
Menu button (in the window) → *Preferences*, or just re-enable it under *Enable Minimap Button*.

## My data

**Where are my settings saved?**
In two files in `WTF`: `EmbolsaoDB` (account-wide: shared tabs, settings, bank copies) and `EmbolsaoCharDB` (per character: recent items, and the tabs and settings of characters that have their own). To reset everything, close the game and delete `Embolsao.lua` / `Embolsao.lua.bak` under `WTF/Account/<name>/SavedVariables/` and the character's `SavedVariables`.

**My alt doesn't appear in an item's tooltip.**
Characters save their counts as they play. Log that alt in once with this version and it appears.

**I want the same tabs on all my characters.**
That's the default: characters share one set. Only if you ticked *Character Specific Customization* does a character have its own; use **Copy Preferences From** to duplicate one character's setup onto another.

## Common questions

**Some items are missing from a tab.**
Check, in order: the tab's **Hidden Items**, its **category rules** (a single *Show* rule turns the tab into an allow list), its **advanced filters**, and the **search box**. See [[Tabs and Filters]]. The items may also be in the **Recent / Junk / Quest Items** groups pinned at the top.

**I marked something as junk by mistake.**
Alt+click it → *Unmark as junk*.

**Ctrl+click / Shift+click don't do what I expect.**
You may have changed the [[Bindings|Items and Clicks]] (*Menu → Bindings → Reset to Defaults*), or another addon uses the same modifier.

**Can I translate it?**
English and Spanish are included. Missing your language? Open an issue or a pull request on GitHub.

## Reporting a bug

Open an [issue on GitHub](https://github.com/LechuckThePirate/Embolsao/issues) with:

- Your game version (Retail / TBC Anniversary / Era / Forever) and the addon version (*Menu → About*).
- What you did, what you expected and what happened.
- If an error window popped up, its text. If you have *BugSack* or *!BugGrabber*, the report is even better.
- Whether it still happens with your other addons disabled.

Thanks for playing with Embolsao!!
