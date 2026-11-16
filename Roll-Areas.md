# Roll Areas

A roll area is the part of the screen where dice land. By default dice use the whole table, but the GM can give each player their own area, so everyone's dice land in a predictable place and stay out of the way of the scene. This page explains how the GM sets areas up, what players see, and the settings that go with them.

## Edit the areas (GM)

Open **Configure Settings → Dicer → Edit roll areas**. The **Dicer roll areas** editor lays a rectangle over your screen.

1. Pick the area to change in **Area to edit**:
   - **Default (everyone)**: the area for anyone without one of their own.
   - each player by name;
   - **GM private corner**: where rolls only GMs can see land on the GM's screen (see below).
2. Drag the rectangle to move it, and drag its handles to resize it. Or pick a preset: **Full**, **Centre**, **Bottom** or **Corner**.
3. Press **Save**. Only the areas you changed are saved. **Reset** puts the area you are editing back to **Full** (the GM private corner back to **Corner**), and **Cancel** (or Escape) closes without saving.

<!-- screenshot: the roll area editor with a player's area selected -->

An area can never shrink below 240 by 180 pixels (or the whole table, if that is smaller) and can never go off-screen, so it cannot get lost. Areas are stored as fractions of the table (the window without the sidebar), so they work on any screen size and survive resizing the window. When many dice are rolled, a throw grows beyond its rectangle so the dice always fit.

## What players see

Players can open the same editor, but only to preview their own area: "This is where your dice land on this screen. Only the GM can change it." Each player can make every area bigger or smaller on their own screen with **Roll area size** (see below).

A player's dice land in that player's area on every screen, so everyone sees them in the same place. Areas reveal nothing beyond who rolled.

Pets that rest **Near the dice** sit in their owner's roll area. See [Pets](Pets). When you roll by hand, your dice float in your roll area while you hold them. See [Rolling by hand](Rolling-by-Hand).

## GM private corner

With **GM private corner** on, rolls only GMs can see (blind rolls and GM-only whispers) land in their own corner on the GM's screen, away from the scene. Players' screens are never affected. Set where the corner is by choosing **GM private corner** in the editor.

## Settings

In **Configure Settings → Dicer**, under Roll areas.

| Setting | Who | What it does |
| --- | --- | --- |
| **Per-player roll areas** | World (GM) | Throw each player's dice in the area the GM gave them, on every screen. Off throws everyone's dice in the default area. On by default. |
| **Roll area size** | Each player | Makes every roll area bigger or smaller on your screen only, around its centre (0.5x to 1.5x). |
| **GM private corner** | World (GM) | On the GM's screen, throws GM-only rolls in their own corner. Off by default. |

Modules can also read and set roll areas; see [API](API).
