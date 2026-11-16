# Installation

This page covers what Dicer needs, how to install it, how to turn it on in a world and how to update it. It takes a couple of minutes, and only the GM (or whoever hosts Foundry) needs to do it: players get Dicer automatically once it is enabled in the world.

## Requirements

- **Foundry VTT version 14.** Dicer is built for and verified on Foundry v14; it does not run on older versions.
- **Dice So Nice must be turned off in the world.** Dicer replaces Dice So Nice, so the two cannot run together. If Dice So Nice is enabled, Dicer stays inactive: it adds no settings and throws no dice, and the GM sees a one-time warning: "Dicer is inactive while Dice So Nice is enabled. Disable one of them." Dice So Nice can stay installed; it just needs to be disabled in the world's module list.
- Any game system works. Some features fit particular systems (for example the damage dice looks for Pathfinder 2e and D&D 5e, and the chat dice tray's helper buttons), but the dice themselves work everywhere.

Coming from Dice So Nice? Dicer can copy your Dice So Nice dice colours and world settings the first time it loads. See [Dice So Nice compatibility](Dice-So-Nice-Compatibility).

## Install from Foundry's package browser

1. On Foundry's setup screen, open **Add-on Modules**.
2. Click **Install Module**.
3. Search for **Dicer**.
4. Click **Install** next to it.

## Install with a manifest URL

If you prefer, or if the package browser does not show it yet:

1. On Foundry's setup screen, open **Add-on Modules** and click **Install Module**.
2. Paste this into the **Manifest URL** field at the bottom:

   ```
   https://github.com/roileaf/dicer/releases/latest/download/module.json
   ```

3. Click **Install**.

## Enable Dicer in a world

1. Launch the world and log in as the GM.
2. Open **Game Settings → Manage Modules**.
3. Tick **Dicer**. If **Dice So Nice** is ticked, untick it.
4. Click **Save Module Settings**. Foundry reloads the world.

Roll something in chat (for example `/r 1d20`) to check that the dice appear. Then see [Getting started](Getting-Started).

<!-- screenshot: Manage Modules with Dicer ticked and Dice So Nice unticked -->

## Update Dicer

1. On Foundry's setup screen, open **Add-on Modules**.
2. Click **Update** next to Dicer (or **Update All**).
3. Launch your world again.

**After updating, reload with Ctrl+F5** (Cmd+Shift+R on a Mac). Browsers keep an old copy of the module, and a hard reload makes them fetch the new one. If new features or effects do not show after an update, this is almost always the reason. Each player should do this too.

The full list of changes in each version is in the [changelog](https://github.com/roileaf/dicer/blob/main/CHANGELOG.md).
