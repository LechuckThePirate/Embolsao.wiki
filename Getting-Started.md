# Getting Started

🇪🇸 *[[Primeros pasos]]*

## Installing

Install it from CurseForge (or with your usual addon manager). To install by hand, put the `Embolsao` folder in the AddOns folder of your game version:

```
World of Warcraft/_retail_/Interface/AddOns/Embolsao/
World of Warcraft/_anniversary_/Interface/AddOns/Embolsao/
World of Warcraft/_classic_era_/Interface/AddOns/Embolsao/
World of Warcraft/_classic_beta_/Interface/AddOns/Embolsao/
```

There is nothing to configure in files: everything is set up in game.

The first time you log in, and after each update, a small **welcome window** shows what changed in the new version. Tick *Don't show this message again* to silence it until the next version.

## Opening and closing the window

- Press your **bags key** (B by default, or whichever key you bound to *Toggle Backpack* / *Open All Bags* in the game's key bindings). Embolsao takes over: the window opens instead of Blizzard's bags.
- Click the **minimap button** (see below).
- Visiting a banker, a mailbox or a vendor opens it automatically, like the default bags do.

The bags key also works **in combat** on Retail, TBC Anniversary and Classic Era, even though the window contains protected item buttons. You can turn that off with *Close bags in combat* in [[Preferences]]. See [[FAQ and Troubleshooting]] for the "Forever" exception.

## The window

![Main window](https://media.joanvilarino.online/embolsao/images/screencaps/main_window.png)

From left to right and top to bottom:

- **Tab sidebar** — filters for what you see. You start with *All*; you build the rest. See [[Tabs and Filters]].
- **Search box** — type part of an item's name; the grid narrows as you type. It matches item names only (not the tooltip text), ignoring capitals. Clear it with the X in the box.
- **Menu button** — sorting, grouping, the Recent/Junk/Quest Items groups, and the doors to *Preferences*, *Bindings* and *About*.
- **Item grid** — every item you carry. Identical items from different bags are merged into one entry with the total count. See [[Items and Clicks]].
- **Footer** — your money, your XP bar (with rested XP), and the memory the addon is using.

You can **drag** the window by its title, and **resize** it with the grip in the bottom-right corner: widening it adds columns instead of just adding empty space. The position and size are remembered (turn that off with *Remember Window Position*). You can't move or resize it in combat.

### Fading while you walk

Like the world map, the window can become see-through while your character moves, so it never hides what's ahead. Hover it and it comes back. How transparent it gets is the *Opacity while moving* slider in [[Preferences]]; set it to 100% to switch the fade off. *Background Opacity* sets how see-through the window is when you're standing still.

![The window fading while walking](https://media.joanvilarino.online/embolsao/images/screencaps/transparency_walking.png)

## The Menu button

Next to the search box. The top of the menu acts on the pane you're looking at (when the bank is open too, there's one submenu for *Bank* and one for *Bags*):

| Entry | What it does |
|---|---|
| **Sort and Group** | Sort by Name, Quantity, Quality or Category; Ascending or Descending; group by category and/or subcategory. Applies to the current tab only. |
| **Show Recent / Show Junk / Show Quest Items** | Turn the pinned groups on or off for the current tab (bags only). |
| **Collapse All Categories / Expand All Categories** | Only shown while the tab is grouped. |
| **Preferences** | See [[Preferences]]. |
| **Bindings** | Which modifier key does what when you click an item. See [[Items and Clicks]]. |
| **About** | Version and the CurseForge link. |

## The minimap button

![Minimap button](https://media.joanvilarino.online/embolsao/images/screencaps/minimap_button.png)

- **Left-click** opens Embolsao.
- **Right-click** shows a small menu: *Open*, *Preferences*, *Open Default Bags* (a one-off peek at Blizzard's own bags), and *Disable Embolsao*.
- Drag it around the minimap ring to place it where you like.
- Don't want it? Untick *Enable Minimap Button* in [[Preferences]] — the bags key still works.

*Disable Embolsao* hands everything back to Blizzard's bags, including the bags key, until you enable it again from the same menu.

## Pawn upgrade arrows

If you use [Pawn](https://www.curseforge.com/wow/addons/pawn), the green *upgrade* arrow shows on items in Embolsao too. Nothing to set up; without Pawn nothing changes.

Next: [[Tabs and Filters]]
