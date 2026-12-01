# Themed random heroes and saved dye palettes

Two kinds of data help fill a roster: a **theme** describes the look a random hero should follow, and a **palette store** keeps the custom dye colors of a save folder. The hero editor uses both, and the same data is available from code.

## Themes in the editor

The **Theme** button next to Randomize opens the theme list in the right panel.

- **Any** rolls without a theme. Picking a theme rolls a hero in that style at once; the chosen row stays highlighted and Randomize keeps using it.
- A theme only guides the roll: it limits the options of a slot, sets how often slots are filled, and chooses the dyes and skin tones.
- Locked slots keep their part and dye ([slot locks](hero-editor.md#slot-locks)); the skin tone is rolled with the rest.
- Randomize uses the same rules as [a recipe at game runtime](recipes.md): fill chances, one-handed weapons or shields in the off hand, and eyes always.

The six built-in themes ship as assets in `Generated/Themes/` (`Knight.asset`, `Ranger.asset`, …), already assigned to the editor. Without theme assets the editor falls back to the built-in themes made by code.

## Theme fields

A theme is a `LegionTheme` asset.

| Field | Meaning |
|---|---|
| `id` | Short stable name (`knight`). |
| `title`, `description` | Text shown in the theme list. |
| `dyeChance` | Chance that a dyeable option is dyed (0..1). Negative uses `LegionRecipe.DyeChance` (0.4). |
| `skinChance` | Chance to pick a skin tone other than the default (0..1). Negative uses `LegionRecipe.SkinChance` (0.3). |
| `dyes` | Dye palettes with a weight each. Empty means every built-in dye. |
| `skins` | Skin tones with a weight each. Empty means all eight. |
| `slots` | One rule per slot. A slot without a rule takes every option and the built-in chances. |

Each slot rule has four fields:

| Field | Meaning |
|---|---|
| `slot` | Catalog slot name (`Cloth`, `WeaponRight`, …). |
| `options` | Allowed option names, or name prefixes that end with `*` (`sword_*`, `robe_*`, `helmet_iron`). Empty allows every option of the slot. |
| `fillChance` | Chance that the slot is filled (0..1). Negative uses the built-in chance from `LegionRecipe.FillChance`, 0.5 for slots it does not list. Slots that cannot be cleared are always filled. |
| `dyeChance` | Chance to dye this slot's option. Negative uses the theme's `dyeChance`, then the built-in chance. |

A themed random hero is built slot by slot from the catalog:

1. Keep the options the rule allows; names the catalog does not have drop out, so a theme also works with other content packs.
2. Roll the fill chance. A slot whose rule names nothing the catalog has stays empty.
3. Pick one of the remaining options at random.
4. If the option has a dye ramp, roll the dye chance and pick a dye by weight.
5. At the end, roll the skin chance and pick a skin tone by weight.

The off hand still takes only one-handed weapons and shields, even when a theme lists something else. Weights of 0 or less are ignored. Since 1.1.0, `LegionRecipe.FillChance` includes `Eye = 1`, so random heroes always have eyes.

### Built-in themes

| Theme | Look |
|---|---|
| Knight | Plate, tabards and shields; one-handed blades, maces and hammers |
| Ranger | Leathers, cloaks and bows; light weapons and woodland dyes |
| Mage | Robes, hoods and staves; beards, cold and arcane dyes |
| Rogue | Hoods, masks and light blades; dark, muted dyes |
| Undead | Bone, tattered cloth and cold skins; scythes, bone blades and dark robes |
| Barbarian | Furs, warpaint and heavy weapons; warm, earthy dyes and strong skins |

`LegionTheme.DefaultNames` lists their ids, `LegionTheme.CreateDefault(id)` makes one and `LegionTheme.CreateDefaults()` makes all six as new instances you own. To get the original six back after editing them, use `CreateDefaults()` or import the package again. You can also make a theme by hand with **Create > Pixel Legion Maker > Theme** and fill the lists in the inspector, or copy one and change its rules.

### Random heroes from a theme

```csharp
using PixelUnitStudio;
using UnityEditor;   // AssetDatabase: only for loading the asset in editor tooling

var theme = AssetDatabase.LoadAssetAtPath<LegionTheme>("Assets/PixelUnitStudio/Generated/Themes/Undead.asset");
var recipe = LegionRecipe.Random(catalog, theme, new System.Random(seed));
var hero = LegionBuilder.Create(catalog, recipe, parent);
hero.Play("idle");
```

- The same seed, catalog and theme give the same recipe, so a saved seed reproduces the hero.
- A `null` theme gives the original random combination, and `LegionRecipe.Random(catalog, random)` keeps its old behavior and seeds. Heroes still get the new `Eye` fill chance, so only the 1.0 seeds that rolled no eyes change.
- In a game build, reference the theme asset from a scene object or a `Resources` folder instead of `AssetDatabase`.
- A themed recipe never contains a name the catalog lacks, so `recipe.Missing(catalog)` stays empty.
- `LegionEditor.Reroll(catalog, theme, random, current, locked)` is the editor's version: a themed random recipe in which the locked slots keep option and dye.
- `LegionRecipe.From(hero)` turns the themed hero back into a recipe line, and **Copy** in the editor gives you the same text.

## Saved dye palettes

Each hero save folder can keep user dye presets in `Units/LegionPalettes.asset`, next to the folder's `Units/LegionActions.asset`. A preset is a name and a `#RRGGBB` color; the color is turned into an ordinary five-step dye, so the preset works anywhere a dye name does.

In the editor, open the custom color sliders for a slot ([Dyes and skin tones](hero-editor.md#dyes-and-skin-tones)):

- **Save** stores the current color as `Color 1`, `Color 2`, … (the first free name).
- When the selected color is already a preset, the button reads **Remove** and deletes that preset. The slot keeps its color.
- Saved colors appear as extra swatches after the dye palettes, and clicking one applies it as a `#RRGGBB` dye.

The custom color is the middle of its five shades. Since 1.1.0 the shades shift hue like the built-in dyes: the darkest step turns about 8° toward blue and the lightest about 14° toward yellow, so custom colors match the painted palettes.

### Store API

| Member | Meaning |
|---|---|
| `presets` | The serialized list of name and hex pairs. |
| `Put(name, hex)`, `Put(name, Color)` | Add a preset, or replace the color of the preset with that name (compared without regard to case). |
| `Find`, `HexOf`, `PaletteOf` | Look up a preset, its color, or its dye. |
| `Names`, `All` | The presets in list order; `All()` returns them as dyes and skips broken entries. |
| `Count` | Number of presets. |
| `Remove(name)` | Delete a preset. |

- Colors are normalized to uppercase `#RRGGBB`. A malformed color or an empty name is rejected and nothing changes.
- A preset is saved as a dye name like any other, so recipe text can use it: `Cloth=robe_priest:#3A7BD5` ([Runtime recipes](recipes.md)).
- The file sits in the save folder, so it travels with that folder and stays out of other content packs.

### Store code

```csharp
using PixelUnitStudio;
using UnityEngine;

var store = LegionPaletteStore.Palettes("Assets/PixelUnitStudio/Units", create: true);
store.Put("Night watch", "#3A7BD5");
store.Put("Steel", new Color(0.55f, 0.6f, 0.7f));
LegionPaletteStore.SavePalettes(store);   // write the asset
```

- `LegionPaletteStore.Palettes(folder, create)` loads the store of a folder, or creates it, and `SavePalettes(store)` writes it back. Both use `AssetDatabase`, so they are editor-only.
- `PalettesPath(folder)` gives `folder/LegionPalettes.asset` and rejects a path outside `Assets/`.
- The editor loads the store of the save folder when it starts, so saved presets are in the swatch row without any extra step.
- The list API works at runtime on a loaded asset; only creating and saving need the editor.

### Use a preset in a hero

```csharp
var preset = store.Find("Night watch");
if (preset != null) hero.Dye("Cloth", preset.hex);   // "#3A7BD5"

// or put it in a recipe
var recipe = LegionRecipe.Parse("Cloth=robe_priest Helmet=helmet_iron");
if (preset != null) recipe.Set("Cloth", "robe_priest", preset.hex);
```

`LegionBuilder.Dye` and `LegionRecipe.Set` accept a palette name or a `#RRGGBB` color, so a preset can be applied to a slot, saved with a hero and read back like any other dye ([Slots, dyes and content](reference.md#dye-palettes-and-skin-tones)).
