# Rolling by Hand

Instead of letting the computer roll, you can grab your dice with the mouse, shake them and throw them yourself. The physics decides the result: the face that lands up is the number on your chat card, and nothing is turned to a value afterwards. This page covers who may roll by hand, how to throw, what other players see, the free-roll dice tray, and grabbing and tossing dice after any roll has landed.

## Turn it on

Rolling by hand is off by default. You turn it on in **Configure Settings → Dicer → Roll filters**, in the **Roll by hand** columns:

- **All rolls** (each player): **Off** (the default), **Ask each time** or **Always**, for every roll you make.
- **Initiative**, **During combat**, **Damage** and **Big rolls** can each have their own choice, which wins over **All rolls**: throw everything but initiative, or throw only your damage. See [Roll filters](Roll-Filters#roll-by-hand).

One world setting decides who may throw at all: **Who may roll by hand** (GM): **Everyone** (the default), **Trusted players and GMs**, **GMs only** or **Nobody**. Everyone else's dice roll automatically.

With **Ask each time**, a **Roll by hand?** dialog appears on each roll, naming it, with **Throw by hand** and **Roll automatically**. When several rolls come at once (a GM rolling initiative for a group, say), it also offers **Throw the rest automatically**, which rolls this one and the rest of the group automatically. Since 1.4.9, initiative that **Roll All** or **Roll NPCs** rolls automatically is shown as one throw for the whole group (see [Roll filters](Roll-Filters#roll-all-and-roll-npcs)).

### The dice mode switch

Since 1.5.20, with **Dice mode switch in chat** on (a GM setting), each player has a button in the chat dice bar that steps through **rolled for you** (white dice), **typed in** from real dice (red keyboard) and **thrown by hand** (orange hand). Thrown by hand sets your **All rolls** to **Always**, so clicking a damage roll or a save on a sheet puts exactly those dice in your hand; rolled for you sets it to **Off**. The button shows Ask each time as thrown by hand too. Idea from T4zzM4nn.

The GM can also turn on **Require rolling by hand**: every player allowed to roll by hand always throws, whatever they chose. A kind of roll the GM sets to **Off** in the world default column of Roll filters is exempt for everyone, the GM included (the NPCs' initiative, say).

### Which dice are thrown

Dicer uses Foundry's own dice configuration (**Configure Settings → Core → Dice**). A die whose method is **Dicer: roll by hand** goes through Dicer, which throws it by hand when the roll's choice says so.

- With **Ask each time** or **Always** anywhere (for **All rolls** or a kind), if no die is set to Dicer yet, Dicer sets every die for you. After that the Dice window decides: set a die back to another method and Dicer leaves it alone. If you set only some dice to Dicer yourself, only those are thrown.
- With everything **Off**, Dicer removes the entries it set for you. A die you set to Dicer yourself stays, but rolls automatically like any other.
- **Require rolling by hand** sets every die to Dicer, even one set to another method such as manual entry. The other method comes back when it is turned off. Dice set to an electronic dice module stay with it (see [Physical dice](Physical-Dice)).

## How to throw

When a roll starts, its dice float in your roll area with the hint "Grab the dice, shake them, and flick to throw."

1. **Grab** the dice with the mouse (or a finger).
2. **Shake** to rattle them. A harder shake gives them more spin.
3. **Flick**: let go while the pointer is still moving, and the dice fly the way you flicked, as fast as you flicked. A gentle release is a gentle toss.

The bar under the dice shows the roll's formula, and since 1.5.20 its flat bonus (**+2** for 1d6 + 2) floats beside the held dice until you grab them. A formula Dicer cannot add up safely (a product, a function) shows no bonus.

While you hold the dice they stay inside your roll area, and Foundry's windows (such as the sheet you rolled from) fade so they are not in the way.

- **Throw for me** (or the **Space** key): the dice leave your hand with a flick made for you.
- **Cancel** (or **Escape**): the roll takes Foundry's random result instead.
- A countdown shows the time left. If you do nothing before **Hand roll time limit** runs out (60 seconds by default), the dice roll automatically.

A die that lands cocked, leaning on another die or on an edge, is nudged flat before it is read, so a result is never ambiguous.

<!-- screenshot: the throw overlay with dice held in the roll area -->

### Follow-up rolls

A roll that starts within 3 seconds of your hand throw landing (a flat check for a concealed target, an automatic damage roll) does not open a second throw screen: its dice are thrown for you. Its chat card says "Thrown automatically after your hand throw". Only a throw you made yourself starts the 3 seconds, so rolling quickly never turns every roll automatic. Turn this off with **Throw follow-up rolls automatically** (each player).

### The chat card mark

A roll thrown by hand gets a small hand mark on its chat card. Its tooltip says **Rolled by hand**, how many dice rolled automatically, **Rolled automatically (no throw)**, or **Thrown automatically after your hand throw**. A roll whose choice is **Off** is not a hand roll and gets no mark.

## What other players see

Everyone who can see your roll sees the same throw, replayed from what you did: the same path, the same bounces and the same faces, in your roll area scaled to fit their window.

- **Share hand throws live** (world, on by default): other players watch your throw almost as you make it, instead of after your dice land. Your own chat card still waits for your dice.
- **Replay hand throws** (each player, on by default): turn it off to see a normal throw of the same result instead.

### Privacy

A hand throw goes only to the players who may see the roll: a whisper only to its recipients and the GMs, a blind roll or secret check only to the GMs. If you may not see a roll's result, you throw ghost dice with no numbers. Blind rolls made from a sheet are never thrown by hand.

### Pets

Your pet watches a hand throw from where it rests, in the way of your own dice, so a hard throw can splat it. Other screens move their pets to match your screen while they replay your throw, so a splat happens on every screen at the same place. While you hold the dice, your pet keeps still. See [Pets](Pets).

## When it falls back

If the time runs out, you cancel, a die cannot be read, or the roll has more dice than **Maximum dice per message**, Foundry rolls those dice itself and the roll still completes. Extra dice that appear in the middle of a roll (exploding or rerolled dice) are thrown automatically after yours.

## Is it fair?

Every die type was thrown 10,000 times through the real physics and the face counts tested against a fair die: all shapes pass. A hand roll is as trustworthy as Foundry's own manual entry: the throw happens on the player's computer, which reports the result. The GM can turn rolling by hand off entirely with **Who may roll by hand**: **Nobody**.

## The Dice tray window

Players allowed to roll by hand get a **Dice tray** button under the token controls. It opens a small window for free rolls, no sheet needed:

1. Click a die to add it; right-click (or −) removes one.
2. Set a **Modifier** if you need one. In systems with a roll helper pair, the same buttons as the [chat dice tray](Chat-Dice-Tray) sit above it: **Adv** / **Dis** (D&D 5e and similar), **Fortune** / **Misfortune** (PF2e, SF2e) or **Edge** / **Bane** (Draw Steel). Advantage throws two d20s and keeps the higher; press it again to turn it off.
3. Choose **Who sees it**: **Everyone**, **Me and the GM**, **Only the GM (hidden from me)** or **Only me**.
4. Press **Throw** and throw the dice by hand.

It posts a normal roll card with the dice you threw. Turn the button off with **Dice tray** (each player). The [chat dice tray](Chat-Dice-Tray) under the chat box can also throw by hand: drag a die out of it onto the table.

## Grab and toss landed dice

Once any roll has landed, you can pick up one of its dice with the mouse, drag it and fling it across the table. It bounces off the other dice and the pets and settles again, still showing the same number.

- It is just for fun and only on your screen: the result, the chat card, effects and pet reactions never change or play again.
- The dice stay on the table while you play with them, then fade as usual.
- A toss that hits a pet hard enough can splat it, under the same rules as any throw.
- It only works on the open table, never over Foundry's windows or controls.
- With reduced motion on, tosses are slower.

Turn it off with **Grab and toss landed dice** (each player, under General).

## Settings

In **Configure Settings → Dicer**, under Rolling by hand unless noted. Which rolls you throw is chosen in the **Roll filters** window (see above).

| Setting | Who | What it does |
| --- | --- | --- |
| **Who may roll by hand** | World (GM) | **Everyone**, **Trusted players and GMs**, **GMs only** or **Nobody**. |
| **Require rolling by hand** | World (GM) | Players allowed to roll by hand always do, except for kinds the world default in Roll filters sets to Off. |
| **Hand roll time limit (seconds)** | World (GM) | 10 to 300 seconds, 60 by default. |
| **Replay hand throws** | Each player | See other players' throws exactly as thrown. |
| **Throw follow-up rolls automatically** | Each player | Rolls right after a hand throw are thrown for you. |
| **Share hand throws live** | World (GM) | Others see a hand throw as it flies. |
| **Dice tray** | Each player | The **Dice tray** button (under Chat and dice trays). |
| **Grab and toss landed dice** | Each player | Pick up and fling landed dice (under General). |

See also [Roll areas](Roll-Areas) for where your dice float, and [Settings](Settings) for everything else.
