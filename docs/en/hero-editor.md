# The hero editor

The editor is a play-mode tool (`Scenes/LegionEditor.unity`). Open it with **Tools > Pixel Legion Maker > Open Editor** and press **Play**. The screen has three columns.

![The hero editor](assets/images/editor.png)

- **Left: slots.** Face: Eyes, Hair, Beard, Mask. Gear: Helmet, Ornament, Top, Pants, Armor, Cape. Weapons: Main hand, Off hand. Each row shows the current part and a padlock on its right ([slot locks](#slot-locks)).
- **Center: preview.** The **Skin** row recolors the body and the skin drawn on parts (pale, tan, brown, dark, orc, undead, demon, frost); weapons keep their colors. Zoom with **−** / **+**, change the backdrop with **Background**, mirror with **Flip**. The motion buttons play each motion; with more than nine they wrap into two centred rows. **Pause** and the slider step through frames.
- **Right: parts.** All parts for the selected slot, with a search field and a favorites button above them. Weapons can be filtered by kind. Swatches dye the selected part. **+** opens hue, saturation and brightness sliders for a custom color; the five light-to-dark shades are made from it.

## Top bar

| Button | Action |
|---|---|
| New | Start from the default hero |
| Randomize | Random combination in the chosen theme's style; locked slots keep their part and dye |
| Theme | Opens the theme list (Any, Knight, Ranger, Mage, Rogue, Undead, Barbarian); picking a theme rolls a hero at once, and Randomize keeps using it |
| Undo | Undo the last change |
| Heroes | Open the saved hero library (load, delete) |
| Actions | Open the [custom action](custom-actions.md) panel |
| Copy / Paste | Copy the hero as a [recipe](recipes.md) line to the clipboard, or apply a recipe from the clipboard |
| Export | Write the [frame sheet](sheets-and-camera.md) of the current hero (clean pass) |
| Save | Save the hero as a prefab |

Randomize follows the same rules as a recipe at game runtime: [fill chances](themes-and-palettes.md), eyes always, and only one-handed weapons or shields in the off hand. The **Theme** button shows the chosen theme, or **Any**.

## Find parts

The search field right of the part panel title filters the option grid.

![Searching the hair options for "tail", with three starred favorites](assets/images/search.png)

- It matches the option's file name (`helmet_iron`), its display name and its content pack. Every word you type must appear, ignoring case, and `_` counts as a space.
- It combines with the weapon kind chips, and it clears when you choose another slot.
- The panel hint counts the matches, for example `3 options matching "iron"`.

The star button next to the search field shows only starred options (and **None**). Press it again to show everything.

## Favorites

Every option card has a star in its top right corner; a gold star means starred. Stars are stored per project in `PlayerPrefs` under `PixelLegionMaker.Favorites`, one option name per line, so they survive play sessions. They are stored by option name, so a starred weapon is starred in both hands. A star only marks a card; clicking elsewhere on the card still applies the option.

## Slot locks

A padlock on the right of every slot row locks a slot.

- Randomize keeps a locked slot's part and dye, and rolls everything else, including the skin tone.
- The theme list shows **LOCKED · n** and an **Unlock all** button while slots are locked.
- Locks are a help while the editor is open; they are not saved between play sessions.

## Themes

**Theme** opens the theme list in the right panel. **Any** rolls without a theme; picking a theme rolls a hero in that style at once. The chosen row stays highlighted, and pressing Randomize again keeps the theme.

![The theme list: Mage is chosen, the helmet and shield are locked](assets/images/themes.png)

The list also explains the rules in one line: Randomize builds heroes in this style and locked slots stay. The themes are data ([Themed random heroes and dye palettes](themes-and-palettes.md)); the package ships six in `Generated/Themes/`, and **Tools > Pixel Legion Maker > Build Themes** rewrites them.

## Weapons decide the pose

The main hand is the attacking hand. Its weapon decides the motion style: sword swing, spear thrust, bow shot, staff cast, heavy two-handed slam, dagger, thrown weapon or firearm. The off hand holds a shield, a second weapon or a decorative item.

![Weapons](assets/images/weapons.png)

The motion buttons cover every motion of the catalog. Every weapon style has 16 motion clips in 1.1.0, including the new `defend`, `dodge`, `victory` and **Move V2** (`running_v2`, a piston-style run) ([Heroes in code](using-heroes.md#motions)). The channel's loop has no button of its own: it follows **Channel** automatically.

## Dyes and skin tones

Dyeing recolors the most common color group of a part with a palette or a custom color, keeping its light and shade steps. Glow colors of the glowing eyes are kept when other parts are dyed.

![Custom dye and skin tone](assets/images/dye-and-skin.png)

- A custom color is the middle of five shades. As with the built-in palettes, the shades shift hue slightly: the dark steps lean toward blue and the light steps toward yellow.
- With the custom sliders open, **Save** stores the color as a preset named `Color 1`, `Color 2`, … in the save folder ([Saved dye palettes](themes-and-palettes.md#saved-dye-palettes)). When the selected color is already a preset, the button reads **Remove**.
- Saved colors appear as extra swatches after the palettes. They apply as `#RRGGBB` dyes, so a copied recipe stays readable without the preset file.

## Saving

**Save** writes `Units/HERO_<NAME>.prefab`. The hero library lists your heroes and, under their titles, the heroes of other [content packs](content-packs.md).
