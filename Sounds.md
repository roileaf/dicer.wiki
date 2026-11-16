# Sounds

Dicer's dice click and clatter as they hit the table, the walls and each other, and a natural 20 or a natural 1 can add a sound of its own. This page explains where each sound comes from (the dice, themes and trigger rules, and the pets) and the settings that control them, so you can make your table as loud or as quiet as you like.

## Dice impact sounds

Every bump of a die makes a sound. Dicer uses real recordings of dice hitting a table: a loud impact picks a heavy hit, a soft settling tap a light one, and very gentle taps are silent. The sound then depends on two things:

- **The die's material.** Each theme has an **Impact sound**: plastic, metal, wood, glass or stone. Metal sounds brighter, wood duller. If a theme does not pick one, Dicer goes by the dice body: metal is metal, marble and gemstone are stone, clear resin and iridescent are glass, wood is wood, and opaque and pearl are plastic. You choose a theme's impact sound in the dice editor's **Sound and celebrations** section (see [Dice editor](Dice-Editor)).
- **The table surface.** **Table surface** (world, GM) sets what the dice land on for everyone: **Felt** (the default), **Wood**, **Stone** or **Metal**. Felt uses its own recordings of dice on a felt table. Each player can hear a different surface with **My table surface** (**Same as the world** by default).

Damage dice with a damage theme use that theme's impact sound, and the GM can give each damage type its own landing sound in the damage type map. See [Damage dice](Damage-Dice).

Impact sounds play for every die you can see, ghost dice included, because they say nothing about the result.

If the recordings cannot be loaded, Dicer falls back to sounds it makes itself.

## Theme and effect sounds

These are the sounds that go with a result rather than with a bump:

- the default **Natural 20** rule plays a fanfare, and the default **Natural 1** rule a fizzle;
- a theme's natural 20 and natural 1 celebrations can each have a sound, built-in or any audio file on the server;
- trigger rules can play a sound, built-in or a file of your own.

The built-in sounds are **Chime**, **Fanfare**, **Sparkle**, **Fizzle**, **Thud**, **Whoosh**, **Crackle**, **Zap** and **Boom**. See [Effects and triggers](Effects-and-Triggers) for setting them up.

Like effects, these sounds never play for someone who cannot see the roll's result, and they follow **Special effects** and **Show other players' effects**.

To keep the dice clatter but drop these sounds, turn off **Theme and effect sounds**. Dice impacts and pet sounds are not affected.

## Pet sounds

Dice pets have little voices of their own:

- a happy chirp on a natural 20 and a sad whimper on a natural 1;
- a "splat" when a die knocks a pet flat;
- a purr when you pet one, and a "hmph" when it huffs;
- a voice for every damage type when an elemental die sets a pet off: a cough for fire and lava, chattering teeth for cold, a buzzing squeak for electricity, a fizz for acid, a queasy "bleh" for poison, a spooked "ooo" for void, a happy coo when healed, ringing ears for sonic, an "oof" for force, a warble for mental, a ghostly "wooo" for spirit, an "ow-ow" for bleed, a "whoa!" for slashing, a "yip!" for piercing and a "bonk" for bludgeoning;
- a happy chirp when pets cheer for someone else's natural 20.

Turn them off with **Pet sounds** in the **Your pet** window. It mutes every pet on your screen, not just yours. See [Pets](Pets).

## Foundry's own dice sound

Foundry plays its own dice clatter when a roll card is posted. With Dicer's dice making their own sounds that is a second clatter, so Dicer removes it from rolls it animates. A sound a system or module chose for a message is kept. The GM can bring Foundry's sound back by turning off **Silence Foundry's dice sound**.

## Settings

All in **Configure Settings → Dicer**, under Sound, except **Pet sounds**.

| Setting | Who | What it does |
| --- | --- | --- |
| **Dice sounds** | Each player | Plays impact sounds. Turning it off silences Dicer completely on your screen: impacts, theme and effect sounds, and pet sounds. |
| **Dice sound volume** | Each player | How loud the impacts are. It also scales every other Dicer sound. |
| **Theme and effect sounds** | Each player | Plays the result sounds of themes and trigger rules. |
| **Effects volume** | Each player | How loud result sounds and pet sounds are, on top of the dice sound volume. |
| **Quieter when the window is unfocused** | Each player | Lowers Dicer's sounds while the browser tab or window is not focused. |
| **Table surface** | World (GM) | What the dice land on for everyone. |
| **My table surface** | Each player | Hear a different surface than the world's. |
| **Silence Foundry's dice sound** | World (GM) | Removes Foundry's own dice clatter from rolls Dicer animates. On by default. |
| **Pet sounds** | Each player | In the **Your pet** window: the pets' voices. |

## Good to know

- Browsers keep audio locked until your first click in the Foundry window. After that, sounds play normally.
- Dicer sets up audio only when a sound is due, and switches it off again after 30 seconds of quiet.
- A sound file that cannot be loaded is skipped, with a warning in the browser console.
