# Damage dice

Damage dice can take on the look of their damage type: fire dice glow with a burning core, cold dice are icy, acid dice are green, and so on. Each damage look also brings an impact sound and, for most types, a small effect when the die lands. Dicer has built-in looks for the Pathfinder 2e and Starfinder 2e damage types and the D&D 5e ones, recognises damage types in any system that tags its dice, and lets the GM (and each player) change which look a damage type gets.

Damage dice also leave elemental trails as they fly and burst on a critical: those are covered in [Effects and triggers](Effects-and-Triggers).

## Turn damage looks on or off

**Damage dice themes** (**Configure Settings → Dicer**, under **Damage dice**) is on by default. It is a per-player setting: turn it off and every damage die shows your own dice again. It does not depend on the **Special effects** setting.

## The built-in damage looks

| Damage look | Look | Lands with |
| --- | --- | --- |
| Fire | Dark resin with a burning orange core and an orange glow | Embers, with a crackle |
| Cold | Pale icy resin with white glitter | Frost |
| Electricity | Midnight resin with a blue-violet storm and a blue glow | Lightning, with a zap |
| Acid | Green resin with a bright green liquid core | Green smoke |
| Poison | Solid dark green | Sickly green smoke |
| Sonic | Pale gold pearl | A shockwave |
| Force | Violet resin with a purple swirl | A glow pulse |
| Vitality | White and gold pearl with a golden glow | A golden light burst |
| Void | Matte black with violet numbers and a violet glow | Dark smoke |
| Mental | Magenta resin with a pink nebula | A pink glow pulse |
| Spirit | Teal resin with a cyan swirl | A cyan glow pulse |
| Bleed | Dark red resin with a blood-red liquid core | Nothing |
| Physical | Antique grey metal | Nothing |

With **Elemental damage dice** on (a world setting, on by default), fire, cold and electricity dice get a real fire, frost and storm inside instead of the resin one. Turn it off for the plain resin look. A damage type the GM points at a colorset or a theme of their own keeps that look either way.

Each look also sets the impact sound of the die (glass for the resin looks, metal for physical, and so on). See [Sounds](Sounds).

## Which damage types get which look

| Damage type | Look |
| --- | --- |
| acid, cold, electricity, fire, force, mental, poison, sonic, spirit, vitality, void, bleed | The look of the same name |
| bludgeoning, piercing, slashing | Physical |
| lightning (5e) | Electricity |
| thunder (5e) | Sonic |
| radiant (5e) | Vitality |
| healing | Vitality |
| necrotic (5e) | Void |
| psychic (5e) | Mental |

Untyped damage has no damage look, so those dice show your own dice.

A module that sets its own damage type defaults through the Dice So Nice API takes precedence over this built-in table; the world map and your own override (below) take precedence over both.

## Change a damage type's look: the Damage type map

Open **Configure Settings → Dicer → Edit damage dice themes**. The **Dicer damage type map** window lists every damage type, with your system's types first (under the system's name) and **Other damage types** after them. A small swatch shows each type's current colour.

<!-- screenshot: the Dicer damage type map window -->

Each row has:

- **World choice** (only the GM can change it): the look everyone sees for that damage type. Choose **Default** (the built-in table above), any built-in damage look (**Theme: Fire** and so on) or a colorset.
- **My override**: your own choice for that damage type, which wins over the world choice on your screen. The same choices, plus **None (my own dice)** to switch the damage look off for that type.
- **Landing sound** (GM): replace the look's landing sound with any audio file on the server. The x goes back to **Built-in**.
- **Volume** (GM): the volume of that custom landing sound, from 0 to 1.
- **Preview**: throws a test die with that row's look, landing effect and sound. It needs the 3D dice running. Since 1.5.2 this also works for a module's theme, and your custom sound for the type replaces that theme's landing sound.

Press **Save** to keep your changes.

### Use one of your themes for a damage type

The damage type map offers the built-in damage looks and colorsets. To give a damage type one of the themes from the theme browser (a built-in theme, a world theme or one of your own), use the theme browser instead: select the theme, pick the damage type under **Damage type (mine)** in **Use this theme for**, and press **Apply**. A GM can pick under **Damage type (world)** to set the world choice. See [Themes](Themes).

A damage type that uses a theme gets the theme's look and impact sound, but not a landing effect.

## What beats what

On a damage die, the look is chosen in this order:

1. A colorset or look the system or a module names for that die explicitly.
2. The damage look of the die's damage type (your override, then the world choice, then a module's defaults, then the built-in table).
3. Your own dice (character theme, roll type, die type, default).

So a damage look beats your own dice, including a theme you set for **Damage rolls**: that one shows on damage dice with no damage type, or when **Damage dice themes** is off.

## Damage dice over your dice set

If your dice are a module dice set with 3D models or picture faces (The Rollsmith's sets and the like), the set's models would hide most of the damage colours. **Damage dice over your dice set** (on by default, per player) makes damage dice set the module set aside and roll in their damage look. Turn it off to keep the set's models and faces on damage dice too. See [Module dice sets](Module-Dice-Sets).

## How Dicer finds a die's damage type

Dicer looks at each die's place in the roll and takes the damage type from the nearest part of the roll that names one:

- **Pathfinder 2e and Starfinder 2e style damage**: each damage instance carries its type, and that decides (untyped instances take the type of the part around them, if any).
- **D&D 5e style damage**: the roll's own damage type option.
- **A flavor tag in any system**: a die written with a damage type in its flavor, like `2d6[fire]` or `1d8[slashing]`, gets that type. This works in any system, including in a roll typed into chat.

Dicer recognises the D&D 5e and Pathfinder 2e damage type names listed above, plus any type a module registered damage defaults for through the Dice So Nice API and any type already in the world map. A flavor word that is not a known type is ignored.

## Pets and damage types

Pets react to dice of each damage type in their own way. See [Pets](Pets).

## Related pages

- [Effects and triggers](Effects-and-Triggers): elemental trails and critical bursts, and trigger rules that match on damage type.
- [Themes](Themes) and [Dice editor](Dice-Editor).
- [Settings](Settings).
