# Dice So Nice Compatibility

> **Thanks to Dice So Nice.** Dicer exists thanks to [Dice So Nice](https://foundryvtt.com/packages/dice-so-nice) by JDW, Simone and its contributors ([source on GitLab](https://gitlab.com/riccisi/foundryvtt-dice-so-nice)). Everything on this page is Dicer reimplementing Dice So Nice's public API so that packages built for it keep working.

Dicer is an alternative to Dice So Nice (DSN). It gives other packages a `game.dice3d` object with the DSN API, fires the same `diceSoNice*` hooks, honours the same chat message flags and hides roll messages with the same `dsn-hide` class, so most systems and modules that talk to Dice So Nice work without changes. This page covers running Dicer instead of DSN, what is supported, which surveyed packages work, the known gaps, and how to integrate a module. For Dicer's own additions (roll areas, inside flares, previews, the benchmark) see [API](API).

## Do not run both

Dice So Nice must be disabled while Dicer is enabled. When DSN is active in the world, Dicer stays dormant: it does not register its settings, chat hooks or chat commands, does not create `game.dice3d`, and shows the GM a one-time warning ("Dicer is inactive while Dice So Nice is enabled. Disable one of them."). Disable one of the two modules and reload.

## Moving from Dice So Nice

On first load, Dicer copies each user's Dice So Nice dice colours and the world's DSN settings (maximum dice, show chat messages immediately, show ghost dice) into Dicer. Choices already made in Dicer are kept. The GM can turn this off with the world setting **Import Dice So Nice settings**. Only the data is read; no DSN code is involved.

A saved DSN profile can be loaded by name from the console. It replaces the current user's Dicer dice looks:

```js
await game.dice3d.loadSaveFile('My profile');
```

A missing or empty profile only logs a warning.

## Dice sets from other modules

Dice sets that modules register through the DSN API (`addColorset`, `addSystem`, `addDicePreset`) show in the theme browser under **Module dice**, which appears once any are registered. Hidden colorsets and the stock DSN colours that Dicer maps itself (white, fire and so on) are not listed. See [Module dice sets](Module-Dice-Sets) for how players use them.

- **Use as my default** writes the colorset or system to the player's look, like any theme choice. It is locked when the GM locks player looks.
- A colorset replaces the player's look. A system adds its faces and models on top of the player's look, and **Stop using** removes it.
- **Import as theme** copies the colours (and a colorset's texture and font) into a theme of the player's own to edit. Faces, models and textures a theme cannot hold are named in a notification; to keep them, use the module set itself.

Dicer's own settings **Picture and symbol faces** (`presetFaces`) and **3D model dice** (`presetModels`) let each player turn preset face images and models off.

## What `game.dice3d` provides

`game.dice3d` is created when the world is ready, after Dicer's engine has started. It does not exist while Dicer is dormant, or if the engine failed to start (Dicer then logs a warning and chat rolls show without dice). Register dice content in the `diceSoNiceReady` hook, as with DSN.

Malformed calls from third-party code never throw into the caller: Dicer logs one console warning per member and returns normally (async members still resolve).

### Showing rolls

| Member | Notes |
| --- | --- |
| `isEnabled()` | `true` when 3D dice are on for this client (the **Enable 3D dice** setting). |
| `showForRoll(roll, user, synchronize, users, blind, messageID, speaker, options)` | Throws a roll's dice outside the chat flow. Resolves `true` once the dice landed, `false` when nothing was animated on this client. With `synchronize`, other clients see it too, with the same privacy rules as chat rolls. `options.ghost` and `options.secret` (or `roll.ghost` / `roll.secret`) are honoured. |
| `show(data, user, synchronize, users, blind)` | The legacy `{ throws: [{ dice: [{ type, result, options }] }] }` payload. `df` dice become Fate dice; `dc` is a coin. |
| `animateRoll(roll, { author, speaker }, { messageMode })` | `showForRoll` without a message. A `messageMode` of public, gm or blind shows on every client, like Dice So Nice 6 (gm: the GMs and the author; blind: the GMs). `self`, no `messageMode`, or the older `(roll, { ghost, secret, blind })` stays on this client (before 1.5.28 every call stayed local). |
| `waitFor3DAnimationByMessageID(id)` | Resolves `true` once the chat animation for that message, and any `showForRoll` given that `messageID`, has finished. Called from a `createChatMessage` hook, it waits even if that hook runs before Dicer's (1.5.14). |
| `messageHookDisabled` | Get or set. While `true`, Dicer does not animate chat messages at all (each message still fires `diceSoNiceMessageProcessed` with `willTrigger3DRoll: false`). |
| `setMessageUpdateHideSelector(selector)` | While rolls appended to an existing message fly, hide only the elements matching `selector` inside it instead of the whole message. `null` restores whole-message hiding. |
| `showExtraDiceByDefault()` | The **Show extra dice** setting. |
| `config` | A live, read-only view: `enabled`, `maxDice`, `hideAfterRoll`, `showGhostDice`, `immediatelyDisplayChatMessages`. Writes are ignored. |
| `game.settings.get('dice-so-nice', 'immediatelyDisplayChatMessages')` | Since 1.5.21, answers with Dicer's own **Immediately display chat messages**, for modules that read Dice So Nice's setting directly (Monk's TokenBar). Before, the read threw without Dice So Nice. |
| `getScreenPosition(vec3)` | A point in dice space as page pixels `{ x, y }`. |
| `canvas` | The dice canvas element, or `null`. |
| `enableDebugMode()` | Logs the gate's and `showForRoll`'s decisions and the message hooks to the console (debug level). |

### Registering dice content

| Member | Notes |
| --- | --- |
| `addSystem(system, mode)` | `{ id, name }` or a `DiceSystem` instance (see below). `mode` is `default`, `preferred` or `exclusive`. A system's `dice` map is read as presets. |
| `addDicePreset(preset, shape)` | Labels, values, font, colorset, `modelFile` (GLB) and so on. `shape` aliases a custom type to a built-in shape (d2, d4, d6, d8, d10, d12, d14, d16, d20). Missing labels are padded with numbers, with a warning. |
| `addColorset(colorset, mode)` | Needs a string `name`. Texture art and fonts the colorset names are used. |
| `addTexture(id, texture)` | Registered textures; listed in `exports.TEXTURELIST`. |
| `addDiceShape(def)` | Maps a named shape onto a built-in one through `baseShape`, `shape` or the length of `faces`. |
| `addDamageTypeDefaults(map)` | `{ damageType: colorsetName }`. Used as the module level of the damage map (see below). |
| `addRole(role, options)`, `getRole(id)`, `getRoles()` | Roles are stored; a look can be chosen per role. |
| `addSFXMode(sfxClass)`, `getSFXModes()` | DSN special effect classes (`DiceSFX` subclasses). |
| `addSFXTrigger(id, name, results)` | Named trigger results, for example custom face labels. |
| `addSFXDefaults(list)`, `getSFXDefaults()` | `{ diceType, onResult, specialEffect, options }` entries, turned into module trigger rules. `onResult` accepts face values, `max`, `min`, `critical`, `success`, `failure`, `fumble` and labels from `addSFXTrigger`. |
| `getLoadedDiceSystems()` | A `Map` of system id to system. |
| `preloadPresets(withTextures)` | Loads the face textures and models of every preset the current user's looks use. Never rejects. |
| `DiceFactory` | A minimal object: `systems` and `get(type)`. DSN's die internals (`loadModel` on the factory and similar) are not there. |
| `exports` | `Utils` (`prepareSystemList`, `prepareColorsetList`, `prepareTextureList`, `prepareFontList`, `contrastOf`, `sanitizeAppearance`), `COLORSETS` and `TEXTURELIST`. |
| `DiceSystem` | The `DiceSystem` class from Dicer's `api.js`, once it has loaded (it is set inside `diceSoNiceInit` and `diceSoNiceReady`). |
| `box`, `uniforms` | Placeholders: `box` is an empty object and `uniforms` accepts writes that have no effect. |

### Damage type defaults

`addDamageTypeDefaults({ fire: 'myFireColorset' })` adds a module level to Dicer's damage map. A damage die's look is picked from, in order: the player's own override, the GM's world map, the module defaults, then Dicer's built-in map. A value of `none` switches the type off. Players see the result in the damage map editor; see [Damage dice](Damage-Dice).

### Per-roll looks

Dice terms can carry the usual DSN options. In order, the first that applies wins: `term.options.appearance`, `term.options.colorset`, the damage theme of the term's damage type, the term's flavor as a colorset name, the actor named by `term.options.dsnActorId`, then the roller's own look.

## Hooks

Dicer fires the DSN hooks with the same arguments.

| Hook | Arguments | When |
| --- | --- | --- |
| `diceSoNiceInit` | `dice3d` | Once, when the world is ready and `api.js` has loaded. |
| `diceSoNiceReady` | `dice3d` | Right after `diceSoNiceInit`. Register dice content here. |
| `diceSoNiceMessagePreProcess` | `messageId`, `interception` | Before a roll message is considered. Set `interception.willTrigger3DRoll = false` to skip the animation. |
| `diceSoNiceMessageProcessed` | `messageId`, `{ willTrigger3DRoll }` | After Dicer decided whether the message animates. |
| `diceSoNiceRollStart` | `messageId`, `context` | Before the dice of a message (or of a `showForRoll` call that names a `messageID`) are thrown. `context`: `roll`, `user`, `users`, `blind`, `dsnRoll`. |
| `diceSoNiceRollComplete` | `messageId`, `companionIds` | Exactly once per animated message, when its dice have landed and the message is shown. A 15-second watchdog reveals a message whose animation never finishes. |
| `diceSoNiceOnMaterialReady` | `material`, `diceType`, `appearance` | When a material is built for a die whose preset belongs to a non-standard system. |
| `diceSoNiceModelLoaded` | `preset` | Once per preset, when its GLB model has loaded. |
| `diceSoNicePendingThrowOpened`, `diceSoNicePendingThrowClosed` | `roll` | When a [hand throw](Rolling-by-Hand) overlay opens and closes. |

A `diceSoNiceRollStart` listener can change the throw, but only towards more privacy: it can set `context.blind = true` (nothing is thrown and the message shows at once), narrow `context.users` (never widen them), set `ghost` or `secret` on the roll, or replace the thrown roll through `context.dsnRoll`.

## Chat messages

While a roll message's dice fly, Dicer hides the message with the `dsn-hide` class and reveals it when they land, unless the player turned on **Show chat messages immediately**. Notification cards are kept until they have been seen.

Message flags are read from `flags['dice-so-nice']`, then `flags.dicer`:

- `skip` or `pendingCard`: the message is not animated.
- `linkedTo: <messageId>`: the message is a companion of another message; it is hidden and revealed together with it, and its id is passed in `diceSoNiceRollComplete`'s `companionIds`.
- `persistent` and `interactiveThrow`: the message animates normally.

Rolls appended to an existing message (a message update that adds rolls) animate only the new rolls.

## Compatibility table

Status is Works, Works with gaps or Not supported. One row per package surveyed.

| Package | Status | Note |
| --- | --- | --- |
| dnd5e | Works | No DSN code. |
| sw5e | Works | No DSN code. |
| pf2e | Works with gaps | Presets, colorsets and hooks work. Its `game.modules.get('dice-so-nice')` check fails. |
| swade | Works with gaps | Presets, colorsets and `showForRoll` work. DiceFactory die internals (`modelFile`, `loadModel`) do not. |
| wfrp4e | Works | Uses `showForRoll`, `waitFor3DAnimationByMessageID` and the `linkedTo` flag. |
| CoC7 | Works with gaps | Presets work. Its version gates and its DSN flag and setting reads fail. |
| cyberpunk-red-core | Works | Presets and colorsets. |
| daggerheart-duality-dice | Not supported | Imports DSN's `api.js` and three.js by path, and writes shader uniforms. |
| natural-roll | Not supported | Patches `box` and `pipeline` internals. |
| pf2e-dsn-persistent-bridge | Not supported | Needs `persistent`, `pendingThrows` and `box` internals. |
| pf2e-dice-flavor-fix | Works | Adds colorsets and reads `exports.COLORSETS`. |
| ember | Works with gaps | The hook works. The moon-phase shader uniform has no effect. |
| ember-lunar-dice | Untested | It requires Dice So Nice, so Foundry will not activate it: the GM ticks it under **Installed dice** in the theme browser and reloads (see [Module dice sets](Module-Dice-Sets)). Since 1.4.8 Dicer then tells its dice Ember's moon phases, which Ember itself only does while Dice So Nice is active. Not yet tried with the module itself: reports are welcome. |
| midi-qol | Works | `showForRoll`, `isEnabled` and `config`. |
| Dice So Nice special effects (DiceSFX) | Works | Classes added through `game.dice3d.addSFXMode` (with `DiceSFX` from `/modules/dicer/api.js`) play when a rule matches. Path imports of DSN's own `api.js` remain a gap. |
| pf2e-toolbelt | Works | Hooks and `animateRoll`. Target Helper saves show to every player from 1.5.28 (before, only the GM saw them). From 1.5.29 a save you threw by hand or by physics is not thrown a second time. |
| pf2e-visioner | Works with gaps | Reads `dice3d.box`, which is empty. Dice work; the feature that reads `box` does not. |
| pf2e-auto-action-tracker | Works | `waitFor3DAnimationByMessageID`. |
| aoe-easy-resolve, draw-steel-combat-tools, pf2e-aztecs-template-wizard, pf2e-combater, pf2e-flatcheck-helper | Works | `showForRoll` only. |
| automated-conditions-5e | Works | `diceSoNiceRollStart` hook. |
| draw-steel-target-damage, storyframe | Works | `diceSoNiceRollComplete` hook. |
| pf2e-ap200, pf2e-ap222, pf2e-ap223, sf2e-murder-in-metal-city, phils-pf2e-realdark | Works with gaps | Dice content. Presets, colorsets and textures register; texture art shows on every face. |
| trs-black-marble-dice-set, trs-gold-red-armored-dice-set, trs-norse-dd-boneyard | Works with gaps | Dice sets. Faces, colours and models work. |

"Works" means the surveyed calls and hooks are supported. Some behaviour needs a real world to confirm.

## Known gaps

- Path imports of `/modules/dice-so-nice/api.js` and of DSN's bundled three.js do not work: Dicer does not ship those files. Import from `/modules/dicer/api.js` instead.
- `game.modules.get('dice-so-nice')` checks fail by design, because Dicer has no stub package with that id. Version gates, such as CoC7's, fail too.
- DSN-scoped user flags and settings that other packages read directly return nothing. Dicer keeps its own under the `dicer` scope.
- `box`, `pipeline`, `persistent` and `pendingThrows` internals are not supported. Writes to `uniforms` have no effect.
- GLB model presets: every die's model shows (d2 to d20 and the d100's tens die). d4, d8 to d20 and d100 models are turned per roll so the model's face for the result is the one read. A die thrown by hand turns its model to the face it shows as it tumbles, so it lands on the model's own number.
- Ghost payloads for synced rolls send dice shapes only. Custom die classes, such as coins and Fate dice, arrive as plain dice with the same face count. Dice whose count comes from another roll show as zero ghost dice. Dice whose face count comes from another roll, such as `1d(1d20)`, are not sent at all.
- `diceSoNiceOnMaterialReady` is not fired for a GLB model's own material.
- `DiceSystem.getSettingsDialogContent()` returns an empty string: Dicer has no per-system settings dialog.
- The DSN settings `hideNpcRolls` and `diceCanBeFlipped` have no Dicer counterpart and are not imported.

## Integration guide

Detect 3D dice without depending on which module provides them:

```js
const has3dDice =
  game.modules.get('dice-so-nice')?.active || game.modules.get('dicer')?.active;
```

Import the public classes from Dicer, not from DSN's path:

```js
const { DiceSystem, DiceSFX } = await import('/modules/dicer/api.js');
```

Register dice content when the API announces itself:

```js
Hooks.once('diceSoNiceReady', (dice3d) => {
  dice3d.addColorset({
    name: 'my-module-ember',
    description: 'Ember',
    foreground: '#ffffff',
    background: '#8a1c00',
    outline: '#000000',
  });
  dice3d.addDamageTypeDefaults({ fire: 'my-module-ember' });
});
```

Wait for a roll's dice before acting on it:

```js
await game.dice3d?.waitFor3DAnimationByMessageID(message.id);
```

Then:

- Use `game.dice3d` and the `diceSoNice*` hooks as you would with DSN.
- Feature-detect members, for example `game.dice3d?.addSystem`, rather than checking a module id or version.
- Do not read `game.dice3d.box` or other DSN internals.
- A custom `DiceSystem` subclass is described in [API](API#dicesystem).
