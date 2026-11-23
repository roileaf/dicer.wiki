# Roll Filters

Not every roll needs 3D dice. The **Roll filters** window lets each player choose which kinds of rolls they see as 3D dice: initiative, roll tables, rolls during combat, damage, other players' rolls, blind and private rolls, and big rolls. The GM sets a world default, and each player can follow it or make their own choice. Players who roll by hand can also choose, per kind of roll, which ones they throw themselves.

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

## Roll by hand, per kind of roll

If you [roll by hand](Rolling-by-Hand), the window also decides which kinds of roll you throw yourself. Next to the **3D dice** columns is a **Roll by hand** group, with the same **You** and **World default (GM)** columns:

- **Yes**: rolls of this kind are thrown by hand, as your **Roll by hand** setting says.
- **No**: rolls of this kind roll automatically: no **Roll by hand?** prompt and no throw screen. Their 3D dice still show. With **Physics decides the result** on, the dice are thrown for you and the faces that land up are the result; otherwise Foundry picks the numbers.
- **Default** (players only, shown with the world's choice, for example "Default (Yes)"): follow the GM.

So you can throw your checks and attacks yourself, and let initiative or damage roll on their own.

- The choice exists for **Initiative**, **During combat**, **Damage** and **Big rolls**. Roll tables and blind and private rolls have none: Dicer only recognizes them once their chat card exists, after the dice are thrown.
- A roll that belongs to several kinds rolls automatically when any one of them says **No**. A **Yes** on damage does not bring back the throw while **During combat** says **No**.
- Your own choice wins over the world default. The GM's **Require rolling by hand** wins over both: every roll is thrown.
- Damage is recognized in systems that give damage its own kind of roll (such as Pathfinder 2e and D&D 5e).
- It only matters when you roll by hand; with **Roll by hand** off, nothing changes.

## Good to know

- Filters only change what you see as 3D dice. The roll itself, its chat card and other players' screens are not affected.
- To hide hidden rolls from players completely, nothing is needed: players never see the result of a roll they may not see (at most blank ghost dice, if the GM turns on **Show ghost dice for hidden rolls**). The **Blind and private rolls** filter is for the people who *can* see those rolls, such as the GM, who may not want dice for every secret check.
- To limit how many dice are thrown at all, the GM can use **Maximum dice per message**. See [Settings](Settings).
