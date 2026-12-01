# Batch and command-line export

**Tools > Pixel Legion Maker > Export Saved Heroes (Batch)…**, or `-executeMethod` from a build script, writes the frame sheets of saved heroes without opening the editor. Use it to refresh a content pipeline after a package update, or to keep a folder of PNG frames and GIFs in step with the saved heroes.

The batch export renders with the same code as the editor's **Export** button ([Frame sheets](sheets-and-camera.md)), including the 1.1.0 clean pass, so a run with the default settings writes exactly the same sheet PNG and JSON. Add `-legionRaw` to write the plain render without the clean pass instead ([Clean pass and `-legionRaw`](#clean-pass-and-legionraw)).

## Menu

**Tools > Pixel Legion Maker > Export Saved Heroes (Batch)…** exports every hero of `Assets/PixelUnitStudio/Units/` (the editor's save folder) to `Exports/Heroes/` with the default settings, and logs how many were written.

## Command line

```text
<Unity editor> -batchmode -projectPath <project folder> -executeMethod PixelUnitStudio.Editor.LegionBatchExport.Run -legionHeroes ARCHER,CLERIC -legionScale 2 -legionFormat sheet,frames,gif -legionOut Exports/Heroes -logFile -
```

| Switch | Value | Meaning |
|---|---|---|
| `-legionFolder` | folder | Hero save folder. Default `Assets/PixelUnitStudio/Units/`. |
| `-legionHeroes` | `A,B` or `all` | Hero codes, with or without the `HERO_` prefix (case-insensitive). Without it, every saved hero. |
| `-legionOut` | folder | Output folder below the project root. Default `Exports/Heroes`. |
| `-legionScale` | 1..4 | Integer nearest-neighbour scale of every written pixel. |
| `-legionPadding` | 0..64 | Empty pixels around the art in every frame. |
| `-legionFormat` | `sheet`, `frames` (`png`), `gif`, `all`, `none` | Extra outputs next to the sheet. The sheet is always written. |
| `-legionNoWeapon` | | Leave the main-hand weapon out. |
| `-legionNoOffHand` | | Leave the off-hand gear out. |
| `-legionRaw` | | Write the plain render (parts rotated by the GPU, black outlines everywhere) instead of the 1.1.0 clean pass. It uses the 1.1 part art, so it is close to, but not the same as, a 1.0 sheet. |
| `-legionMotionSet` | `spear`, `staff`, `heavy`, … or `none` | Force one motion set for every hero. `none` and `default` force the default (sword) motions. |

- `Run` logs one line per hero and a summary, and ends batch mode with the exit code. Outside batch mode it only logs the code and leaves the editor open.
- Exit code 0 means at least one sheet was written, every requested code was found and no hero failed. Anything else exits with 1.
- An unknown `-legion` switch, a missing value or an invalid value stops the run with one error line. Unity's own arguments are ignored.

## Clean pass and `-legionRaw`

The default export applies the 1.1.0 clean pass to every frame, so heroes look hand-placed instead of machine-rotated:

- **Clean rotation** — a part that turns (weapon, hand, limb) is drawn from art pre-rotated cleanly at its 15° angle step instead of the same sprite rotated on the GPU, which drops and doubles pixels and breaks outlines.
- **Softened inner outlines** — where one part lies over another, the outline inside the silhouette takes a dark tone of its own part instead of pure black, which removes the "double outline" look at the overlap. The outline against the transparent background stays ink, so the outer silhouette keeps its readable shape.
- **Same frames for every format** — sheet, PNG frames and GIFs come from the same clean frames, so they always match each other.

Because the pixels change, the same hero with the same recipe exports a different sheet in 1.1.0 than it did in 1.0. The frame size, origin and clip data in the JSON are measured from the rendered frames, so a sheet can also grow a few pixels where the clean art reaches further. Expect a pixel diff when a pipeline refreshes exports made with 1.0; a diff in anything else means the art or the recipe changed.

To write the plain frames — the rig as it is in the project, rotated by the GPU with black outlines everywhere — add `-legionRaw`:

```text
<Unity editor> -batchmode -projectPath <project folder> -executeMethod PixelUnitStudio.Editor.LegionBatchExport.Run -legionRaw -legionOut Exports/Compare -logFile -
```

`-legionRaw` changes the pixels only: scale, padding, formats, stripping and the JSON layout behave the same, so a Raw run can be compared against an export made with 1.0. From code, set `quality = LegionExportQuality.Raw`; `LegionExportQuality.Default` is the clean pass and is what the editor's **Export** button writes.

## Output layout

```
Exports/Heroes/HERO_ARCHER.png                sheet, one row per motion
Exports/Heroes/HERO_ARCHER.json               frame size, origin, clips, events
Exports/Heroes/HERO_ARCHER/idle/idle_000.png  PNG sequence (format frames)
Exports/Heroes/HERO_ARCHER/idle.gif           one looping GIF per motion (format gif)
```

- The sheet and its JSON are always written, because the other formats are cut from that render and the JSON describes the [frame sheet layout](sheets-and-camera.md#frame-sheet-export).
- Frames are numbered from `000` in motion order, one folder per motion. GIFs are one file per motion.
- Frames and GIFs come from the same render as the sheet, so they match it exactly and add no render time.
- `Exports/` is below the project root, outside `Assets/`, so Unity never imports the output and the package stays clean.

## Scale and padding

- `-legionScale` repeats pixels (nearest-neighbor): no color is blended and the frame origin stays on the same pixel. The JSON gains `"scale": N` as its first field, and only when the scale is above 1, so importers that do not know the field read old and new sheets the same way. At scale N the frame sheet import sets 32 × N pixels per unit, which keeps the hero's size in the world ([Importing frame sheets](sheet-import.md)).
- `-legionPadding` adds empty pixels around the art inside every frame, so frames grow and the JSON reports the larger size. 0 keeps the tight frame the editor export writes.

## Weapons off

`-legionNoWeapon` and `-legionNoOffHand` leave the main-hand weapon, the off-hand gear or both out of the export. The hero is assembled again in memory from its saved recipe with that slot cleared; the saved prefab is never changed.

- The main-hand weapon decides the pose set, so without it the export uses the default (sword) motions unless `-legionMotionSet` names another set.
- `-legionMotionSet spear` forces a set for every hero, whether or not the weapon stays.
- Option names the catalog does not have are logged as warnings and skipped, so a hero from another content pack still exports.

## GIFs and colors

A GIF is written only when `-legionFormat` includes `gif`. The encoder is built in: GIF89a, one global palette taken from the frames, no dithering, a transparent background, a loop forever, and a frame delay from the sheet's fps.

A GIF holds 255 opaque colors plus the transparent entry. A motion that uses more fails with a message naming the clip and pointing at the `frames` format, which writes the same motion as PNGs. A failed hero is reported and the batch carries on with the rest.

## From code

```csharp
using PixelUnitStudio;
using PixelUnitStudio.Editor;

var options = new LegionExportOptions
{
    outputFolder = "Exports/Heroes",
    scale = 2,
    padding = 2,
    formats = LegionExportFormat.Sheet | LegionExportFormat.Frames | LegionExportFormat.Gif,
    stripWeapon = true,
};

// The plain render instead of the clean pass: new LegionExportOptions { quality = LegionExportQuality.Raw }

var result = LegionBatchExport.Export(LegionStore.Saved(LegionStore.DefaultFolder), options);
foreach (var failure in result.failures) Debug.LogWarning(failure);
```

- `LegionBatchExport.ExportHero(unit, catalog, options)` exports one hero and returns the sheet path.
- `LegionBatchExport.Select(folder, names, out missing)` resolves hero codes the way `-legionHeroes` does.
- `LegionExportOptions.Validate()` throws for a value out of range and for an unknown quality mode. `LegionExportQuality` has `Default`
  (the 1.1.0 clean pass) and `Raw` (the plain render without the clean pass).

The export needs the built catalog and the animation clips in `Generated/`. The console says so if either is missing; run **Tools > Pixel Legion Maker > Build Catalog** for the catalog, and import the package again if the clips are missing.
