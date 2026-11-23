# Chat Dice Tray

The chat dice tray is a row of dice docked under the chat box. Click dice to build a roll, add a modifier, and press **Roll**; Dicer throws it like any other roll. The tray fits your world's game system, with its own helper buttons where the rules have them (advantage and disadvantage, fortune and misfortune, flat checks, Duality rolls, edges and banes), and if you may roll by hand you can drag dice out of it onto the table to throw them yourself.

<!-- screenshot: the chat dice tray under the chat box, with dice picked -->

## Build a roll

- **Add a die**: click it. A count appears on the die.
- **Remove a die**: right-click it (or Shift-click it). With a die focused, Backspace, Delete or the minus key also removes one.
- **Quick counts**: press and hold a die to open a menu of counts from 2 to 10 (2d6, 3d6 and so on).
- **Modifier**: type a number in the modifier box, or use the minus and plus buttons beside it.
- **Clear the dice**: the eraser button empties the tray.
- **Roll**: rolls the dice. The button's tooltip shows the formula it will roll.

The roll is posted as a normal Foundry roll, so it shows up in the chat and is animated like any roll you make from a sheet.

The die buttons are tinted in your own dice theme, so the tray matches your dice.

## Who sees it

The tray has no mode picker of its own. It uses the chat's own roll-mode buttons: whatever mode the chat is set to (public, private GM, blind, self) is the mode of your tray roll.

## System helpers

The dice the tray offers and its helper buttons follow the world's game system. Systems not listed here get the standard dice (d4, d6, d8, d10, d12, d20, d100) and no helpers.

### D&D 5e

**Adv** and **Dis** buttons: advantage rolls two d20 and keeps the highest, disadvantage keeps the lowest. Switching one on adds the second d20 for you. The same buttons appear in the quick-count menu of the d20. This also applies to the other 5e-style systems Dicer knows (SW5e, Level Up A5E and Black Flag).

### Pathfinder 2e and Starfinder 2e

- **Fortune** and **Misfortune** buttons: roll the d20 twice and use the higher (fortune) or the lower (misfortune).
- **Flat check buttons**: two buttons after the dice, **DC 5** and **DC 11** (the usual flat checks for concealed and hidden targets). One click rolls a flat check against that DC, with fortune or misfortune if one is on, and posts it as the system's own check card, coloured by its degree of success. A natural 20 or a natural 1 moves the result one step, as the rules say. Your picked dice stay as they were.

### Daggerheart

The tray shows d4 to d20 and **Adv** and **Dis** buttons (advantage adds a d6 to the roll, disadvantage subtracts one).

Press **Roll** with no dice picked, or with exactly 2d12, and the tray makes a real **Duality roll** through Daggerheart's own roll dialog, where you add traits and experiences. **Adv** or **Dis** carries into it as the system's advantage or disadvantage. The tray's modifier is not carried over, since the dialog adds its own.

### Draw Steel

The tray shows the d10 and the d6, with **Edge** (+2 to the power roll) and **Bane** (−2) buttons.

### Other systems

Some systems get the dice they use, without helpers: Savage Worlds (d4 to d20), Cyberpunk RED (d6 and d10), Call of Cthulhu 7th edition (d4, d6, d8, d10, d20 and d100) and Fate (Fate dice).

## Drag a die out to throw it by hand

If you may roll by hand (see [Rolling by hand](Rolling-by-Hand)), you can drag dice out of the chat and drop them on the table to throw them yourself:

- drag one die to throw that die (or as many of it as you picked);
- drag the **Roll** button to throw everything you picked.

The throw screen opens with those dice, and the roll is posted once they land. If you may not roll by hand, dragging never throws, and **Roll** rolls as usual.

## Customize your tray

Click the gear button (**Customize the tray**) to open the Customize panel:

- **Which dice show**: click a die to show or hide it (at least one stays). The choices include d2 (a coin) and Fate dice.
- **Show** the system's helper buttons (for example "Show Adv / Dis"), if the system has them.
- **Show the modifier**.
- **Flat check buttons (DC 5, 11)**, in Pathfinder 2e and Starfinder 2e.
- **Reset to this system's tray**: back to the system's own setup.

Your choices are saved with your Foundry user, so they follow you to any device.

## Turning it off

- **Chat dice tray** (each player, in **Configure Settings → Dicer** under Chat and dice trays) turns the tray off.
- The tray stays hidden while another module's dice tray is on (**Dice Tray**, or **PF2e HUD**'s dice panel), so you never get two trays. Each player is asked once which one they want: **Use Dicer's chat dice bar** turns the other tray off, **Keep …** turns Dicer's off. Nothing changes until you choose. You are asked again after a Dicer update unless you tick **Don't show this again**. With Force Client Settings active, the GM can apply the choice to everyone, as a default players can change or locked.
- Like the rest of Dicer, it is not shown while Dice So Nice is active.

The **Dice tray** window under the token controls is a different, smaller tray for free hand throws; see [Rolling by hand](Rolling-by-Hand).
