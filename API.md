# API

This page is for macro and module authors. Dicer exposes two things: `game.dice3d`, a Dice So Nice compatible object with a few Dicer-only additions, and `api.js`, a plain ES module with the `DiceSystem`, `DiceSFX` and `DiceMap` classes. The Dice So Nice part of `game.dice3d` (showing rolls, registering dice sets, the `diceSoNice*` hooks, message flags) is described in [Dice So Nice compatibility](Dice-So-Nice-Compatibility). This page covers what Dicer adds on top: roll areas, inside flares, effect previews, the benchmark, the `api.js` classes, the hook Dicer fires itself, and the chat commands. Dicer also has a small API for modules that ship dice themes: see [Themes from your module](#themes-from-your-module).

## When the API is available

`game.dice3d` is created during Foundry's `ready` hook, once Dicer's engine has started. It is missing when Dice So Nice is active (Dicer stays dormant) and when the engine failed to start. Dicer then fires `diceSoNiceInit` and `diceSoNiceReady` with the object, after `api.js` has loaded:

```js
Hooks.once('diceSoNiceReady', (dice3d) => {
  // game.dice3d is ready here, and dice3d.DiceSystem is set
});
```

In a macro, guard with optional chaining: `game.dice3d?.rollAreas`.

Calls with bad arguments never throw: Dicer logs one console warning per member and returns a safe value (`false`, `null` or a resolved promise). Members whose names start with an underscore (`_debug`, `_preview` and so on) are internal and may change without notice.

## Themes from your module

Since 1.4.0 a module can ship dice themes and give actors default dice, without writing to Dicer's settings or flags. The API is `game.modules.get('dicer').api`, handed over by the `dicer.ready` hook (fired once, in Dicer's `ready`):

```js
Hooks.once('dicer.ready', (api) => {
  api.registerTheme(theme, { moduleId });        // true when registered; the id must start with "<moduleId>."
  api.registerDefaultProvider(moduleId, (actor) => themeId | null);
});
```

- **Themes**: `registerTheme`, `unregisterTheme(themeId)`, `listThemes(moduleId)`. A theme has the shape of an exported Dicer theme (`{ id, name, appearance, perType?, rules?, soundMaterial?, damage? }`). Registered themes are read-only and live for the session: register them every load, on every client. Each change fires `dicer.themesChanged`.
- **Actors**: `hasActorChoice(actor)`, `getActorTheme(actor)`, `setActorTheme(actor, themeId, { ifUnset })`, `clearActorTheme(actor)`. Pass a token's actor to read or set what that token itself carries.
- **Default providers**: Dicer asks them, in registration order, only for an actor nobody picked dice for. The answer is never written to the actor, so removing your module leaves nothing behind. A roll from a token passes that token's actor (an unlinked token's own), so a provider can tell a summoned creature apart.
- **Preloading**: nothing to do for actor themes and provider defaults. Dicer compiles ahead the looks of the actors likely to roll (each player's character, the actors players own, the tokens on the viewed scene), and only the themes those actors resolve to. For a theme you apply some other way, call `api.warmThemes([themeId, ...])` (1.4.3; returns how many ids name a theme). Be selective: each theme is a shader compile on every client.

Since 1.4.10 a theme pack can also do these through the API. All are optional; a module that uses none sees no change.

- **Browser tabs**: `registerBrowserTab(moduleId, { id, label, icon, filter, sort?, sections? })` and `unregisterBrowserTab(id)` add a tab of your own to the theme browser, after Dicer's.
- **The All tab**: `registerTheme(theme, { moduleId, showInAll })`, a boolean or `(theme, date) => boolean`. While false, the theme is left out of **All** but stays on your tabs and everywhere it can be picked. For seasonal sets.
- **Card details**: a registered theme can carry `badge` (the tag on its card), `category` and `preview` (a static image shown instead of a rendered 3D die).
- **Reading and following themes** (1.5.23): `getTheme(themeId, user?)` reads any theme Dicer knows by id (built-in, a module's, the world's or a user's). A theme can carry `forModule`, the module it was made for: a registered theme gets yours, and a GM's copy of it keeps it through duplicate, save, export and import. Filter your browser tab on `theme.forModule === moduleId` to list the copies too, read the stored ones with `listThemesFor(moduleId, user?)`, and listen to `dicer.moduleThemes` (`moduleId, { reason, scope, themes }`) to hear when one is saved, imported or deleted. Details in THEME-API.md. Contributed by 0utrider.
- **Themes on demand**: `registerThemeStub(moduleId, { id, name, badge?, preview?, load })` shows a card and loads the theme only when it is picked or a stored choice names it. A roll that reaches a stub not yet loaded uses the default look for that roll.
- **Damage type map**: registered themes are listed in its dropdowns, grouped by module. Themes with `category: 'damage'` get a group right after Default.
- **A user's default**: `getUserDefault(user)` and `setUserDefault(themeId, user)`, the same as **Use as my default** in the browser. Another user's default needs a GM.
- **Animated materials**: `registerMaterial(moduleId, { cacheKey, beforeShaderCompile })`, or the `material` option of `registerTheme`, runs a shader hook on the dice whose look names it. Not under the safe quality tier, and never on ghost dice.
- **Fonts**: `registerFont(moduleId, { id, label, file })`, `unregisterFont(id)` and `listFonts(moduleId)` put your fonts in the appearance editor's **Numbers** section.
- **Pet volume** (1.4.14): a registered theme can carry `pets: { volume }` (0 to 1). It scales the dice pets' voices that answer a roll of dice wearing the theme (the "ooh?", the reaction, the cheer, an elemental yelp), on top of the player's own pet volume. Petting and other sounds that answer no roll are unchanged, the quietest theme of a mixed roll wins, and it applies only where the viewer gets the theme's effects. For sets that play their own sounds on a crit.
- **Replacing a world trigger**: a theme rule whose `id` matches a world trigger's id (`dicer.nat20`, `dicer.nat1`) replaces that trigger for dice wearing the theme; a rule with a new id adds to the world rules. A world rule's macro still runs for its roller.

- **A theme's landing** (1.5.2): a theme rule with no `die`, `result`, `outcome` or `context` plays on every die wearing the theme. For a registered theme mapped to a damage type, **Preview** in the damage type map plays it, and a GM's custom sound for that damage type replaces its sound (the effect stays), as with a built-in damage theme.
- **A look's own trail** (1.5.2): `appearance.trail` gives a look the trail it flies with, instead of the one its inside or damage type picks. `"void"` uses that element's trail, `"none"` means no trail, and `{ element: "void", colors: ["#8a4cc0", "#2a0a3d"] }` also recolours it (start and end colour, on every layer). Elements: fire, lava, frost, storm, acid, void, vitality, poison, sonic, force, mental, spirit, bleed, slashing, piercing, bludgeoning. The viewer's **Elemental trails** setting still applies; natural 20 bursts and pet reactions follow the element as before. Very dark colours fade out on a dark map.
- **Pet accessories** (1.4.16): `registerPetAccessory(moduleId, { id, model, slot?, scale?, offset?, tilt?, bone?, kinds?, when? })` puts your `.glb` model on the dice pets' heads, a seasonal hat for example, and `unregisterPetAccessory(id)` takes it off. The model follows the pet's head as it moves. Model it upright (+Y), facing +Z, with its base at the bottom; Dicer scales it to the pet. `scale`, `offset` (in pet heights) and `tilt` (degrees) tune the fit, `bone` hangs it on another bone of the pet's model, `kinds: { cat: { ... } }` sets any of these for one pet kind, and `when(kind)` returning false takes it off. There is one slot, `head`: when several accessories are registered, the last one whose `when` is not false is worn. Every client dresses its own screen, so register on every client. Each player can hide them with **Pet accessories** in **Your pet**.

A look also has new fields a theme can set: `numbers.outline` (a colour) with `numbers.outlineWidth` (0 to 1), `numbers.offsetY` (-0.5 to 0.5, positive is up) `body.streaks: false` (Dichroic glass without its layer lines) and, since 1.4.11, `numbers.minContrast` (1.5 to 7; unset is automatic): the contrast ratio the numbers must reach on the die while `numbers.contrast` is on.

The full reference, with a worked example, is [THEME-API.md](https://github.com/roileaf/dicer/blob/main/THEME-API.md) in the repository.

## Roll areas

A roll area is the part of the screen where a player's dice land (see [Roll areas](Roll-Areas)). Other modules can read and set areas through `game.dice3d.rollAreas`. Dice So Nice has no equivalent. Anyone can read; only a GM can write.

```js
game.dice3d.rollAreas.presets; // ['full', 'centre', 'bottom', 'corner']
game.dice3d.rollAreas.get(userId); // the stored area, e.g. { preset: 'corner' }; no id: the default area
game.dice3d.rollAreas.rect(userId); // the pixel rect on this screen: { left, top, width, height }

await game.dice3d.rollAreas.set(userId, { preset: 'bottom' }); // null as userId sets the default
await game.dice3d.rollAreas.set(userId, { preset: 'custom', x: 0.1, y: 0.5, w: 0.4, h: 0.4 }); // fractions of the window
await game.dice3d.rollAreas.set(userId, null); // removes that player's own area
await game.dice3d.rollAreas.setGmPrivateArea({ preset: 'corner' });
```

- `get(userId)` returns a copy of the area the dice actually use for that user (their own area, else the default; always the default while **Per-player roll areas** is off). If the stored data cannot be read it returns `{ preset: 'full' }`.
- `rect(userId)` returns the area in page pixels on this client, or `null` if it cannot be measured.
- `set` and `setGmPrivateArea` resolve to `true` when saved and `false` otherwise (not a GM, or the stored data is unreadable). A malformed area becomes the full window.
- Custom areas are fractions of the window (`x`, `y`, `w`, `h` from 0 to 1), so they survive resizing. An area never shrinks below 240 by 180 pixels and never goes off-screen.

When an area changes, every client fires `dicerRollAreasChanged`:

```js
Hooks.on('dicerRollAreasChanged', (areas) => {
  // areas: { default, users: { [userId]: area }, gmPrivate }, a copy
});
```

## Flare a die's inside

`game.dice3d.flareInside(target, { die, amount = 1, duration = 900 } = {})` makes the living inside of dice on this screen flare (liquid boils, fire roars, glitter scatters and so on), like a crit or fumble effect does. It is meant for modules that show their own effects for a roll.

```js
game.dice3d.flareInside(message.id); // every die of the roll shown for that chat message
game.dice3d.flareInside(message.id, { die: 0, amount: 0.6, duration: 500 }); // only the first die
```

- `target` is the id of the ChatMessage whose dice are on screen, or the id of one of Dicer's on-screen rolls.
- `die` is an index into that roll's dice (default: every die). `amount` is 0 to 1. `duration` is in milliseconds.
- It returns `true` when at least one die flared.
- It returns `false`, and does nothing, when the **Effects flare insides** or **Special effects** setting is off on this client, nothing on screen matches `target`, no matched die has a moving inside (for example **Living insides** is off), or the effects are not loaded yet (they load shortly after the world is ready).
- A message id finds dice that Dicer shows through its normal chat flow. Dice shown with `showForRoll`, and dice thrown by hand from the dice tray, are not found by message id.
- It is local: nothing is sent to other clients. Call it on each client that should see it.

## Preview an effect

`game.dice3d.previewEffect(id, opts)` throws one die on this client only, carrying an effect. It posts no chat message, fires no hooks and is never synchronized.

```js
await game.dice3d.previewEffect('lightning');
await game.dice3d.previewEffect('celebrate', { die: 'd12', value: 12 });
```

- `id` is one of Dicer's effect ids: `glow-pulse`, `color-shift`, `number-flare`, `light-burst`, `sparkles`, `embers`, `frost`, `lightning`, `smoke`, `shatter`, `shockwave`, `shake`, `celebrate`, `fumble`, or a crit burst `burst-<element>` (`burst-fire`, `burst-frost` and so on, for fire, lava, frost, storm, acid, void, vitality, poison, sonic, force, mental, spirit, bleed, slashing, piercing and bludgeoning). A Dice So Nice special effect registered with `addSFXMode` is `dsn:<its id>`.
- `opts.die` is the die type (default `d20`; `d100` shows as a d10, an unknown type as a d20). `opts.value` is the face shown (default: the die's highest face). Other options (`color`, `intensity`, `duration`) are passed to the effect.
- It resolves `true` once the roll finished, and `false` for an unknown id or when **Special effects** is off (the player then gets a notification).

See [Effects and triggers](Effects-and-Triggers) for what each effect looks like.

## Benchmark

`game.dice3d.benchmark()` runs the in-game benchmark: it throws four scenarios on this screen only (`d20`, `mixed10`, `pool30`, `burst20`), creates no chat messages and sends nothing.

```js
const result = await game.dice3d.benchmark();
if (result) console.log(result.text); // a plain-text summary; result.suite holds the numbers
```

It resolves `{ suite, text }`, or `null` with a notice when 3D dice are disabled on this client, dice are rolling, or another run is going. Options: `scenarios` (a list of scenario ids) and `onProgress({ index, total, id })`. The same run is behind **Run the dice benchmark** in Dicer's settings.

## Debug logging

`game.dice3d.enableDebugMode()` logs Dicer's decisions for each chat message and `showForRoll` call (whether it animates, and the view: real, ghost or none), and the `diceSoNice*` message hooks, at the console's debug level. It lasts until the page reloads.

## `api.js`

`api.js` ships next to `module.json` and is loaded at runtime, outside Dicer's bundle. It has no imports. Import it directly:

```js
const { DiceSystem, DiceSFX, DiceMap } = await import('/modules/dicer/api.js');
```

Dicer also exposes it as `globalThis.DicerAPI` (set asynchronously during `init`) and `globalThis.DicerAPIReady` (a promise of the module, `null` if it failed to load; it never rejects). `game.dice3d.DiceSystem` is the same class once it has loaded. A direct import needs neither global.

The member names and signatures follow Dice So Nice's `api.js`, so a system written for DSN can subclass these instead. Every body is Dicer's own.

### DiceSystem

A set of dice presets with its own settings, passed to `game.dice3d.addSystem()`.

```js
Hooks.once('diceSoNiceReady', async (dice3d) => {
  const { DiceSystem } = await import('/modules/dicer/api.js');
  const system = new DiceSystem('my-module-runes', 'Runes');
  system.dice.set('d6', {
    type: 'd6',
    labels: ['I', 'II', 'III', 'IV', 'V', 'VI'],
  });
  dice3d.addSystem(system, 'default');
});
```

**Constructor:** `new DiceSystem(id, name, mode = 'default', group = null)`. Getters: `id`, `name`, `dice` (a `DiceMap`), `mode`, `group`, `roleDefaults` (settable; a non-object becomes `{}`).

**Statics:**

- `SETTING_SCOPE`: `{ LOCAL: 0, SHARED: 1 }`
- `SETTING_TYPE`: `{ BOOLEAN: 'boolean', SELECT: 'select', COLOR: 'color', FILE: 'file', RANGE: 'range', STRING: 'string' }`
- `SETTING_FORMATING`: `{ SEPARATOR: 'separator', HTML: 'html' }` (DSN's spelling)
- `DICE_EVENT_TYPE`: `{ SPAWN: 0, CLICK: 1, RESULT: 2, COLLIDE: 3, DESPAWN: 4 }`
- `generateHash(str)`: a 32-bit integer hash of a string (FNV-1a).

**Roles:** `setRoleDefaults(role, defaults)`, `includeRoles(...roles)`, `excludeRoles(...roles)`, `isAvailableForRole(role)` (an excluded role never; with an include list, only its roles; otherwise every role).

**Settings:**

- `addSettingBoolean`, `addSettingColor`, `addSettingRange`, `addSettingFile`, `addSettingSelect`, `addSettingString`: each takes `{ id, name, scope, defaultValue, ... }`. A setting with the same `id` replaces the earlier one. Defaults when omitted: boolean `false`, color `'#ffffff'`, range `0` with `min: 0, max: 100, step: 1`, file `''`, select `null` with `options: {}`, string `''`; `scope` defaults to `SHARED`.
- `addSettingSeparator({ name })`, `addSettingHTML({ name })`: layout entries, left out of `settings`.
- `settings`: the value settings, in order.
- `getDefaultSettings()`: `{ settingId: defaultValue }`.
- `getSettingsByDiceType(type, scope = 'basic')`: the defaults, overridden by the `'global'` values, overridden by that die type's values.
- `getScopedSettingValue(type, id, scope = 'basic')`.
- `updateSettings(type = 'global', settings, scope = 'basic')`: merges values into a die type.
- `loadSettings()`: reads this system's values from the current user's Dicer looks (`systemSettings` in the `dicer.appearance` user flag).
- `getSettingsDialogContent()`: returns `''`. Dicer has no per-system settings dialog.

**Events:** `on(type, callback)`, `off(type, callback)`, `fire(type, event)`. An unknown event type throws a `TypeError`, as in DSN. A throwing listener is logged and skipped. Dicer fires `SPAWN` when a die of this system first appears, `RESULT` when the system's dice have landed (`{ dice: [{ type, value }], system }`), and `DESPAWN` when they are removed. `CLICK` and `COLLIDE` are never fired.

**Materials:** Dicer calls these on every material it builds for a die of the system:

- `getCacheString(appearance)`: part of the material cache key (covers the appearance and the stored setting values).
- `registerProcessMaterialCallback(callback)`: `callback(type, material, appearance)` runs on each new material. If it throws, the die uses Dicer's plain material and one warning is logged.
- `registerBeforeShaderCompileCallback(callback)`: `callback(shader, material)` runs after Dicer's own shader patch (not on the safe fallback shaders).
- `processMaterial(type, material, appearance)` and `beforeShaderCompile(shader, material)` run those callbacks.

**Lookup:** `getDiceByShapeAndValues(shape, values)` returns the first preset with these `values` and this base shape (a preset without `shape` matches on values alone), or `undefined`.

### DiceMap

`DiceMap` extends `Map`. `new DiceMap(owner, ...args)`; `set(type, preset)` also sets `preset.system` to the owner system's id. `DiceSystem#dice` is a `DiceMap`.

### DiceSFX

The base class for Dice So Nice style special effects. Subclass it, set the statics, override `play()`, and register the class with `game.dice3d.addSFXMode()`. It then appears in the trigger editor and can be previewed as `dsn:<id>`.

```js
const { DiceSFX } = await import('/modules/dicer/api.js');

class MyFlash extends DiceSFX {
  static id = 'my-module-flash';
  static specialEffectName = 'MYMODULE.Flash';

  async play() {
    // this.dicemesh is the die; this.options holds the rule's options
  }
}

game.dice3d.addSFXMode(MyFlash);
```

- Statics: `id`, `specialEffectName` (a localization key or plain name), `PLAY_ONLY_ONCE_PER_MESH` (default `false`), `async init()` (loads shared assets once; resolves `true` when ready), `loadAsset(loader, url)` (wraps a three.js-style `loader.load` in a promise), `getDialogContent()` (returns `''`).
- Instance: `new DiceSFX(box, dicemesh, options)` stores `box`, `dicemesh` and `options` (default `{}`); `nameLocalized` localizes `specialEffectName`; `computeScale()` returns `1` (one Dicer world unit is one die); `async play()` does nothing in the base class.

Dicer guards every call into an effect class: `init()` and `play()` time out (5 and 10 seconds), and a failing class is logged once and never stops a roll from revealing.

## Leaving a roll out of roll stats

Since 1.4.16 a module that posts test rolls (fixed results, to show off an effect) can keep them out of **Roll stats**: create the message with the flag `dicer.noStats`.

```js
roll.toMessage({ flags: { dicer: { noStats: true } } });
```

It works only on a message a GM wrote, so a player cannot hide a real roll. The dice and effects play as usual.

## Hooks

Dicer fires one hook of its own:

| Hook | Arguments | When |
| --- | --- | --- |
| `dicerRollAreasChanged` | `areas`: `{ default, users, gmPrivate }`, a copy | On every client, when a roll area setting changes. |

It also fires the Dice So Nice hooks (`diceSoNiceInit`, `diceSoNiceReady`, `diceSoNiceMessagePreProcess`, `diceSoNiceMessageProcessed`, `diceSoNiceRollStart`, `diceSoNiceRollComplete`, `diceSoNiceOnMaterialReady`, `diceSoNiceModelLoaded`, `diceSoNicePendingThrowOpened`, `diceSoNicePendingThrowClosed`). Their arguments and timing are in [Dice So Nice compatibility](Dice-So-Nice-Compatibility#hooks).

## Chat commands

With the chat-commands module installed and active, `/dice3d`, `/d3d` and `/dsn` open Foundry's settings window on the Dicer tab. They post nothing to chat. Without the chat-commands module the commands are not registered, and they are not registered while Dicer is dormant.

## Settings from code

Dicer's settings live under the `dicer` namespace and can be read and written with Foundry's settings API like any other. One setting has no window and is meant for the console: `handRollTypes` limits which dice Dicer sets to "roll by hand" for this client (empty means all). See [Rolling by hand](Rolling-by-Hand).

```js
await game.settings.set('dicer', 'handRollTypes', ['d20']);
```
