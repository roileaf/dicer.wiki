# Troubleshooting

Answers to the most common problems with Dicer: dice that do not show, slow or stuttering rolls, missing sounds, and rolls that show no dice on purpose. If your problem is not here, the last section explains how to narrow it down and report it.

## The dice don't show at all

Work through these in order:

1. **Is Dice So Nice enabled?** Dicer stays inactive while Dice So Nice is enabled in the world: no dice, and no Dicer settings in **Configure Settings**. The GM sees the warning "Dicer is inactive while Dice So Nice is enabled. Disable one of them." once. Disable Dice So Nice in **Game Settings → Manage Modules**.
2. **Is Dicer enabled in this world?** Check that **Dicer** is ticked in **Game Settings → Manage Modules**.
3. **Is Enable 3D dice on?** It is a per-device setting in **Configure Settings → Dicer** (General). If it is off, that computer gets no dice.
4. **Did you just update?** Reload with **Ctrl+F5** (Cmd+Shift+R on a Mac). Browsers keep an old copy of the module, and new dice or effects may not show until you do. Every player who has the problem should do it.

## Some rolls show no dice

This is usually on purpose:

- **Hidden rolls.** A blind roll, a GM-only roll or a whisper you are not part of shows you no dice, no effects and no pet reaction, so nothing gives away the result. If the GM turns on **Show ghost dice for hidden rolls**, you see neutral blank dice instead, which tell you a hidden roll happened but never its result. With **Themed ghost dice** also on, those blank dice wear the roller's own dice look, so you can tell who rolled, never what.
- **Roll filters.** Your **Roll filters** (or the GM's world default) may skip some kinds of roll, such as initiative, roll tables, other players' rolls or big rolls. A skipped roll posts its chat card at once. Check **Configure Settings → Dicer → Roll filters**. See [Roll filters](Roll-Filters).
- **A shared screen (Monk's Common Display).** With Common Display's **Hide UI** on, Dicer before 1.4.6 showed no dice on the display. Update Dicer; nothing needs to be set.
- **Monk's TokenBar roll requests before 1.5.21.** After a player rolled a request, the card stayed blank (no result, no success marks) and the GM never saw the roll. Update Dicer.
- **Results inside the usage card before 1.5.24.** With dnd5e chat card summaries (Bugbear's Mechanics shows attack and damage results this way), the result inside the usage card showed before the dice landed. Update Dicer.
- **Too many dice.** Dice beyond **Maximum dice per message** (20 unless the GM changed it) are not thrown.
- **Physical dice.** With **Rolls from physical dice** set to **Mark the card, no 3D dice**, rolls made entirely with physical dice (Pixels, manual entry) show no 3D dice. See [Physical dice](Physical-Dice).
- **Inline rolls before 1.5.13.** An inline roll typed into a chat message, such as `[[5d20]]`, threw no dice before Dicer 1.5.13. Update Dicer. A roll button such as `[[/r 1d20]]` throws its dice when clicked.

## The dice are under my character sheet

By default the dice are drawn under open windows. Set **Dice above windows** to **My rolls** or **All rolls** to draw them on top. Before 1.5.23, **All rolls** only took effect after a page load once the setting was changed again, and **My rolls** did not lift rolls made from a sheet or the chat box; update Dicer.

## Every theme looks plain

If your dice lost their looks (no glowing edges, no insides; Edgelight shows as black dice with white numbers) while plain colours still show, a dice shader failed to compile on your computer and Dicer switched to plain dice for the session to stay safe. The console (F12) then shows **dicer: a dice shader failed to compile** or **dice shaders keep failing**. Before 1.5.16, Ember Lunar Dice caused this on some computers, such as Apple Silicon Macs: update Dicer. If it still happens, send the full console message with your bug report (see [Reporting a bug](#reporting-a-bug)).

## Rolls are slow or stutter

Dicer costs nothing while no dice are on screen, but a big roll on a weak graphics card can stutter. Dicer notices this and lowers its graphics quality for the rest of the session on its own ("Dicer lowered the dice graphics quality for this session to keep rolls smooth."). To make it lighter yourself, in **Configure Settings → Dicer**:

- Set **Graphics quality** to **Medium** or **Low**.
- Set **Pixel ratio cap** to **1** (needs a reload).
- Turn off **Dice interiors**, **Living insides**, **Dice shadows** or **Dice glow**.
- Turn off **Elemental trails** or **Impact effects** if effects are what slows things down.
- Use **Roll filters** to skip big rolls (a fireball's 10d6) or other players' rolls.

The GM can also cap everyone with **Maximum graphics quality** and **Maximum dice per message**.

A short freeze the first time a new dice look shows on your screen is the look being prepared. Dicer prepares the looks it expects ahead of time, in the background after the world loads: your own, every other player's, the damage looks, and the dice of the actors likely to roll (each player's character, the actors players own, and the tokens on the scene you are viewing). Module dice sets, such as those from IRL Dice Packs, are prepared the same way, with their own shaders, faces and models. A look you are editing, or the entry open in the theme browser, is prepared before you click **Throw**. A look nobody could predict, such as one a macro names for a single roll, is still prepared on its first roll.

To measure, click **Run the dice benchmark** in Dicer's settings. It throws a few test rolls on your screen only and posts nothing. **Copy summary** copies the result so you can paste it into a bug report.

## I hear no dice sounds

- Click anywhere in the Foundry window once. Browsers keep audio locked until your first click; after that sounds play normally.
- Check **Dice sounds** is on and **Dice sound volume** is above zero.
- For the fanfare, chime and other result sounds, check **Theme and effect sounds** and **Effects volume**.
- **Quieter when the window is unfocused** lowers the sounds while the Foundry tab is in the background.
- Pet noises have their own switch: **Pet sounds**, in the **Your pet** window.

See [Sounds](Sounds).

## I hear two dice sounds on every roll

Foundry plays its own dice clatter on roll cards. Dicer silences it by default with **Silence Foundry's dice sound** (a GM setting). If it is off, you hear both.

## Effects don't play

- **Special effects** must be on, and for other players' rolls, **Show other players' effects** too.
- Effects never play for a roll you cannot see.
- **Use JB2A animations** only does something when the JB2A module is installed and active.
- After an update, reload with **Ctrl+F5**.

## Is it Dicer, or another module?

Foundry's **Find the Culprit** tool turns modules off in steps to find which one causes a problem. Open **Game Settings → Manage Modules** and click **Find the Culprit**, keep Dicer enabled, and follow the steps. If the problem goes away while Dicer is still on, another module is causing it (or the two clash: please mention both when you report it).

## Reporting a bug

Open an issue at [github.com/roileaf/dicer/issues](https://github.com/roileaf/dicer/issues). Helpful things to include:

- Your Dicer and Foundry versions, your game system and your browser.
- What you did, what you expected, and what happened instead.
- Any red errors from the browser console (press F12, then the Console tab).
- For performance problems, the benchmark summary (**Run the dice benchmark**, then **Copy summary**).
- Whether the problem still happens with only Dicer enabled (see Find the Culprit above).
