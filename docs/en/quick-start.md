# Quick start

1. Import the package. Everything lives in `Assets/PixelUnitStudio/`.
2. Choose **Tools > Pixel Legion Maker > Open Editor** and press **Play**.
3. Pick a slot on the left (Eyes, Hair, Helmet, Main hand, ...), then a part on the right. Click a color swatch to dye the part, or **+** to mix any color. Pick a skin tone above the preview.
4. Press **Save** and give the hero a name. The prefab is written to `Assets/PixelUnitStudio/Units/HERO_<NAME>.prefab`.
5. Open **Tools > Pixel Legion Maker > Open Game Sample** and press **Play** to see saved heroes act in a scene.

55 example heroes are included in `Units/` (knight, priest, ninja, witch, fencer, crusader, vampire, orc, fairy and more).

![55 example heroes](assets/images/roster.png)

## Samples

| Scene | Shows |
|---|---|
| `Samples/LegionGameSample.unity` | Saved heroes attacking, shooting projectiles on hit events and playing custom actions |
| `Samples/LegionAssemblySample.unity` | Six heroes built at runtime from recipes and seeds; **Shuffle** rebuilds them and **Dye** recolors them |

Open them with **Tools > Pixel Legion Maker > Open Game Sample** and **Open Assembly Sample**. **Open Editor** returns to the hero editor.

![Game sample](assets/images/game-sample.png)

## Menu

| Tools > Pixel Legion Maker | Does |
|---|---|
| Open Editor | Opens the hero editor scene |
| Open Game Sample / Open Assembly Sample | Opens a sample scene |
| Online Documentation | Opens this manual |
| Build Catalog | Rebuilds the part catalog by hand (it also rebuilds by itself, see [Your own parts and weapons](custom-art.md)) |
| Export Saved Heroes (Batch)… | Writes frame sheets, PNG sequences and GIFs for every saved hero without the editor ([Batch export](batch-export.md)) |

The animation clips, the editor scene, the rig and the six theme assets in `Generated/` come ready-made. If one of them is deleted or broken, import the package again to restore it.

Sheet import lives under the Assets menu: **Assets > Pixel Legion Maker > Import Frame Sheet** ([Importing frame sheets](sheet-import.md)).
