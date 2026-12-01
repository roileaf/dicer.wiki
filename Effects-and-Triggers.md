# Effects and Triggers

Dicer can play an effect and a sound when a die shows a certain result: a burst of light and a fanfare on a natural 20, a puff of smoke on a natural 1, or anything else you set up. This page covers the built-in effects, the natural 20 and natural 1 celebrations, the elemental trails and critical bursts, and the **Trigger rules** window where you decide which results set off which effects, sounds and macros. Effects never play for a roll you are not allowed to see.

## What plays out of the box

With nothing changed, Dicer has two world rules:

- **Natural 20** (a d20 showing 20): the **Celebrate** effect and the **Fanfare** sound.
- **Natural 1** (a d20 showing 1): the **Fumble** effect and the **Fizzle** sound.

On top of that, dice with an element leave a trail as they fly, and an elemental d20 that lands a natural 20 ends in a burst of its element (see below). Damage dice can also play a landing effect from their damage theme; see [Damage dice](Damage-Dice).

## The built-in effects

These are the effects you can pick in a trigger rule or a theme's celebration. The name in brackets is the effect's id, which other modules and the [API](API) use.

| Effect | What it looks like |
| --- | --- |
| Celebrate (`celebrate`) | The full natural 20 show: a light burst, the number flaring, a glow on the floor, a shockwave, sparks and glitter, and a small shake. |
| Fumble (`fumble`) | The natural 1 moment: smoke, the die darkening, a crack in the floor, a fizzle and a small shake. |
| Light burst (`light-burst`) | A flash of light around the die. |
| Shockwave (`shockwave`) | A ring spreading out across the table. |
| Sparkles (`sparkles`) | Twinkling sparkles around the die. |
| Embers (`embers`) | Glowing embers rising off the die. |
| Frost (`frost`) | Frost spreading around the die. |
| Lightning (`lightning`) | A lightning strike on the die. |
| Smoke (`smoke`) | A plume of smoke. |
| Shatter (`shatter`) | Shards breaking away. |
| Shake (`shake`) | The die shakes. |
| Glow pulse (`glow-pulse`) | The die glows and fades. |
| Color shift (`color-shift`) | The die's colour shifts for a moment. |
| Number flare (`number-flare`) | The rolled number flares up. |
| Burst (`burst-<element>`) | An elemental burst, one for each element: `burst-fire`, `burst-frost` and so on (see below). |

Each effect has a colour, an intensity and a duration you can change in a rule. If another module adds Dice So Nice special effects, they appear in the effect list too, marked "(DSN)".

<!-- screenshot: a natural 20 celebration on a d20 -->

### JB2A animations

When the JB2A module (the free `JB2A_DnD5e` or the Patreon `jb2a_patreon`) is installed and active, Dicer plays JB2A's animations at the dice instead of its own for celebrate, fumble, sparkles, embers, frost, lightning, smoke, shatter, shockwave and light burst. Dicer ships no JB2A files; it uses the ones you have installed, and an animation that cannot be loaded falls back to the built-in effect. Turn this off with **Use JB2A animations**.

## Natural 20 and natural 1 celebrations

A theme can bring its own celebration for a natural 20 and a natural 1: an effect and a sound for each. You set them in the dice editor's **Sound and celebrations** section (see [Dice editor](Dice-Editor)).

- **Your own sound**: each celebration can use one of the built-in sounds or any audio file on the Foundry server (**Use a sound file**).
- **A JB2A animation of your choice**: with JB2A active, the film button lets you pick any JB2A animation (a `.webm` file) to play instead of the chosen effect. It plays only while **Use JB2A animations** is on; otherwise, or if the file cannot load, the chosen effect plays (a light burst if none is chosen).
- **The Sequencer browser**: with the Sequencer module active, that button opens **Pick a JB2A animation**, a browser with JB2A categories down the side, a search box, colour swatches and a tile per animation that plays when you hover over it. Without Sequencer you get Foundry's file browser. Dicer stores only the file path, so playback does not need Sequencer.
- **Try it**: the play buttons throw a test die with your unsaved choices. Only you see it.

A theme's celebration replaces the world rule of the same kind (**Natural 20** or **Natural 1**) for that roller's dice only.

## Elemental trails

A die with an element leaves a trail of it while it flies, and the trail fades quickly once the die settles so the number stays readable.

A die gets its element from its inside first (a fire, lava, frost or storm inside), and otherwise from its damage type. Untyped damage, and dice with neither an elemental inside nor a damage type, leave no trail. Since 1.5.2 a look from a module can also name its own trail and its colours, or have none; that wins over both (see [API](API#themes-from-your-module)). Since 1.5.8 you can set it for your own themes too, with **Trail** in the dice editor (see [Dice editor](Dice-Editor#glow-light-and-trail)).

| Element | Trail | Damage types |
| --- | --- | --- |
| Fire | Flames and embers | fire |
| Lava | Molten drips | (lava inside only) |
| Frost | Mist and ice glints | cold |
| Storm | Crackling sparks | electricity, lightning |
| Acid | Green drips | acid |
| Void | Dark smoke | void, necrotic |
| Vitality | Golden motes | vitality, radiant, healing |
| Poison | A green haze | poison |
| Sonic | Sound rings | sonic, thunder |
| Force | Violet shards | force |
| Mental | Pink swirls | mental, psychic |
| Spirit | Cyan wisps | spirit |
| Bleed | Falling blood | bleed |
| Slashing | Silver arcs | slashing |
| Piercing | White needles | piercing |
| Bludgeoning | Dust | bludgeoning |

D&D 5e names map onto the Pathfinder ones: thunder is sonic, psychic is mental, radiant and healing are vitality, necrotic is void, and lightning is storm.

Turn trails off with **Elemental trails**. The lowest graphics quality turns them off as well.

## Elemental critical bursts

A d20 with an element that lands a natural 20 ends in a burst of that element: a fire explosion, an ice bloom, forked lightning, a molten splash, and one for every other element in the table above. It works on any roll: attacks, saves, checks and damage.

- At most three bursts play at once.
- The bursts are also ordinary effects, listed as `burst-fire`, `burst-frost` and so on in the trigger rules and the celebration effect lists. A burst picked there plays its own element on any die.
- Turn the automatic bursts off with **Elemental critical bursts**. Bursts you picked in a rule or celebration still play.

## Trigger rules

Open **Configure Settings → Dicer → Edit trigger rules**. The **Dicer trigger rules** window has two tabs:

- **World**: rules for every player's rolls. Only a GM can edit them; players can look at them and preview them. Rules that come from other modules are listed here too: they can be switched on or off, but not edited.
- **Mine**: your own rules. They apply to your rolls, after the world rules.

The roller's rules decide what plays: when you roll, the world rules, your own rules and your theme's celebrations all apply to your dice, and everyone who sees your roll sees the same effects (unless they turned other players' effects off, see below).

<!-- screenshot: the trigger rules window with a rule open -->

### Making a rule

Click **Add rule** (or **Duplicate** an existing one). Each rule has a **Name**, an **Enabled** switch, and two parts.

**When** (what the rule matches):

- **Die**: **Any die**, a die type (d2, d3, d4, d6, d8, d10, d12, d20, d100), or a die type another module added.
- **Result**: **Any result**, **Exactly** a value, **Between** two values (**From**, **To**), **Maximum** (the die's highest face), or **Minimum (1)**. For dice whose faces carry labels, a **Face label** can be matched instead.
- **Outcome**: **Any outcome**, **Critical success**, **Success**, **Failure** or **Critical failure**, where the system reports one (Pathfinder 2e degrees of success, for example).
- **Only when (context)** (optional, all must match):
  - **Formula**: text the roll's formula must contain, or a regular expression written as `/pattern/flags`.
  - **Roll type**: the kind of roll, as the system names it. In Pathfinder 2e: `attack`, `damage`, `save`, `skill`, `perception`, `initiative` or `flat`. In D&D 5e, the system's own roll type.
  - **Damage type**: for example `fire`.
  - **Actor id** and **User id**: only rolls of that actor or that user.

**Then** (what happens; a rule needs at least one of these):

- **Effect**: one of the effects above, with its **Colour**, **Intensity** and **Duration (ms)**. The play button next to it (**Preview this effect**) shows just the effect on a test die.
- **Sound**: **No sound**, a **Built-in** sound (Chime, Fanfare, Sparkle, Fizzle, Thud, Whoosh, Crackle, Zap or Boom), or a **Sound file** from the server with its own **Volume**.
- **Macro**: drop a macro onto the field, or paste its UUID.

**Preview** throws a test die that matches the rule, with its effect and sound. Only you see it.

Use **Move up** and **Move down** to reorder the list. **Reset to defaults** (World tab) puts back the two default rules and keeps the module rules; nothing is saved until you press **Save**. A rule that cannot be saved is marked with an error, and nothing is saved until it is fixed.

### Macros

A rule's macro runs once, on the roller's own computer, when the matching die lands. Because it waits for the animation, it does not run when the roller has 3D dice turned off, when their browser tab is hidden, or for dice beyond **Maximum dice per message** (those are not thrown).

The GM can stop all trigger macros with **Trigger macros** (a world setting).

## Show other players' effects

Each player chooses whether to see other people's effects. Turn off **Show other players' effects** and you only see the effects of your own rolls; other players' dice still roll, and their trails and bursts are hidden too. **Special effects** turns all effects and result sounds off on your screen.

## Hidden rolls never leak

Effects and their sounds never play for someone who cannot see the roll's result. A blind or whispered roll gives other players nothing: no celebration, no fumble, no elemental trail and no burst. Players who see ghost dice for a hidden roll (when the GM turns on **Show ghost dice for hidden rolls**) see plain dice with no element. Impact sounds still play, because they say nothing about the result.

## Reduced motion

When your operating system asks for reduced motion, Dicer calms its effects on your screen:

- **Screen shake** is off.
- Effects move more slowly and nothing flashes or flickers.
- An elemental burst is a single soft swell of colour.
- The small dust and sparks of **Impact effects** are off.

## Related settings

All in **Configure Settings → Dicer**, under Effects. Each is per player unless marked.

- **Special effects**: play effects and result sounds at all.
- **Show other players' effects**: see effects from other players' rolls.
- **Slow motion**: slow the landing down on your screen when a die celebrates or fumbles. Other players' timing is never affected.
- **Screen shake**: let effects shake the dice briefly (only the dice move, never the map).
- **Impact effects**: small dust and sparks where dice hit the table.
- **Use JB2A animations**: use JB2A's animations when JB2A is active.
- **Effects flare insides**: crit and fumble effects reach into a resin die's inside (needs **Living insides** on).
- **Elemental trails** and **Elemental critical bursts**: see above.
- **Trigger macros** (world, GM): let rules run macros.

Sound volumes for effects are on the [Sounds](Sounds) page. Every setting is listed in [Settings](Settings).
