# Settings

A complete reference of Dicer's settings, in the order they appear in **Configure Settings → Dicer**. At the top are buttons that open Dicer's windows; below them the settings are grouped under headings. For each setting you will find who it applies to, its default and what it does.

**Who it applies to** means:

- **World (GM)**: the GM sets it once for everyone in the world. Players do not see it in their settings.
- **Per device**: each player sets it for themselves, on the computer or browser they are using. It does not follow them to another device.
- **Per player**: saved with the player's user, so it follows them to any device.

## Windows

These buttons sit at the top of **Configure Settings → Dicer**. Every player can open them; inside, the GM can also change world choices.

### Theme browser

Button: **Browse dice themes**. Browse built-in, world, your own and module dice themes with previews; use one as your default, for a die type, a roll type, one of your characters or a damage type; duplicate, edit, import or export your own. The GM can also publish themes to the world, set the world default theme and push a theme to every player. This is also where you choose your dice and the world default (there is no dropdown for them in the settings list). See [Themes](Themes).

### Appearance editor

Button: **Design your dice**. The dice editor: build a dice look layer by layer with a live turning preview and save it as one of your themes. The GM can also save it as a world theme. See [Dice editor](Dice-Editor).

### Dice tray

Button: **Dice tray**. Dress the tray your dice land in on the table: its shape, surface, rim and floor design. The GM also sets up the table tray everyone uses. Drag the tray's rim to move it and its corner to resize it. Since 1.5.8 its tuck button (beside the pop-out button) tucks it away: it then slides in only while dice roll, and the small tab at the bottom of the screen under it brings it back. This replaces the old **Show the dice tray** setting.

### Damage type map

Button: **Edit damage dice themes**. Choose the look, colours and landing sound of each damage type's dice. Each player can set **My override** for their own dice; the GM sets the **World choice** and custom landing sounds. See [Damage dice](Damage-Dice).

### Trigger rules

Button: **Edit trigger rules**. Choose which effects, sounds and macros fire for which dice results. Everyone has their own rules (**Mine**), applied after the world rules; only the GM edits the **World** rules. See [Effects and triggers](Effects-and-Triggers).

### Roll filters

Button: **Roll filters**. Choose which kinds of roll you see as 3D dice: **Initiative**, **Roll tables**, **During combat**, **Damage**, **Other players' rolls**, **Blind and private rolls** and **Big rolls**. Each can be **Show**, **Only my own** or **Skip**, and **A big roll has more dice than** sets what counts as big (10 unless changed). Your choices are per player; the GM also sets a **World default (GM)** column, which applies wherever a player leaves **Default**. The window also holds **Roll by hand**: **All rolls** (**Off**, **Ask each time** or **Always**) and a choice of their own for **Initiative**, **During combat**, **Damage** and **Big rolls**, which wins over it. See [Roll filters](Roll-Filters).

### Your pet

Button: **Your pet** (also the **My pet** button in the theme browser). Pick your pet (**None**, **Mimic**, **Slime** or **Dragonling**) and its colour. Your pet is saved with your user, so it follows you to any device and comes along whatever dice you roll. The window also holds every per-device pet setting, listed under the Pets heading below. See [Pets](Pets).

### Roll areas

Button: **Edit roll areas**. Choose where dice land: a default area, one for each player and an optional GM private corner. Only the GM can change them; players see a preview of their own area. See [Roll areas](Roll-Areas).

### Dice benchmark

Button: **Run the dice benchmark**. Throws a few test rolls on your screen only and shows how smoothly they run. Nothing is posted to chat or sent anywhere; **Copy summary** copies the results so you can paste them into a bug report. See [Troubleshooting](Troubleshooting).

## General

| Setting | Applies to | Default | What it does |
| --- | --- | --- | --- |
| **Enable 3D dice** | Per device | On | Throws 3D dice for chat rolls on this computer. Off: no dice for you, rolls post straight to chat. |
| **Dice size** | Per device | 1 | How big the dice are on your screen, from 0.5 to 3. |
| **Dice above windows** | Per device | Never (under windows) | Draws the dice over open windows and character sheets. **My rolls** lifts them only while one of your own rolls is on screen; **All rolls** lifts every roll. |
| **Time before hiding (ms)** | Per device | 2000 | How long the dice stay on the table after landing before they fade out, in milliseconds. |
| **Grab and toss landed dice** | Per device | On | Pick up a landed die with the mouse and fling it. Only on your screen and just for fun: the result never changes. |
| **Show extra dice** | Per device | On | Also throws dice whose results do not count, such as the dropped die of an advantage roll or rerolled dice. |
| **Rolls from physical dice** | Per device | Animate and mark the card | For rolls made with physical dice (Pixels, another electronic dice module, or typed in by hand): **Animate** them like any roll, **Animate and mark the card**, or **Mark the card, no 3D dice**. A roll that mixes physical and virtual dice is always animated. See [Physical dice](Physical-Dice). |
| **Dice look button on actor sheets** | Per device | On | Adds a **Dice look** button to the sheets of actors you own; it opens the theme browser for that actor. |
| **Maximum dice per message** | World (GM) | 20 | Dice beyond this number in one message are not thrown (1 to 100). |
| **Show ghost dice for hidden rolls** | World (GM) | Off | Players see neutral, blank dice when a whispered roll or their own blind roll is hidden from them. This shows that a hidden roll happened, never its result. |
| **Themed ghost dice** | World (GM) | Off | Ghost dice wear the roller's own dice look instead of neutral grey. Their numbers stay blank, and the look never follows the actor or the damage type, but it does show who rolled. Needs **Show ghost dice for hidden rolls**. Dice thrown by hand keep the grey ghosts. |
| **Show chat messages immediately** | World (GM) | Off | Roll messages appear in chat at once instead of waiting for the dice to land. The dice still animate. |
| **Hide initiative until the dice land** | World (GM) | On | In the combat tracker, a rolled initiative stays hidden until its dice have landed. |
| **Lock player looks** | World (GM) | Off | Players' dice always use the world default theme, whatever they chose. Needs a world default theme (set in the theme browser). GMs are not affected, and a roll or damage type that names its own colours or theme still does. |
| **Dice in player colours** | World (GM) | Off | Every player's dice take their Foundry player colour as the main colour, whatever theme they use; the rest of the look stays. A roll or damage type that names its own colours or theme keeps them. Added in 1.5.15. |
| **Import Dice So Nice settings** | World (GM) | On | On first load, copies each user's Dice So Nice dice colours and the world's Dice So Nice settings into Dicer. Choices already made in Dicer are kept. |

## Graphics

| Setting | Applies to | Default | What it does |
| --- | --- | --- | --- |
| **Graphics quality** | Per device | Auto | **Auto**, **Low**, **Medium**, **High** or **Ultra**. Auto measures your graphics card once and picks a tier. Lower is faster. On Auto it also adjusts while you roll: if rolls stutter it lowers the tier, and if they run with plenty to spare it raises it one step, and remembers it. Choosing a quality here keeps your choice. |
| **Maximum graphics quality** | World (GM) | Ultra | The highest quality tier any player in the world can use (**Low** to **Ultra**). |
| **Pixel ratio cap** | Per device | 1.5 | Upper limit on how sharp the dice are drawn (1, 1.5 or 2). Lower is faster. Needs a reload. |
| **Dice interiors** | Per device | On | Draws the liquid, glitter, swirl and nebula insides of resin dice. Off is faster. |
| **Living insides** | Per device | On | The insides of resin dice move as the die tumbles, settling about 10 seconds after it lands. Off keeps them still. |
| **Engraved numbers** | Per device | On | Shades the numbers as if engraved into the die. Off draws them flat. |
| **Dice shadows** | Per device | On | A soft shadow under each die. |
| **Dice glow** | Per device | On | Lets glowing looks give off light. |
| **Picture and symbol faces** | Per device | On | Draws the pictures and symbols that dice sets from other modules put on their faces. Off shows plain numbers. |
| **3D model dice** | Per device | On | Shows the 3D dice models that dice sets from other modules provide. Off shows Dicer's own dice instead. |

## Sound

| Setting | Applies to | Default | What it does |
| --- | --- | --- | --- |
| **Dice sounds** | Per device | On | Impact sounds as the dice hit the table, the walls and each other. |
| **Dice sound volume** | Per device | 0.6 | How loud the impact sounds are (0 to 1). |
| **Theme and effect sounds** | Per device | On | The sounds themes and triggers add to results (the zap, chime, fanfare and so on). Dice impacts and pet sounds have their own settings. |
| **Effects volume** | Per device | 0.8 | How loud the sounds of effects and results are (0 to 1). |
| **Quieter when the window is unfocused** | Per device | On | Lowers the dice sounds while this browser tab or window is not focused. |
| **Table surface** | World (GM) | Felt | What the dice land on, for everyone: **Felt**, **Wood**, **Stone** or **Metal**. |
| **My table surface** | Per device | Same as the world | Hear a different surface than the world's. |
| **Silence Foundry's dice sound** | World (GM) | On | Mutes Foundry's own dice clatter on roll cards, since Dicer's dice make their own sounds. Turn off only if you want both. |

See [Sounds](Sounds).

## Effects

| Setting | Applies to | Default | What it does |
| --- | --- | --- | --- |
| **Special effects** | Per device | On | Plays effects and result sounds when a die shows a triggering result, such as a natural 20. Effects never play for rolls you cannot see. |
| **Show other players' effects** | Per device | On | Also plays the effects of other players' rolls. Off: only your own. |
| **Slow motion** | Per device | On | Slows the landing down on your screen when a die celebrates or fumbles. Other players' timing is not affected. |
| **Screen shake** | Per device | On | Lets effects shake the dice briefly (only the dice, never the map). Off automatically when your system asks for reduced motion. |
| **Impact effects** | Per device | On | Small dust and sparks where dice hit the table. |
| **Use JB2A animations** | Per device | On | Plays JB2A's animated effects instead of the built-in ones, when the JB2A module is installed and active. Does nothing without JB2A. |
| **Effects flare insides** | Per device | On | Crit and fumble effects reach into a resin die's inside (liquid boils, fire roars, storms strike). Needs **Living insides** on. |
| **Elemental trails** | Per device | On | Dice with an elemental inside, or rolled for an elemental damage type, leave a trail of that element as they fly. |
| **Elemental critical bursts** | Per device | On | A natural 20 on an elemental d20 ends in a burst of that element. |
| **Trigger macros** | World (GM) | On | Lets trigger rules run a macro when they fire. The macro runs once, on the roller's computer. |

See [Effects and triggers](Effects-and-Triggers).

## Damage dice

| Setting | Applies to | Default | What it does |
| --- | --- | --- | --- |
| **Damage dice themes** | Per device | On | Gives damage dice a look, impact sound and landing effect by damage type (fire, cold, acid and so on). Off shows your own dice. |
| **Damage dice over your dice set** | Per device | On | When your dice are a module dice set (3D models or picture faces), damage dice set it aside and show their damage look. Off: damage dice keep the set's models and faces. |
| **Elemental damage dice** | World (GM) | On | Fire, cold and electricity damage dice get flame, frost and storm insides instead of resin ones. |

See [Damage dice](Damage-Dice).

## Pets (your own pet and its settings: Your pet, above)

In the settings list this group holds only the GM's switch. Each player's pet settings are in the **Your pet** window.

| Setting | Applies to | Default | What it does |
| --- | --- | --- | --- |
| **Allow dice pets** | World (GM) | On | Players' pets hop in to throw their dice and react to a natural 20 or 1. Off turns pets off for the whole table, and hides the **Your pet** and **My pet** buttons. |

In the **Your pet** window, under **Pet settings**:

| Setting | Applies to | Default | What it does |
| --- | --- | --- | --- |
| **Show dice pets** | Per device | On | See your own and other players' pets when they roll. |
| **Pet size** | Per device | 1 | How big pets are on your screen (0.5 to 3), separate from the dice size. |
| **Where pets rest** | Per device | Near the dice | Where pets wait after a roll: **Near the dice**, or **Where you put them** (drag a resting pet anywhere and drop it; needs **Click to pet**). Applies to every pet on your screen. |
| **How long pets stay** | Per device | 1 minute | How long a pet stays after its owner's last roll: **Leave after the roll**, **30 seconds**, **1 minute**, **2 minutes** or **Always**. |
| **Dice can splat pets** | Per device | On | A d20 (a check or attack, never a damage die) that hits a pet hard enough splats it until its owner rolls again. Other dice only knock it about. |
| **Click to pet** | Per device | On | Click a pet to pet it, or drag it to where pets should rest. Off: clicks always go to Foundry. |
| **Pet reactions to elemental dice** | Per device | On | Resting pets react to elemental dice that land next to them (fanning away smoke, shivering, bristling, jumping). |
| **Pet moods** | Per device | On | Pets look proud after a run of good d20s and sulk after bad ones. |
| **Pets cheer for others** | Per device | On | Your pets cheer when other players roll a natural 20. |
| **Pet accessories** | Per device | On | Show the things add-on modules put on pets, a seasonal hat for example. |
| **Pet sounds** | Per device | On | Your pets' chirps, purrs and other noises. |

See [Pets](Pets).

## Rolling by hand

| Setting | Applies to | Default | What it does |
| --- | --- | --- | --- |
| **Who may roll by hand** | World (GM) | Everyone | **Everyone**, **Trusted players and GMs**, **GMs only** or **Nobody**. Everyone else's dice roll automatically. |
| **Require rolling by hand** | World (GM) | Off | Players allowed to roll by hand always do, whatever they chose under Roll filters. A kind of roll the world default there sets to **Off** is exempt. |
| **Hand roll time limit (seconds)** | World (GM) | 60 | How long a player has to throw (10 to 300). After that the dice roll automatically. |
| **Replay hand throws** | Per device | On | Shows other players' hand throws exactly as they threw them. Off shows a normal throw of the same result. |
| **Throw follow-up rolls automatically** | Per device | On | A roll that starts within 3 seconds of your hand throw landing (a flat check, an automatic damage roll) is thrown for you, with no second throw screen. |
| **Share hand throws live** | World (GM) | On | Other players see a hand throw almost as it is thrown, instead of after the thrower's dice land. |

See [Rolling by hand](Rolling-by-Hand).

## Roll areas

| Setting | Applies to | Default | What it does |
| --- | --- | --- | --- |
| **Per-player roll areas** | World (GM) | On | Throws each player's dice in the area the GM gave them, on every screen. Off throws everyone's dice in the default area. |
| **Roll area size** | Per device | 1 | Makes every roll area bigger or smaller on your screen only, around its centre (0.5 to 1.5). |
| **GM private corner** | World (GM) | Off | On the GM's screen, throws rolls only GMs can see (blind rolls, GM-only whispers) in their own corner. Players' screens are never affected. |

See [Roll areas](Roll-Areas).

## Chat and dice trays

| Setting | Applies to | Default | What it does |
| --- | --- | --- | --- |
| **Show icons on chat cards** | Per device | On | The small icons Dicer adds to a roll's chat card header (thrown by hand, decided by the dice, rolled on physical dice). Turn off if they crowd your chat theme (Doraku UI, for one). Since 1.5.8. |
| **Chat dice tray** | Per device | On | A row of dice under the chat box: click a die to add it, right-click to remove it, hold for more, then **Roll**. Hidden while another module's dice tray is on (Dice Tray, or PF2e HUD's dice panel); each player is asked once which tray to keep. See [Chat dice tray](Chat-Dice-Tray). |
| **Dice tray** | Per device | On | A **Dice tray** button in the token controls for free rolls by hand. It only shows if you may roll by hand. |

The chat dice tray's own choices (which dice show, the helper buttons, the modifier) are set with its gear button and saved per player. See [Chat dice tray](Chat-Dice-Tray).

## Typed-in dice

| Setting | Applies to | Default | What it does |
| --- | --- | --- | --- |
| **Dice mode switch in chat** | World (GM) | Off | A button in the chat dice bar (beside its eraser), or right after the chat's message modes when the dice bar is not shown. Each player (each browser, at a shared screen) clicks it to step through rolled for you (white dice), typed in from their real dice (red keyboard) and thrown by hand (orange hand, for players allowed to roll by hand). Called **Typed-in dice button in chat** before 1.5.20. Shown even while rolling by hand is required: typed-in dice stay typed in. |
| **Type in my dice results** | Per device | Off | This browser asks for the results of your real dice instead of rolling them; the typed-in dice button switches the same thing. Turning it off puts back what it switched, and never undoes dice set to manual in Foundry's Configure Dice. A GM can lock it for players with Big Bad Module Manager. Needs Foundry's **Make Manual Rolls** permission (Trusted Player and up by default). |
| **Big dice when typing in results** | Per player | On | Foundry's window for typing in results draws each die as a big faceted die in your dice theme's colours, with the number on its front face. |

See [Physical dice](Physical-Dice).
