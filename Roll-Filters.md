# Roll Filters

Not every roll needs 3D dice. The **Roll filters** window lets each player choose which kinds of rolls they see as 3D dice: initiative, roll tables, rolls during combat, damage, other players' rolls, blind and private rolls, and big rolls. The GM sets a world default, and each player can follow it or make their own choice. The same window is where you turn on rolling by hand, for all rolls or only some kinds.

## Open the window

Open **Configure Settings → Dicer → Roll filters**. Each change is saved as soon as you make it.

<!-- screenshot: the Roll filters window as seen by a GM -->

## The filters

Each row is one kind of roll:

| Filter | What it covers |
| --- | --- |
| **Initiative** | Initiative rolls from the combat tracker or a sheet. |
| **Roll tables** | Results drawn from a roll table. |
| **During combat** | Any roll while an encounter is running. |
| **Damage** | Damage rolls, in systems that mark them (such as Pathfinder 2e and D&D 5e). |
| **Other players' rolls** | Rolls made by anyone else, the GM included. |
| **Blind and private rolls** | Blind rolls, GM-only rolls and whispers. |
| **Big rolls** | Rolls with more dice than a number you choose (a fireball's 10d6, say). |

For each one, pick:

- **Show**: show these rolls as 3D dice, as usual.
- **Only my own**: show them only when you made the roll.
- **Skip**: never show them as 3D dice.

A skipped roll posts its chat card at once, as it would with 3D dice off. A roll that belongs to several kinds (a damage roll during combat, say) is skipped when any one of them says so.

### Big rolls

Below the table, **A big roll has more dice than** sets the number of dice above which a roll counts as big. It is 10 unless changed. You can set your own number, and the GM can set the world's.

## World default and your own choice

The window has a **You** column for every player, and a **World default (GM)** column that only the GM sees.

- **World default (GM)**: the GM's choice for the whole world. It applies to every player who leaves a filter on **Default**.
- **You**: your own choice. **Default** (shown with the world's current choice, for example "Default (Show)") follows the GM. Any other choice wins over the world default, on your screen only.

With nothing chosen anywhere, every roll is shown.

## Roll by hand

The window is also where you choose which rolls you [throw by hand](Rolling-by-Hand). Next to the **3D dice** columns is a **Roll by hand** group, with the same **You** and **World default (GM)** columns. Each choice is one of:

- **Off**: the roll rolls automatically. Its 3D dice still show. With **Physics decides the result** on, the dice are thrown for you and the faces that land up are the result; otherwise Foundry picks the numbers.
- **Ask each time**: a **Roll by hand?** prompt lets you choose for each roll.
- **Always**: you throw the roll yourself.

### All rolls

The first row, **All rolls**, sets it for every roll you make. It is Off until you or the GM change it. (Before 1.4.5 this was the **Roll by hand** setting in the settings list; your choice there was kept.)

### A kind of its own

**Initiative**, **During combat**, **Damage** and **Big rolls** can each have their own choice, which wins over **All rolls** in either direction:

- **All rolls**: Always, **Initiative**: Off. You throw everything except initiative.
- **All rolls**: Off, **Damage**: Always. You throw only your damage.

Left on **Default**, a kind follows **All rolls**. The label shows what that is, for example "Default (Always)".

- A roll that belongs to several kinds takes the most cautious choice made for them: **Off** first, then **Ask each time**, then **Always**. Kinds left on Default do not count.
- Roll tables and blind and private rolls have no choice of their own: Dicer only recognizes them once their chat card exists, after the dice are thrown.
- Damage is recognized in systems that give damage its own kind of roll (such as Pathfinder 2e and D&D 5e).

### You and the world default

- **World default (GM)**: the GM's choice, for **All rolls** and for each kind (a kind can stay **As "All rolls"**). It applies wherever a player leaves **Default**.
- **You**: your own choice wins over the world default, row by row. The world's choice for a kind wins over your own **All rolls**, until you set that kind yourself.
- **Who may roll by hand** still decides who can throw at all.

### With Require rolling by hand

When the GM turns on **Require rolling by hand**, every roll is thrown and the players' own choices do not count, with one exception: a kind the **world default** sets to **Off** is exempt, for everyone. A GM can require hand rolls and still let the NPCs' initiative roll itself, by setting **Initiative** to Off in the **World default (GM)** column.

## Roll All and Roll NPCs

Since 1.4.9, when the GM clicks **Roll All** or **Roll NPCs** in the combat tracker, the initiative dice of all those combatants are one throw: they appear together and tumble against each other, on every screen that sees them. There is nothing to set.

- With **Physics decides the result** on, the GM does not wait for one throw after the other. Physics decides each combatant's result at once, unseen, and the dice shown land on those results.
- Initiative you throw by hand (**Always**, or **Ask each time** answered **Throw by hand**) still comes one combatant at a time.
- The dice of hidden combatants land in the **GM private corner** on the GM's screen (see [Roll areas](Roll-Areas)), as a second throw.
- A very large group (more than 60 dice) is thrown as several throws, side by side.
- Rolling initiative for one combatant is as before.
- In Pathfinder 2e with the check dialog shown, **Roll NPCs** opens one dialog per combatant, and each roll you confirm is its own throw. With the dialog off, they are one throw.

## Good to know

- Filters only change what you see as 3D dice. The roll itself, its chat card and other players' screens are not affected.
- To hide hidden rolls from players completely, nothing is needed: players never see the result of a roll they may not see (at most blank ghost dice, if the GM turns on **Show ghost dice for hidden rolls**). The **Blind and private rolls** filter is for the people who *can* see those rolls, such as the GM, who may not want dice for every secret check.
- To limit how many dice are thrown at all, the GM can use **Maximum dice per message**. See [Settings](Settings).
