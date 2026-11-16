# Roll Filters

Not every roll needs 3D dice. The **Roll filters** window lets each player choose which kinds of rolls they see as 3D dice: initiative, roll tables, rolls during combat, damage, other players' rolls, blind and private rolls, and big rolls. The GM sets a world default, and each player can follow it or make their own choice.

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

## Good to know

- Filters only change what you see as 3D dice. The roll itself, its chat card and other players' screens are not affected.
- To hide hidden rolls from players completely, nothing is needed: players never see the result of a roll they may not see (at most blank ghost dice, if the GM turns on **Show ghost dice for hidden rolls**). The **Blind and private rolls** filter is for the people who *can* see those rolls, such as the GM, who may not want dice for every secret check.
- To limit how many dice are thrown at all, the GM can use **Maximum dice per message**. See [Settings](Settings).
