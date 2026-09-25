# Tabs and Filters

🇪🇸 *[[Pestañas y filtros]]*

Tabs are the column of icons on the left of the window. Each tab is a **live view of your bags**: it shows only the items that match the tab's rules, and updates as your bags change. The one tab that always exists is **All**.

## Using tabs

- **Click** a tab to switch to it. Hover for its name.
- **Drag** a tab up or down the column to reorder it.
- **Right-click** a tab for its menu:
  - **Edit** — opens the tab's editor (see [[Custom Tabs]]).
  - **Equip / Unequip Gearset** — only on Gearset tabs (see [[Gearsets]]).
  - **Hide / Show** — hides the tab without deleting it. *All* can't be hidden.
  - **Delete** — only for tabs you created. It asks for confirmation.
- **Right-click the empty space** in the sidebar to list your hidden tabs; click one to bring it back. If there are none it says *No hidden tabs*.
- **+** at the bottom of the column creates a new tab.
- If you have more tabs than fit, the column scrolls.

The **Manage Tabs** lists in [[Preferences]] show every tab (hidden ones too) with up/down arrows, a visibility check box and a delete button, once for the bags and once for the bank.

### Which tab opens first

*Default Tab* in [[Preferences]] chooses it: *Last Selected* (the default) reopens on whichever tab you used last, or you can pin one particular tab.

## Sorting and grouping

Open the **Menu → Sort and Group**. These settings belong to **the tab you are looking at**: each tab remembers its own.

![Sorted and grouped by type, with class/subclass headers](https://media.joanvilarino.online/embolsao/images/screencaps/category_sort.png)

| Setting | Options |
|---|---|
| **Sort by** | Name, Quantity, Quality, Category |
| **Direction** | Ascending, Descending |
| **Group by category** | Puts a header before each item class (Weapon, Armor, Consumable…) |
| **Group by subcategory** | Adds a nested header for each subclass (Sword, Plate, Potion…) |

With grouping on, click any **header** to collapse or expand it, or use **Collapse All Categories / Expand All Categories** in the Menu. By default (*Synchronize Category Visibility* in [[Preferences]]) collapsing a category collapses it on every tab; turn that off to keep a separate collapsed state per tab.

Next to the pane's title (*Bags* / *Bank*) a line reminds you of the current order, e.g. *Sorted by Category (Ascending)*.

## What a tab shows

A tab's contents are decided by these layers, in this order:

1. **Hidden items** — items you dragged onto the tab's *Hidden Items* list never show here. This always wins.
2. **Forced items** — items on the *Forced Items* list always show, ignoring the category rules and advanced filters below (but not the hidden list).
3. **Category rules** — *Show* / *Hide* rules for an item class, or for a class and one subclass.
4. **Advanced filters** — conditions on quality, item level or a stat.

Then the pinned groups (Recent, Junk, Quest Items) are pulled out of the tab into their own headers at the top. See [[Items and Clicks]].

### Category rules

A rule says *Show* or *Hide* for a **category** (an item class such as Weapon, Armor, Consumable, Trade Goods…) and, optionally, one **subcategory** (Sword, Plate, Potion…). You can also pick **All Categories**.

How rules combine:

- **The most specific rule wins.** A rule for *Weapon → Sword* beats a rule for *Weapon*, which beats *All Categories*. The order in the list doesn't matter.
- If **no rule matches** an item, the tab acts as a **block list** (the item shows) — *unless* the tab has at least one *Show* rule anywhere, in which case it acts as an **allow list** and the item is hidden.
- A tab with no rules at all shows everything.

Examples:

- *Only potions and food*: one rule — **Show → Consumable**. (A *Show* rule makes the tab an allow list.)
- *Everything except weapons*: **Hide → Weapon**. (Only *Hide* rules, so everything else still shows.)
- *Everything except swords*: **Show → All Categories**, then **Hide → Weapon → Sword**.
- *Weapons but no daggers*: **Show → Weapon**, **Hide → Weapon → Dagger**.

![Stacking Show/Hide category rules](https://media.joanvilarino.online/embolsao/images/screencaps/custom_category_filter.png)

### Advanced filters

A collapsed section at the bottom of the editor (click its title to open it). Each filter is one condition:

- **Quality** — Poor (grey) up to Legendary.
- **Item Level**.
- **Stat** — Strength, Agility, Stamina, Intellect, Spirit, Critical Strike, Haste, Mastery, Versatility, Armor. Only the stats your game version actually has are offered.

with a comparison: `>`, `>=`, `<`, `<=`, `==`, `~=` (not equal), and a value. Examples: *Quality >= Rare*, *Item Level > 200*, *Intellect == 0*.

**All conditions must be true at once** (they are combined with AND), and they're checked after the category rules. An item that doesn't have a stat counts as 0 for it, so "has no Intellect" is simply *Intellect == 0*.

### Hiding an item on a tab

Any of these:

- **Drag** the item from the grid onto a tab. It asks *Hide "&lt;item&gt;" from the "&lt;tab&gt;" tab?* and hides it there.
- Use **Alt+click → Hide on "&lt;tab&gt;"** in the [[item menu|Items and Clicks]].
- Drag it into the tab's *Hidden Items* list in the editor.

To bring it back, open the tab's editor and remove it from the *Hidden Items* list.

## Customizing "All"

Even **All** can be edited: right-click it → **Edit**. Its window is titled *Edit Built-in Tab* and works like any other, with one extra button, **Reset**, which restores the factory setup (this clears the hidden items, rules and filters you added — it asks first).

Next: [[Custom Tabs]]
