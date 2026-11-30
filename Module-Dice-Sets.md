# Module dice sets

Many modules add their own dice for Dice So Nice: dice sets with 3D models (such as The Rollsmith's TRS sets), colour sets, and adventure modules that bring dice art (the Paizo adventure modules, RealDark and others). Dicer understands the same Dice So Nice API, so these sets work with Dicer too. You find them in the theme browser under **Module dice**, where you can roll with one as it is or import it as a theme you can change in the [Dice editor](Dice-Editor).

## Where to find them

Open the theme browser (**Configure Settings → Dicer → Browse dice themes**) and press **Module dice** in the **Show** filter. The filter only appears once a module has added at least one set. Module sets are not themes, so they do not show under **All**.

Every set appears as a picture of a die, drawn with its own models and art where it has them. The card's badge shows the category the module gave the set. Click a set to see it in the detail panel, which says what kind of set it is:

- **A colour set another module added (Dice So Nice API).** Colours, and sometimes a texture and font, for the whole die.
- **A dice set another module added (Dice So Nice API). Its faces and models are used on top of your look; dice it gives no colours keep yours.** Custom faces and 3D models, per die type.

Not listed: colour sets a module marked as hidden, and Dice So Nice's own stock colours (white, fire and so on), which Dicer handles itself.

<!-- screenshot: the theme browser on the Module dice filter with a TRS set selected -->

## Dice from modules that are not active

A module's dice normally need the module to be active in the world. The GM can load them without that: in the theme browser, press **Installed dice**. The window lists the installed modules that add dice but are off in this world. Tick one and its dice load for everyone, under **Module dice**, while the module itself stays off. Dice you untick go away at the next reload.

What can be ticked:

- **A module that only adds dice** (dice sets like The Rollsmith's). Its dice load at once.
- **A module that does more than add dice**, such as an adventure pack that comes with its own dice (Paizo's adventure packs with The Rollsmith's dice, for example the SF2e Playtest Deluxe Adventure Pack or Seven Dooms for Sandpoint). Dicer loads only its dice: the rest of the module stays off. No wrapper add-on is needed, unless the module registers its dice from its own start-up code, which stays off too. Then nothing loads, and since 1.5.7 Dicer says so with a warning in the browser console (F12). Use the module's wrapper add-on instead, if it has one: for the SF2e Playtest Deluxe Adventure Pack, tick only the **SF2e Playtest Dice Wrapper**.
- **A Dice So Nice add-on** that requires Dice So Nice, so Foundry will not let you activate it (Dice Soup, Handyfon's Dice Addiction, Doomsong Dice, Lordu's dice, or a loader add-on such as the SF2e Playtest Dice Wrapper). Tick it and reload: Dicer runs its code so its dice show up. Its stylesheets and translations are not loaded. Since 1.5.7 this includes a loader add-on that loads another, inactive module when it starts, such as the SF2e Playtest Dice Wrapper: that module's own start-up code runs too.

Modules Dicer cannot load this way stay greyed out, with the reason. Activate those to use their dice.

## Try a set with Throw

**Throw** rolls one of each die with the set on the table, with its own models and faces. Only you see it.

## Use a set as your dice

Select the set and press **Use as my default**.

- A **colour set** replaces your look.
- A **dice set** adds its faces and models on top of your look. Dice it gives no colours of their own keep your theme's colours. **Stop using** removes the set again, leaving your look as it was.

Other players see your dice with the set too. Module sets can only be your default; they are not offered for a die type, roll type, character or damage type. If your GM has turned on **Lock player looks**, you cannot pick a set.

## 3D models

Model dice sets show their models on every die they bring one for: d2, d4, d6, d8, d10, d12, d20 and the d100's tens die. The rolled number is always the one on top.

Dice thrown by hand (see [Rolling by hand](Rolling-by-Hand)) show their models too, and land on the model's own number.

If you prefer Dicer's own dice, turn off **3D model dice** in **Configure Settings → Dicer**. **Picture and symbol faces** does the same for pictures and symbols that sets put on their faces (off shows plain numbers).

### Damage dice and model sets

A set's models would hide most of the damage colours, so by default damage dice set your model set aside and roll in their damage look. Turn off **Damage dice over your dice set** to keep the set on damage dice too. See [Damage dice](Damage-Dice).

## Texture art from adventure modules

Some modules bring texture art for their dice: the Paizo adventure modules, RealDark and similar. Dicer draws that art on every face, fitted the way Dice So Nice fits it, and uses the module's font when the page has it.

## Import a set as your own theme

**Import as theme** copies a set into **My themes**, so you can change it like any theme. The browser then switches to **Mine** and opens the new theme in the [Dice editor](Dice-Editor).

What comes along:

- The set's colours, including a different look for each die type where the set has one.
- Image faces: a natural 20 icon, full face art, coin heads and tails, Fate dice, d100 tens. They become the theme's face images.
- Texture art and a font, for colour sets: the texture becomes the theme's body image and the font is kept.

What stays with the set, because a theme cannot hold it:

- **3D models**.
- **custom faces** made of words or symbols rather than images.
- A **texture** or **font** Dicer could not carry over.

When anything is left out, the notification names it (with the die types) and reminds you to use the set itself (**Use as my default**) to keep it. Plain numbered faces are never counted as lost.

### Sets that are only 3D models

Some sets have no colours of their own: their whole look is in the models (Gold Red Armored, for example). When you import one of these, Dicer reads the colours from the models themselves and starts your theme with them, a gold body with red numbers in that example, instead of Dicer's default look. You can then fine-tune the colours in the editor.

## If a set does not show up

- Check that the module providing it is active in your world, or ticked by the GM under **Installed dice** (see above).
- Make sure Dice So Nice itself is not active: Dicer stays inactive while it is. See [Dice So Nice compatibility](Dice-So-Nice-Compatibility).
- Reopen the theme browser; a set a module registered after you opened it shows on the next refresh.

## Related pages

- [Themes](Themes): the theme browser.
- [Dice So Nice compatibility](Dice-So-Nice-Compatibility): which modules work, and known gaps.
- [Dice editor](Dice-Editor): change an imported set.
