# Dice editor

The dice editor (the **Dicer appearance editor** window) is where you design a theme: its material, what floats inside it, its numbers and font, your own images on faces or on the body, its edges and glow, a different look for any die type, and the sound and celebrations that come with it. A live die turns in the preview as you change things, and you save the result as a theme you can use like any other (see [Themes](Themes)).

## Open the editor

- In the theme browser (**Configure Settings → Dicer → Browse dice themes**): **New theme** starts from a fresh look, **Duplicate** starts from a copy of the selected theme, and **Edit** opens one of your own themes (a GM can also edit world themes).
- Or **Configure Settings → Dicer → Design your dice**.

<!-- screenshot: the dice editor with the preview on the left and the Body section open -->

## The live preview

The die on the left shows your look as you edit it.

- Drag it to turn it; double-click to reset.
- The buttons under it pick which die to show: d4, d6, d8, d10, d12, d20, d100, plus the d2, the coin (dc) and the Fate die (df). The die you pick is also the one **Face images** edits.
- **Throw** rolls one of each die with this look onto the table. Only you see it.

The preview needs the 3D dice running. If they are off you see **The live preview needs the 3D dice to be running.**

### Copy, paste and share one look

Under **This look**:

- **Copy** and **Paste** move a look between themes (or between the default look and a die type's look).
- **Export** saves just this look to a `.json` file, and **Import** reads one back.

These handle one look. To share whole themes, use **Export** and **Import** in the theme browser.

## Body

**Material** picks what the die is made of:

- **Opaque**: solid, like ordinary plastic dice.
- **Clear resin**: see-through. Only clear resin dice can have an **Inside**.
- **Metal**, with a **Finish**: **Polished**, **Brushed**, **Antique**, **Copper patina** or **Battle-worn**. The patina and battle-worn finishes use the second colour for the verdigris or grime.
- **Marble**
- **Pearl**
- **Iridescent**, with a **Style**: **Chameleon**, **Opal** or **Dichroic glass**. The colour shifts as the die turns. Dichroic glass has a **Layer lines** checkbox (1.4.10), on by default: turn it off to keep the colour turn and the sheen without the thin lines across the faces.
- **Gemstone**, with a **Style**: **Amethyst**, **Malachite**, **Obsidian** or **Quartz**.
- **Wood**, with a **Style**: **Oak**, **Walnut**, **Cherry** or **Ebony**.

Then set the **Colour**, a **Second colour** where the material uses one, and **Roughness** (glossy to matte). Since 1.4.11 the top of the slider is really matte: above 70 % the clear coat fades out and the reflections weaken, on every material but metal and resin. Picking a style fills in matching colours, which you can still change.

### Body image

**Body image** puts a picture on the die itself. Type a path or use the folder button to pick a file, then choose how it sits:

- **Wrap**: the image flows across the whole die. Best for patterns and photos (galaxy, stone, camo, tartan).
- **Each face**: the image sits on every face, under the number. Best for a symbol or crest. It is laid on each face the way Dice So Nice lays a texture, so texture art drawn for Dice So Nice fits.

**Scale**, **Rotation** and **Strength** (how much it covers the body colour) adjust it, and **Colour it with the body colour** tints it. The material still shows on top (metal shine, pearl sheen, glow). On clear resin, the covered part is printed on the surface and the rest stays glassy.

Use a file every player can load: something in the world or module folders, or an https link. The first roll with a new image waits for it to load.

## Inside

Only clear resin dice have an inside. With another material the section says **Only clear resin dice have an inside. Choose Clear resin under Body to add one.**

**Inside the resin** picks what is in the die:

| Inside | What it is |
| --- | --- |
| **Empty** | Clear all the way through |
| **Liquid** | A liquid core. It can have an **Air bubble** that floats to the top and **Sand** that settles to the bottom |
| **Glitter** | Glitter suspended in the resin |
| **Swirl** | A swirl of colour |
| **Nebula** | A glowing nebula cloud |
| **Shape** | A floating shape: **Star**, **Heart**, **Skull**, **Sphere**, **Sword**, **Axe**, **Shield**, **Dragon** or **Magic circle** |
| **Foil flakes** | Flakes of foil that flash as the die turns |
| **Floating eye** | An eye that always looks up (its first colour is the **Iris colour**) |
| **Inclusion** | A pressed **Flower**, **Moss** or **Butterfly** |
| **Smoke** | A smoke plume |
| **Fire** | Flames |
| **Lava** | Molten lava |
| **Storm** | A storm with lightning |
| **Frost** | Frost and ice |

Each inside has a **Main colour**, a **Second colour** and a **Density**.

### Something suspended in front: Also suspended

Any inside can hold a second, lighter layer in front of it. **Also suspended** picks **Foil flakes**, **Glitter**, **Sand** or **Bubbles** (or **Nothing**), with its own **Suspended colour** and **Suspended amount**. A liquid core with gold foil flakes, for example. On the lowest graphics quality the suspended layer is left out.

### Living inside

Insides move while the die rolls (liquid sloshes, fire flickers) and come to rest about 10 seconds after it lands. **Living inside** turns this off for this look only; each die type's look has its own switch. The **Living insides** setting in **Configure Settings → Dicer** keeps every inside still for you, whatever each look says.

With **Effects flare insides** on, crit and fumble effects reach into the die: a liquid boils, glitter scatters, fire roars, a storm strikes, frost flashes and other insides brighten. See [Effects and triggers](Effects-and-Triggers).

## Numbers

- **Fill**: **Paint**, **Gold**, **Silver**, **Enamel**, **Outline** (only the rim of each number is filled), **Holo foil** (a rainbow that shifts as the die turns) or **Glow ink** (numbers that light up, best on a dark die).
- **Colour**: the number colour (gold and silver have their own). A colour that would be hard to read against the die is made lighter or darker automatically while **Keep numbers readable** is on; picking a colour by hand turns it off, so the number keeps the colour you chose. Since 1.4.11 the check looks at the die as you see it: the coat's veil (strongest on pearl), the material's second colour, both colours of a swirl and the number's glow. A thin font asks for a little more contrast and bold numbers for a little less.
- **Minimum contrast** (1.4.11): how strongly the numbers must stand out from the die, as a ratio from 1.5 to 7. **Auto** (the default) asks for 3. Setting it turns **Keep numbers readable** back on. The line under the slider says whether the numbers read well, only just, or were adjusted (and to which colour).
- **Depth**, **Size** and **Thickness** sliders.
- **Vertical position** (1.4.10): moves the numbers up or down on the face, for a font whose digits sit off centre. Icons, pips and coin faces move with them.
- **Outline** (1.4.10): a line around each number, with an **Outline colour** and an **Outline width**. A number can then share the die's colour and still read, and it stays readable on see-through dice. It works with every fill and both reliefs, and is not the same as the **Outline** fill, which fills only the rim of the number.
- **Relief**: **Engraved** into the die or **Raised** from it.
- **Icon on the 20** and **Icon on the 1**: a **Starburst**, **Crown**, **Skull**, **Broken shield**, **Heart** or **Flame** instead of the number. Only d20s show icons; every other die keeps its numbers.
- **Pips on the d6**: dots instead of numbers.
- **Coin faces** for the d2: **1 and 2**, **Heads and tails** or **Sun and moon**.

### Fonts

**Font** picks the digits:

- **Serif** (DM Serif Display, the default) and **Sans** (Atkinson Hyperlegible Bold, made for easy reading).
- **Blackletter**, **Norse**, **Uncial**, **Sci-fi**, **Handwritten** and **Art Deco**. All the built-in fonts ship with Dicer under the SIL Open Font License.
- **On this computer**: a font installed on your computer, by name (for example Georgia). Other players only see it if they have that font too.
- **Font file**: a `.ttf`, `.otf`, `.woff` or `.woff2` file on your Foundry server, so every player gets the same digits.
- **Fonts from a module** (1.4.10): a module can add its own fonts. They show as a row of buttons under the module's title, and picking one sets a font file.

The digits of a computer font or font file are built the first time they are needed; until then dice show the serif digits. If a font cannot be used, the editor says so and the serif is shown instead.

### Face images

**Face images** puts your own image on any face instead of its number, such as your group's logo on the 20. Pick the die with the buttons under the preview, then click a face to choose a file. The other faces keep their numbers.

Faces you can set:

- d2, d4, d6, d8, d10, d12 and d20: any number.
- Coin (dc): **Heads** and **Tails**.
- Fate die (df): **+**, **Blank** and **−**.
- d100: its tens die, 10 to 00.

Images are drawn in their own colours. With **Colour the images like the numbers** they are drawn as a mask in the number colour instead, which suits one-colour images with transparency. The x on a face shows its number again, and **Clear this die's images** removes them all for that die.

Face images are part of the look, so they travel with the theme. Use files every player can load (world or module folders, or an https link).

## Edges

- **Sharpness**: five steps, **Sharp**, **Crisp**, **Soft**, **Round** and **Very round**.
- **Edge strips**: **Match body**, **Paint**, **Metal** or **Glow**, with a **Strip colour** and **Strength**. Edge strips need rounded edges.
- **d4 shape**: **Classic** (the usual pyramid: three numbers on each face, one at each corner, and the number at the top point is the roll; before 1.5.27 it showed one number per face, the result hidden underneath) or **Crystal** (a stretched double pyramid).

## Glow, light and trail

A **Colour** and an **Intensity** make the die give off light. At zero the glow is **Off**. The **Dice glow** setting turns glow off for you on every die.

**Lights the table** (since 1.5.8): clear and glowing dice cast coloured light on the table while the **Dice light** setting is on. Untick it to keep this theme's dice from lighting the table.

**Trail** (since 1.5.8): the trail these dice leave as they fly. **Automatic** follows the inside and the roll's damage type (see [Effects and triggers](Effects-and-Triggers#elemental-trails)); **None** never trails; or pick any element. The **Elemental trails** setting still turns trails off on every die.

## Per die type

A theme has one default look, and any die type can have its own. In **Per die type**, **Use a different look for…** picks a die type (d4 to d100). A banner then says which die type you are editing, and every section changes that die type's look only. **Default look** goes back to the default, and **Same as default** drops the die type's own look.

Die types with their own look are listed in the section and marked on the preview buttons.

## Sound and celebrations

- **Impact sound**: the material the dice sound like when they hit the table (plastic, metal, wood, glass or stone). The play button throws a test die so you can hear it. See [Sounds](Sounds).
- **Natural 20** and **Natural 1**: an effect and a sound for each. The sound can be a built-in one or any audio file on the server (the folder button). With JB2A active, the film button picks a JB2A animation to play instead of the chosen effect (it needs **Use JB2A animations** on). The play buttons throw a test natural 20 or natural 1, only for you.

A theme's celebration replaces the world's natural 20 or natural 1 rule for that player's dice only. See [Effects and triggers](Effects-and-Triggers).

## Save your theme

Give it a **Theme name**, then:

- **Save as my theme** adds it to **My themes**.
- **Update** saves changes to the theme you opened (your own, or a world theme for a GM).
- **Save as world theme** (GM only) saves it as a world theme everyone can use.
- **Close** leaves without saving.

A saved theme is not used until you choose it in the theme browser. See [Themes](Themes).

## Graphics settings that change what you see

These are per player, in **Configure Settings → Dicer**, and never change the theme itself:

- **Dice interiors**: off skips drawing insides (faster).
- **Living insides**: off keeps every inside still.
- **Engraved numbers**: off draws numbers flat.
- **Dice glow**: off keeps glowing looks unlit.
- **Graphics quality**: the lowest tier leaves out the suspended layer.

See [Settings](Settings) for the full list.
