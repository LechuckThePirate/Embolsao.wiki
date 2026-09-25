# Custom Tabs

🇪🇸 *[[Pestañas personalizadas]]*

You can make as many tabs as you want, each with its own name, icon and rules. Press **+** at the bottom of the tab column.

## Step 1 — choose the type

![Choosing a tab type](https://media.joanvilarino.online/embolsao/images/screencaps/tab_type_choose.png)

| Type | Use it for |
|---|---|
| **Filter** | Category rules, hidden/forced items and advanced filters — a live view of your bags. |
| **Gearset** | A fixed list of items you equip as a set (fishing, a profession, a second spec…). See [[Gearsets]]. |

## Step 2 — build a Filter tab

![Creating a custom tab](https://media.joanvilarino.online/embolsao/images/screencaps/new_custom_tab_form.png)

The *Create Custom Tab* window has these parts:

1. **Name** — required. Leaving it empty says *Give the tab a name first.*
2. **Icon** — click the icon button to open *Select Icon* and search icons by English keyword (*potion, sword, ore…*). Or **drop an item** on the button to use that item's icon.
3. **Hidden Items** — drag items from your bags into this list to hide them on this tab.
4. **Forced Items** — drag items here to always show them on this tab, whatever the rules say.
5. **Categories Filter** — pick a **Category** (or *All Categories*), an optional **Subcategory** (*Any* by default), choose **Show** or **Hide**, and press **Add**. Adding a rule that already exists says *That category already has a rule.* Rules appear in the list below; remove one to undo it. How rules combine is explained in [[Tabs and Filters]].
6. **Advanced Filters** — collapsed by default. Quality, item level, or a stat, with a comparison.
7. Options for the tab: grouping (by category / subcategory) and whether the **Recent**, **Junk** and **Quest Items** groups show on this tab. They are the same settings as in the window's Menu.
8. **Create** (or **Update** when editing) and **Cancel**.

Once a tab exists, right-click it → **Edit** to change any of this.

![Editing a tab's hidden items, with Reset](https://media.joanvilarino.online/embolsao/images/screencaps/hide_items.png)

## Recipes

**A "Consumables" tab**

- Name: *Consumables*, pick a potion icon.
- Rule: **Show → Consumable**.

**A "Gear to sell" tab** (green-and-lower armor and weapons)

- Rules: **Show → Armor**, **Show → Weapon**.
- Advanced filter: **Quality <= Uncommon**.

**"Everything but crafting materials"**

- Rules: **Show → All Categories**, **Hide → Trade Goods**.

**A tab with one odd item in it**

- Add the item to **Forced Items** — it shows there even if no rule would let it in.

## Editing, hiding, deleting, resetting

- **Edit** — right-click the tab → *Edit*.
- **Hide** — right-click → *Hide*. Get it back by right-clicking the empty sidebar space, or from *Manage Tabs* in [[Preferences]].
- **Delete** — right-click → *Delete* (asks first). Built-in tabs can't be deleted; use **Reset** in their editor instead.
- **Reorder** — drag the tabs in the column.

## Separate tabs for the bank

The bank window can have its **own** set of tabs, kept apart from the bags' (the default). Turn that off with *Separate tabs for Bank and Bags* in [[Preferences]] and both panes share one set. See [[Bank and Alts]].

Next: [[Gearsets]]
