# Themes

A theme is a complete look for your dice: how each die type looks, the sound the dice make when they hit the table, and optionally a celebration for a natural 20 or a natural 1. You pick and manage themes in the **theme browser**. From there you can roll with a theme yourself, use different themes for different die types, kinds of roll, characters or damage types, make your own, share them as files, and (as a GM) give them to the whole table.

## Open the theme browser

- **Configure Settings → Dicer → Browse dice themes**.
- Or the **Dice look** button in the header of a character sheet you own. It opens the browser with that character already chosen (see [One theme per character](#use-a-theme-for-one-character)). A GM can hide this button with **Dice look button on actor sheets**.

<!-- screenshot: the theme browser with the gallery on the left and the detail panel on the right -->

The window shows every theme as a picture of a die. Click one to see it in the detail panel on the right, where a d20 in that theme turns live.

Along the top, **Show** filters the gallery: **All**, **Built-in**, **World** (themes your GM published), **Mine** (your own) and, when another module has added dice sets, **Module dice** (see [Module dice sets](Module-Dice-Sets)). Each button shows how many themes it holds.

Small marks on the cards tell you what is in use: a star for **Your default**, and a link icon with a number for each other place the theme is used (hover it to see where).

## Built-in themes

Dicer comes with 22 themes. Those with a celebration play it on a natural 20 (Obsidian on a natural 1).

| Theme | Notes |
| --- | --- |
| Sapphire Nebula | Dicer's default: blue resin with a nebula inside |
| Ruby Classic | Plain red dice with white numbers |
| Abyss | Deep blue resin with a liquid core |
| Starlit Glitter | Purple resin full of glitter; sparkles on a 20 |
| Galaxy Nebula | Dark resin with a purple and cyan nebula; a glow pulse on a 20 |
| Sharp Crystal | Clear blue crystal with sharp edges |
| Dwarven Brass | Antique brass metal |
| Brushed Silver | Brushed silver metal |
| Polished Gold | Polished gold metal; a light burst and fanfare on a 20 |
| White Marble | White marble with gold numbers |
| Jade Marble | Green marble with gold numbers |
| Moon Pearl | Pale pearl |
| Ember Core | Dark resin with a glowing orange core; embers on a 20 |
| Frost Crystal | Icy resin with white glitter; frost on a 20 |
| Void Star | Black resin with a floating star; a shockwave on a 20 |
| Smoke Swirl | Grey resin with a swirl of smoke; smoke on a 20 |
| Dragon Hoard | Amber resin full of gold glitter, with a gold metal d20; embers on a 20 |
| Stormcaller | Midnight resin with a storm-blue nebula; lightning on a 20 |
| Blood Moon | Dark red resin with a blood-red liquid core; red smoke on a 20 |
| Celestial | Pearl dice with a glitter d20; sparkles on a 20 |
| Obsidian | Glossy black, sharp-edged; shatters on a natural 1 |
| Verdant | Jade marble with a wooden impact sound |

Built-in themes cannot be edited or deleted, but you can duplicate any of them and change the copy.

## Try a theme with Throw

**Throw** rolls one of each die in the selected theme onto the table. Only you see it, so you can try themes in the middle of a session without bothering anyone. The appearance editor has the same button for the look you are working on.

## Use a theme as your dice

Select a theme and press **Use as my default**. That theme is now your dice, and other players see your rolls in it too.

The detail panel then shows **Your default** with a star. To go back to having no choice of your own, pick **My default** in **Use this theme for** and press **Clear**: your dice then follow the world default (if your GM set one) or Dicer's default.

Players who cannot see a roll's result (a blind roll, a whisper, a ghost die) see a neutral die, not your theme. The GM can change that with **Themed ghost dice** (see [Settings](Settings)): ghost dice then wear your own default look, numbers blank. They never show a character's theme or a damage theme, so the look says who rolled and nothing about the roll.

## Use a theme for one die type, kind of roll, character or damage type

Below **Use as my default**, the **Use this theme for** list picks where else the selected theme should be used. Choose a place and press **Apply**. **Clear** stops using any theme in the chosen place.

The list has these groups:

- **Default**: **My default**, the same as **Use as my default**.
- **Die type**: d4, d6, d8, d10, d12, d20 or d100. Your d20s can be gold while the rest stay blue, for example.
- **Roll type**: **Attack rolls**, **Damage rolls**, **Saving throws**, **Skill checks**, **Initiative** and **Other checks**. Dicer reads the kind of roll from the game system. Pathfinder 2e and D&D 5e mark their rolls this way; in other systems a roll type choice may never come up.
- **My characters**: every actor you own (see below).
- **Damage type (mine)**: a theme for one damage type, on your screen. See [Damage dice](Damage-Dice).
- **Damage type (world)** (GM only): the world's theme for one damage type, for everyone. See [Damage dice](Damage-Dice).

Under **Used for**, the detail panel lists every place the selected theme is used. The small x on each entry stops using it there.

### Which choice wins

When a die is rolled, Dicer goes from the most specific choice to the least specific:

1. A look the system or a module asks for on that roll (an explicit colorset).
2. The damage dice look, for a die with a damage type (when **Damage dice themes** is on).
3. The character's theme, when the roll names the character it came from and that character has one.
4. Your **Roll type** choice, then your **Die type** choice, then **My default**.
5. The world default theme, then Dicer's default (Sapphire Nebula).

### Use a theme for one character

Pick the character under **My characters** and press **Apply**. Rolls made from that character use the theme, whoever rolls them (as long as the system tells Dicer which character rolled, the way Dice So Nice expects). The quickest way there is the **Dice look** button on the character's sheet, which opens the browser with the character already picked and its current theme selected. You can only do this for actors you own.

## Make your own theme

- **New theme** (top of the browser) opens the [Dice editor](Dice-Editor) on a fresh look.
- **Duplicate** opens the editor on a copy of the selected theme (any theme, built-in included). The copy becomes one of **My themes** when you save it.
- **Edit** opens one of your own themes in the editor. A GM can also edit world themes.
- **Delete** removes one of your own themes (a GM can also delete world themes). It asks first, and cannot be undone.

You can also open the editor directly from **Configure Settings → Dicer → Design your dice**.

## Import and export themes

Themes travel as `.json` files, so you can share them or keep a backup.

- **Export** (detail panel) saves the selected theme to a file.
- **Export my themes** (top of the browser) saves all of **My themes** in one file.
- **Import** (top of the browser) reads a theme file into **My themes**. A notification says how many themes came in, and warns about anything it could not read.

Face images, body images and font files are stored as paths, so they only show for others if everyone can load those files (see [Dice editor](Dice-Editor#face-images)).

## For GMs: world themes

### Publish a theme to the world

Select a theme you made (or a built-in one) and press **Publish**. A copy goes into the world, where every player sees it under **World** and can use it. The [Dice editor](Dice-Editor) also has **Save as world theme**, which saves straight into the world.

### Give every player a theme

**Push to players...** makes the selected theme every player's default. It asks first, and offers **Replace everything: also clear their per-die-type and per-roll-type choices**. Without that box ticked, players keep their die type and roll type choices; only their default changes. Players can still pick another theme afterwards.

Only built-in and world themes can be pushed, because players cannot see your own themes. Publish one first if you want to push it.

### The world default and the lock

The world default theme is what players' dice use when they have not chosen a theme of their own. To set it, select a built-in or world theme and press **Use as world default** (GMs only; a theme of your own is not offered, since players don't have it). The detail panel then shows **World default**, with a **Stop** button that clears it.

**Lock player looks** (in **Configure Settings → Dicer**) makes players' dice always use the world default, whatever they chose. It needs a world default theme, does not affect GMs, and a roll or damage type that names its own colorset or theme still gets it. While the lock is on, players see **Your GM has set everyone's dice.** in the browser and cannot change their choices.

**Dice in player colours** (also in **Configure Settings → Dicer**) gives every player's dice their Foundry player colour as the main colour, on top of whatever theme they wear, so each player's dice are easy to tell apart. A roll or damage type that names its own colours or theme keeps them.

Deleting the world theme that is the world default also clears the world default, so players go back to their own dice.

## Themes from other modules

A module can bring its own themes and give actors default dice (a necromancer and their thralls, for example). Its themes show among all themes, tagged with the module's name. You cannot change them, but you can duplicate one into **My themes**, and the GM can make one the world default. A default a module gives an actor is never saved to the actor: any choice a player or the GM makes for that actor wins. Module authors: see [API](API#themes-from-your-module).

## Module dice

Dice sets that other modules add through the Dice So Nice API (The Rollsmith's sets, adventure module dice and others) appear under the **Module dice** filter. They are not themes and are not part of **All**. You can roll with one or import it as a theme you can edit: see [Module dice sets](Module-Dice-Sets).

## Related pages

- [Dice editor](Dice-Editor): design a theme's look, sound and celebrations.
- [Damage dice](Damage-Dice): looks per damage type.
- [Module dice sets](Module-Dice-Sets): dice sets from other modules.
- [Sounds](Sounds) and [Effects and triggers](Effects-and-Triggers).
- [Pets](Pets): the browser's **My pet** button opens **Your pet**.
