# Items and Clicks

🇪🇸 *[[Objetos y clics]]*

## What every click does

| You do | What happens |
|---|---|
| **Click** an item | Pick it up / place it, like a normal bag. |
| **Right-click** an item | Use it. It's contextual, exactly like Blizzard's bags: at a vendor it sells, at the mailbox it attaches, at the bank it deposits or withdraws, otherwise it equips or uses. |
| **Drag** an item onto a **tab** | Hides that item on that tab (asks first). |
| **Drag** an item onto an **empty-slot counter** | Places it in an empty slot of that bag. |
| Click an **empty-slot counter** | Opens that bag. |
| **Hover** an item | Its tooltip, plus the bank/alt counts and the hints for your modifier keys. |

## Merged stacks

Embolsao combines every stack of the same item into **one entry with the total count**. It still knows the real stacks behind it:

![A merged stack expanded into its real stacks](https://media.joanvilarino.online/embolsao/images/screencaps/super_stacks.png)

- **Ctrl+click** a merged stack to open a small window with its **real stacks**. You can pick up, split, use or move each one. Ctrl+click again (or close it) to fold it back.
- Only merged entries made of several stacks have this. A single stack has nothing to expand.
- If you'd rather see every stack separately all the time, untick **Consolidate Stacks** in [[Preferences]].

## Modifier keys (Bindings)

You choose which key you **hold while left-clicking** an item to trigger each action. Open **Menu → Bindings**.

| Action | Default | What it does |
|---|---|---|
| **Show stacks separately** | Ctrl | Opens the real stacks of a merged entry. |
| **Split stack** | Shift | Opens the split window for the stack (only stacks of 2 or more that aren't locked). |
| **Item actions menu** | Alt | Opens the item menu, below. |

For each action pick one of: *Unbound*, Shift, Ctrl, Alt, Ctrl+Shift, Alt+Ctrl, Alt+Shift, Alt+Ctrl+Shift. Two actions can't share a combination: choosing one that is already taken **swaps** the two. **Reset to Defaults** puts them back.

A plain click and a right-click can't be rebound. They are pick-up and use.

Helpful touches:

- The item **tooltip lists the shortcuts that apply to that item** (gold key, grey action). Hold the keys of one and its line lights up green, so you know what the click will do.
- While you hold a modifier, items that action **can't act on fade out**.

## The item actions menu

![The item actions menu](https://media.joanvilarino.online/embolsao/images/screencaps/action_menu.png)

Alt+click an item (or whatever you bound). Only the entries that make sense for that item show:

| Entry | Shown when |
|---|---|
| **Show stacks separately / Hide separate stacks** | The item is a merged entry of several stacks. |
| **Split stack** | The stack has 2 or more items and isn't locked. |
| **Link in chat** | Always. It goes into your chat box (opening it if needed). |
| **Hide on "&lt;tab&gt;"** | Always: hides the item on the tab you're viewing (asks first). |
| **Mark as junk / Unmark as junk** | Bags only, for items that aren't grey. Grey items are always junk. |
| **Remove from Recent** | The item is in the Recent group. |
| **Sell** | You're at a vendor and the item has a sell price. |

## Pinned groups

These are pulled out of the current tab and shown at the top, each under its own header. You choose per tab, in the Menu or in the tab editor, which ones show. They exist in the bags only, never in the bank.

### Recent

Whatever you **just picked up** stays pinned at the top until you dismiss it, so a new item never gets lost in the grid. It leaves when you:

- click the small **X on the item**,
- click the header's button to **remove everything from Recent**,
- use **Remove from Recent** in the item menu, or
- when the item leaves your bags.

It is remembered per character.

### Junk

Gathers your **grey items** and anything you **marked as junk**. The header has a **coin button**: click it at a vendor to **sell all the junk** listed there. Away from a vendor it's greyed out (*Visit a vendor to sell junk*). Selling prints a line in chat: *Selling N junk stack(s) worth X*.

Want it automatic? Tick **Auto-sell Junk at Vendors** in [[Preferences]] and it sells every time you open a vendor.

### Quest Items

Items that start a quest, and items tied to a quest you're on.

## Empty Slots

**Empty Slots** is always its own category. It shows **one counter per kind of bag**, labelled by profession for special bags (Quiver, Ammo Pouch, Soul Bag, Leatherworking, Inscription, Herbalism, Enchanting, Engineering, Jewelcrafting, Mining).

![Empty Slots, labelled by profession, with the drop/open tooltip](https://media.joanvilarino.online/embolsao/images/screencaps/empty_slot_professions.png)

- **Drop an item** on a counter to put it in an empty slot of that bag.
- **Click** the counter to open that bag on its own.

Next: [[Preferences]]
