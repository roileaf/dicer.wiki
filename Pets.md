# Pets

A dice pet is a small creature that hops in to throw your dice, cheers on a natural 20 and groans on a natural 1. Between rolls it rests on the table, where you can pet it, drag it to a spot you like, and watch it react when an elemental die lands next to it. Your pet is yours, not part of a dice theme, so it comes along whatever dice you roll. Pets are purely for fun: they never change a result or delay a roll.

## Pick your pet

Open the **Your pet** window: **Configure Settings → Dicer → Your pet**, or the **My pet** button in the theme browser.

- Choose a creature: **None**, **Mimic** (a treasure chest), **Slime**, **Dragonling**, **Owl**, **Frog**, **Ghost**, **Mushroom**, **Floating eye**, **Pebble golem**, **Cat**, **Fox**, **Paper lantern**, **Imp**, **Clockwork robot**, **Jester doll** and, since 1.4.15, **Raven**, **Jumping spider** and **Floating skull**. Each has its own model, voice and way of cheering and sulking.
- In a Starfinder 2e world there is one more, the **Drone** (since 1.4.15). It is not in the list in other game systems.
- Choose its **Colour** with the colour picker, or type a hex code such as `#c9a227`.

Until you choose, you get a creature picked from your user, in your player colour, so a new table is not all mimics; everyone sees the same one for you. Every change is saved at once. Below the choice, under **Pet settings**, are all your own pet settings (described on this page). **Pet view** sets how you see pets on the table: **Angled** (the default, showing their faces and bodies), **From above** like the dice, or **Facing you**.

If the GM has turned pets off, the window says "The GM has turned dice pets off in this world." If you have hidden pets on your screen, it tells you so.

<!-- screenshot: the Your pet window with the dragonling picked -->

## How a pet throws your dice

When you roll, your pet hops in (the first time, from the edge of your roll area), turns toward the dice and throws them. When they land it reacts:

- a natural 20: a cheer, with a few sparkles and a happy chirp;
- a natural 1: a groan and a sad whimper;
- a roll with both: something in between.

Then it rests until your next roll. If you roll again while it is still out, it throws again; when rolls overlap (an attack and its damage), it reacts once both have landed, so a natural 20 is never missed.

- **Everyone sees it.** Each player sees every roller's pet, one pet per roller, up to three at a time. A fourth roller sends away the pet that has waited longest.
- **The GM's pet** throws every roll the GM makes, NPC rolls included. A GM who would rather not have one picks **None**.
- **It never holds anything up.** If a pet's graphics have not loaded yet when a roll starts, that roll simply has no pet.
- Like the dice, pets are fixed on your screen: they do not follow the map when you pan or zoom.

## Turning pets on and off

- **Allow dice pets** (world, GM): turns pets off for the whole table. It is in **Configure Settings → Dicer**, under Pets. Since 1.5.7, while it is off the **My pet** button in the theme browser and the **Your pet** button in Configure Settings are hidden, for the GM too.
- **Show dice pets** (each player, in **Your pet**): hides all pets on your own screen. **Show other players' pets** keeps only your own.
- **For another player** (GM, since 1.5.17): in **Your pet**, pick the player at the top; **Show dice pets** and **Show other players' pets** appear for them. What the GM sets wins over the player's own choice, so a stream or display user with no settings menu can show no pets. Their other pet settings stay theirs.
- **Pet size** (each player, in **Your pet**): how big pets are on your screen, from 0.5x to 3x, separate from **Dice size**.

## Where pets rest

**Where pets rest** (each player, in **Your pet**) decides where pets wait on your screen. It applies to every pet you see, not just yours.

- **Near the dice** (the default): each pet rests at a random spot in its owner's roll area, in a ring around the middle where the dice land, away from the other pets. When it is its owner's turn, it throws from where it sits.
- **Where you put them**: pets rest at the spot where you last dropped one.

To place your pets, drag a resting pet anywhere on the table and drop it. That spot is saved, **Where pets rest** switches to **Where you put them**, and from then on pets rest there on your screen, the others lining up beside it. A pet resting at your placed spot watches its owner's rolls from there instead of hopping over to the dice. Dragging needs **Click to pet** on; a click without moving still pets.

Pets rest at a different spot on each player's screen.

## How long pets stay

**How long pets stay** (each player, in **Your pet**) is how long a pet stays on the table after its owner's last roll before it hops off:

- **Leave after the roll**: pets hop away after their reaction.
- **30 seconds**
- **1 minute** (the default)
- **2 minutes**
- **Always**

On its owner's next roll, a pet that left hops back in first, then throws as usual.

## Splat!

Pets are solid, so dice bump into them. A gentle hit makes a pet wobble. A hard hit from a d20 of a check or an attack bursts it into a cartoon splat: a puddle of goo in the pet's colour with its two eyes blinking up at you (and the mimic's lid or the dragonling's wing lying in it), with a little "splat" sound.

- **Only a check's or an attack's d20 splats.** Damage dice and every other die only knock the pet about.
- **Any player's d20 can splat any pet**, yours included: your pet watches your roll from its resting spot, right in the path of your own dice.
- **Getting back up.** If its owner rolls within 5 seconds, the puddle pulls back together into the pet, which then throws as usual. Otherwise the puddle fades away and the pet hops back in on its owner's next roll.
- **Different on each screen.** Automatic rolls are thrown on each screen separately, so a splat on your screen may be a near miss on someone else's. A hand throw is the same throw for everyone, so it splats the same pet on every screen (see [Rolling by hand](Rolling-by-Hand)).

Turn splats off with **Dice can splat pets** (each player, in **Your pet**): pets still wobble when hit, but never burst.

## Petting

Click a resting pet to pet it: it does a happy wiggle, a few hearts float up and it purrs.

Click it five times within three seconds and it gets fed up: it huffs ("hmph"), turns its back, hops a little way off and ignores clicks for four seconds, then hops back.

Only a left click right on a resting pet, on the open table, is caught. Every other click goes to Foundry as usual: a click on a window, sheet or menu over a pet goes to that window, and a pet that is hopping, throwing or splatted lets clicks through. Petting happens on your screen only.

Turn it off with **Click to pet** (each player, in **Your pet**). Clicks then always go to Foundry, and you cannot drag pets.

## Looking at the cursor

A resting pet watches your mouse cursor as it moves over the table: it turns its head first, then its body, and holds still once it faces the cursor. A pet in a mood pose, or in the middle of a reaction, a huff or a wobble, does not turn.

## Reactions to elemental dice

When a die with an element lands within two die widths of a resting pet, the pet reacts to it. This works for anyone's dice, including players without a pet. A die gets its element from an elemental inside (fire, lava, frost, storm) or from its damage type; see [Effects and triggers](Effects-and-Triggers) for the full list and the D&D 5e names.

| Element | What the pet does | Its voice |
| --- | --- | --- |
| Fire, lava | Fans itself under a puff of smoke | A cough |
| Frost (cold) | Shivers as a frosty tint comes and goes | Chattering teeth |
| Storm (electricity, lightning) | Bristles, with a few crackling sparks | A buzzing squeak |
| Acid | Shudders as green bubbles fizz off it, tinted a sickly green | A fizz |
| Poison | Goes queasy green in a green haze | A queasy "bleh" |
| Void (necrotic) | Dark motes sink into it and it goes dim and violet | A spooked "ooo" |
| Vitality (radiant, healing) | Wiggles happily under rising golden motes | A happy coo |
| Sonic (thunder) | Bristles as rings of sound spread out around it | Ringing ears |
| Force | Is knocked back as violet shards fly out | An "oof" |
| Mental (psychic) | Jumps, with pink swirls circling its head | A dizzy warble |
| Spirit | Shivers as pale cyan wisps rise off it | A ghostly "wooo" |
| Bleed | Jumps as drops of blood fall around it | An "ow-ow" |
| Slashing | Jumps as a silver arc sweeps past | A "whoa!" |
| Piercing | Jumps as white needles dart in at it | A "yip!" |
| Bludgeoning | Jumps as dust bursts up around its feet | A "bonk" |

### Elemental dice hitting a pet

A die with an element that hits a pet sets it off right there, whether the pet is resting or watching its owner's dice fly. It is never splatted by it. The exception is weapon damage (slashing, piercing, bludgeoning): those dice knock the pet about like any other die.

Turn all of this off with **Pet reactions to elemental dice** (each player, in **Your pet**).

## Moods

A pet's resting pose follows its owner's luck. Its owner's last five d20 results on your screen count (advantage counts both dice). With at least three results:

- two natural 20s, or an average of 15 or more, make the pet **proud**: chest out, head up;
- two natural 1s, or an average of 6 or less, make it **sulk**: head down, the mimic's lid shut, the slime flattened;
- both, or neither, and it stands normally.

The mood shows only while the pet rests, and it is forgotten when Foundry reloads. Only rolls you can see count, so a pet's mood can differ between screens.

Turn it off with **Pet moods** (each player, in **Your pet**): pets always rest in their normal pose.

## Cheering for others

When another player rolls a natural 20 (and no natural 1 in the same roll), the other resting pets on your screen, yours included, turn toward the dice, hop and cheer, then turn back. The roller's own pet does its usual natural 20 reaction instead. It happens once per roll, however many 20s it has, and also when the roller has no pet.

Turn it off with **Pets cheer for others** (each player, in **Your pet**).

## Accessories

Since 1.4.16 an add-on module can put something on the pets, a seasonal hat for example. It sits on the pet's head and follows it as it moves. Dicer has none of its own: with no such module, nothing changes.

Turn them off with **Pet accessories** (each player, in **Your pet**): your screen shows the pets with nothing on. Module authors: see [API](API#themes-from-your-module).

## Sounds

Pets purr when petted, go "hmph" when they huff, chirp on a natural 20, whimper on a natural 1, splat, and have a voice for each damage type (see the table above). **Pet sounds** (each player, in **Your pet**) mutes them all. Pet sounds also follow **Dice sounds** and the volume settings; see [Sounds](Sounds).

## Privacy

A roll you cannot see the result of never shows a reaction. The pet just nods, in silence and for the same time as any other reaction, so nobody can tell a 20 from a 1. A die you see only as a ghost never sets a pet off, and a roll you cannot see is never cheered. A roll nobody can see has no pet at all. The pet still shows whose roll it is: players who see a hidden roll's ghost dice also see the roller's pet.

## Reduced motion

With your system's reduced-motion option on, petting, the elemental reactions and cheers are gentler, and nothing flashes: a pet's natural 20 sparkle shines steadily instead of twinkling.

## All pet settings

| Setting | Where | Who |
| --- | --- | --- |
| **Allow dice pets** | **Configure Settings → Dicer**, under Pets | World (GM) |
| **Show dice pets** | **Your pet** | Each player (a GM can turn it off for them) |
| **Pet size** | **Your pet** | Each player |
| **Where pets rest** | **Your pet** | Each player |
| **How long pets stay** | **Your pet** | Each player |
| **Dice can splat pets** | **Your pet** | Each player |
| **Click to pet** | **Your pet** | Each player |
| **Pet reactions to elemental dice** | **Your pet** | Each player |
| **Pet moods** | **Your pet** | Each player |
| **Pets cheer for others** | **Your pet** | Each player |
| **Pet accessories** | **Your pet** | Each player |
| **Pet sounds** | **Your pet** | Each player |

Every per-player setting follows **Allow dice pets** and **Show dice pets**.
