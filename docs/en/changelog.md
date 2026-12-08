# Release notes

## 1.2.0

Every motion made again, with new hair and eyes.

### Motions

- All 16 motions of the 9 weapon styles were rebuilt frame by frame. Clip names, lengths and `hit` event frames are unchanged, so game code and timing stay as they are.
- New pose channels on `LegionCleanRotation`: the torso leans, capes trail, robes and skirts follow the legs, and the attacking weapon is kept out of the ground. The motion clips drive them.
- Loose hair swings on the new `Tail` bone.
- Heroes blink now and then in game. Untick **Blink** on `LegionCleanRotation` to turn it off. Exported sheets do not blink.

### Art

- 30 hair styles, the eyes, joints and skirts were remade. Hair is cut to fit under closed headgear.
- Eye dyes color the iris and leave the white.
- Fixed: outline pixels of 21 tops and armors no longer float beside the shoulder.

### Editor and camera

- **Tools > Pixel Legion Maker > Update Saved Heroes** brings hero prefabs saved before 1.2 up to date.
- The zoomed preview stays between the toolbar and the motion buttons. New heroes start with brown eyes.
- `LegionPixelCamera` always renders an even art size, so skin no longer shows through boots and trousers at sizes like 1600×900.
- `LegionCleanRotation` no longer allocates memory every frame.

### Upgrading from 1.1

1. Back up your project and import the package.
2. Run **Update Saved Heroes** once.
3. Export frame sheets again. The frames differ from 1.1.

## 1.1.0

Ready to use in a game right after purchase: a clean pixel pass, three new motions for every weapon style, exports and imports for pipelines, and a faster editor.

### Cleaner heroes

- **Pixel clean pass** on every part and weapon: a one-pixel outline pass over the part art (399 files, about 7,100 pixels) and regenerated pre-rotated weapon turns.
- **Clean rotation**: rotated body parts are drawn from clean pre-rotated art at 15° steps, held upright and snapped to whole pixels instead of rotating one sprite on the GPU. Head, torso, pelvis and back stay upright within 20°, and a little hysteresis stops one-frame flicker. On the live rig and in exports.
- **Selective outline** in exports: outlines inside the silhouette take a dark tone of the part instead of black, while the outer silhouette keeps its ink. Eyes and parts under 12 pixels keep their outline. Exports only; the live rig keeps black inner contours.
- Measured on the 55 example heroes: inner part seams down about 26 % against 1.0. The look was chosen from before/after prototypes.

### Motions

- New motions for all 9 weapon styles: **defend** (16 frames, once), **dodge** (14 frames, once) and **victory** (24-frame loop), and **running_v2**, a piston-style run whose legs pump straight up and down instead of swinging (12-frame loop). 16 motion clips per weapon style. In exported sheets `running_v2` is the last row, so the rows of the other motions do not move.
- Every attack now holds its impact pose for three frames (hit-stop). The `hit` event keeps its 1.0 frame, and no other existing clip changed.
- The game and assembly samples list the new motions, in balanced rows that wrap to the screen width. Fixed: their motion buttons threw an index error past **Jump**.

### Export and import

- **Batch and command-line export** (`-executeMethod PixelUnitStudio.Editor.LegionBatchExport.Run`): `-legionOut`, `-legionHeroes`, `-legionFolder`, `-legionNoWeapon`, `-legionNoOffHand`, `-legionRaw`, `-legionScale`, `-legionPadding`, `-legionFormat` and `-legionMotionSet`, with exit code 0/1.
- **PNG sequences** (one folder per motion) and **GIFs** (one per motion, built-in GIF89a encoder) next to the sheet; 1..4 integer scale and padding for the sheet, frames and GIFs.
- **`-legionRaw`** writes the plain render without the clean pass, for comparisons.
- **Import Frame Sheet** turns an exported sheet into sprites, clips with events, an AnimatorController and a ready prefab in any project, and updates them in place on re-import.

### Editor

- **Search** for parts by file name, display name or content pack, and **favorites** with a starred-only filter.
- **Slot locks** keep a part and its dye when you press Randomize, with **Unlock all** in the theme list.
- **Themed Randomize**: Any, Knight, Ranger, Mage, Rogue, Undead and Barbarian. Picking a theme rolls a hero at once, and Randomize keeps using it.
- **Saved custom colors**: Save and Remove presets in the save folder; presets appear as extra dye swatches.
- Randomize now uses the runtime rules (fill chances, one-handed off hand) and always gives the hero eyes.
- The motion buttons wrap into two centred rows as the catalog grew.
- The six theme assets ship ready-made in `Generated/Themes/`.
- **Tools > Pixel Legion Maker** keeps only what you use: Open Editor, the two samples, Build Catalog, batch export and the manual. The rebuild items (Build Animations, Build Editor Scene, Build Themes, Import Rig and Open Preview) and Export Saved Hero Sheets are gone, since their content ships ready-made and a rebuild would overwrite your edits. Use **Export Saved Heroes (Batch)…** for sheets.

### Data and API

- `LegionTheme` (per-slot option lists or prefixes, fill and dye chances, weighted dyes and skins) and `LegionRecipe.Random(catalog, theme, random)`; the existing random stays repeatable per seed.
- `LegionPaletteStore` saves user dye presets per save folder next to `LegionActions.asset`.
- Custom dye colors follow the base palettes' hue shift (dark steps toward blue, light steps toward yellow), so they match the painted art.

### Third-party code

- Ports MIT-licensed helper code from [Codixel](https://github.com/mankidev/codixel): cleanup of rotated parts (`LegionRotSprite.Tidy`, after `P.pixelPerfect` and `P.smoothEdge`) and the custom dye hue shift (`LegionDye.Custom`, after `P.hueRamp`). See `Documentation/ThirdPartyNotices.md` in the package.

### Tests

- 124 EditMode tests, compile gate 0 errors and 0 warnings.

## 1.0.0

First release: hero editor, 187 parts, 85 weapons, 55 example heroes, 12 motions (including walk and jump) for 9 weapon styles, dyes and custom colors, skin tones, animation events, custom actions, content packs, projectiles, runtime recipes, frame sheet export, pixel-perfect camera, Built-in and URP support.
