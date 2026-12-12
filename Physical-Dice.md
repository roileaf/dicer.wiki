# Physical Dice

Some players roll real dice: electronic dice such as Pixels that report their result to Foundry, or ordinary dice whose results they type in with Foundry's manual entry. Dicer works alongside both. It animates those rolls with 3D dice showing the real results (or not, if you prefer), marks their chat cards, and keeps rolling by hand working for every die that is not physical, even within one roll.

## How Dicer treats a roll from physical dice

Foundry lets each die type use a different method (**Configure Settings → Core → Dice**): Foundry's random roll, manual entry, an electronic dice module such as Pixels, or **Dicer: roll by hand**. When a roll's dice came from manual entry or an electronic dice module, Dicer treats them as physical dice:

- By default the roll is animated like any other: 3D dice roll and land on the results your physical dice gave.
- Its chat card gets a dice mark. Its tooltip names where the dice came from, for example "Rolled with physical dice (Pixels)".

## Choose how physical rolls look

**Rolls from physical dice** (each player, in **Configure Settings → Dicer** under General) decides what you see:

| Choice | What happens |
| --- | --- |
| **Animate and mark the card** (default) | The 3D dice roll, and the chat card gets the physical dice mark. |
| **Animate** | The 3D dice roll; no mark on the card. |
| **Mark the card, no 3D dice** | The chat card gets the mark, and Dicer skips the 3D dice for the roll. |

This is a choice for your own screen: each player picks what they see.

## Mixed rolls

A roll can mix physical and virtual dice, for example a d20 from Pixels and damage dice rolled by Foundry. A mixed roll is always animated, even with **Mark the card, no 3D dice**. Only a roll whose dice all came from physical dice skips the 3D dice.

## Typing in the results of real dice

When a die type is set to manual entry, Foundry asks for its result in a small window. Dicer draws each die there as a big faceted die (a pyramid for a d4, a cube for a d6, then a d8, d10, d12, d20 and a coin) with the number on its front face, so a new player can see which die to pick up. A die glows while you type in it and once it has a number; rerolled and exploding dice get their own die. The dice wear your own dice theme: each takes the body colours, number colour and glow of the look your 3D die of that type uses. Each player can turn the big dice off under **Typed-in dice** in Dicer's settings.

### Switching between typing in and rolling

With **Dice mode switch in chat** on (a GM setting, off by default; called **Typed-in dice button in chat** before 1.5.20), a button sits in the chat dice bar, beside its eraser (or right after the chat's message modes when the dice bar is not shown). Since 1.5.20 each click steps to the next way your rolls are made: **rolled for you** (white dice), **typed in** (red keyboard) and **thrown by hand** (orange hand; see [Rolling by hand](Rolling-by-Hand#the-dice-mode-switch)). Players who may not roll by hand get only the first two, and while the GM requires rolling by hand there is no rolled-for-you step. Typed in sets every die type in this browser to manual entry; leaving it puts each die type back the way it was (dice on Pixels or another electronic dice module keep theirs, and rolling by hand comes back). It is per browser, so at a shared laptop one player can type in their rolls while the next lets them roll. The button stays even while the GM requires rolling by hand: typed-in dice stay typed in.

The typed-in step is **Type in my dice results**, a per-browser setting under **Typed-in dice** in Dicer's settings, so you can switch it there too.

### Players need the Make Manual Rolls permission

Foundry only asks a user to type in a die if they have its **Make Manual Rolls** permission, which by default only Trusted Players, Assistant GMs and GMs have. Without it, Foundry rolls the die at random and shows no window. A player without it who presses the keyboard button is told to ask the GM, and nothing switches. A GM with the button on is told once a session which players lack it. To let every player type in their dice, tick **Make Manual Rolls** for **Player** in **Game Settings → Configure Permissions**.

### Locking it for players (Big Bad Module Manager)

With [Big Bad Module Manager](https://github.com/thejoester/bbmm) active, **Type in my dice results** gets BBMM's lock and sync icons in the settings window. A **hard lock** switches every player's dice to the locked value when they log in and keeps them there: their keyboard button shows the lock, and a change is put back. A **soft lock** only recommends a value they can still change. BBMM's locks apply to every non-GM player at once; the GM is never locked.

## Electronic dice and rolling by hand

You can use electronic dice and Dicer's rolling by hand at the same time. A die type set to Pixels (or another electronic dice module that uses Foundry's own dice form) stays with it, and Dicer rolls the other dice by hand.

- A roll that mixes both throws Dicer's dice by hand first, then shows Foundry's form for the electronic dice, which your dice fill in.
- **Require rolling by hand** never takes a die type away from an electronic dice module.
- An electronic dice module with a dialog of its own (rather than Foundry's form) still turns Dicer's hand rolls off, with one warning in the browser console.

Manual entry is different: **Require rolling by hand** does switch dice set to manual entry in Foundry's Configure Dice over to Dicer, and gives them back when it is turned off. Dice typed in with Dicer's **Type in my dice results** (button, setting or BBMM lock) stay typed in. See [Rolling by hand](Rolling-by-Hand).

## Good to know

- How trustworthy a result is depends on its source, not on Dicer: manual entry and electronic dice report their results from the player's computer, just as a hand throw does.
- To see fewer 3D dice for other reasons, see [Roll filters](Roll-Filters).
