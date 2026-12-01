# Importing frame sheets

A frame sheet is a PNG of motions with a JSON description ([Frame sheets](sheets-and-camera.md)). **Import Frame Sheet** turns one into ready-to-use animations inside any Unity project, without the hero rig or this package's catalog: texture import settings, one sprite per frame, an animation clip per motion with its events, an animator controller and a prefab you can drop into a scene.

## Import a sheet

1. Put the `.png` and its `.json` in the project's `Assets/` folder, next to each other.
2. Select the `.json` (or the `.png`) in the Project window. The menu is enabled for a selected `.json`, or for a `.png` that has its `.json` next to it.
3. Choose **Assets > Pixel Legion Maker > Import Frame Sheet**.

**Assets > Pixel Legion Maker > Import Frame Sheet From File…** takes a sheet from anywhere on disk, for example `Exports/Heroes/` of this project, which is outside `Assets/`. It copies both files to `Assets/LegionSheets/<name>/` and imports them from there. The scripted version is `LegionSheetImport.ImportExternal(pngPath, targetAssetsFolder)`.

The import names the assets after the sheet file: a sheet at `Assets/Sheets/HERO_ARCHER.png` creates `Assets/Sheets/HERO_ARCHER_Animations/`. Unusable descriptions are rejected with a message that names the problem: no fps, no frame size, no clips, duplicate clip names, or frames that do not fit the PNG.

## The sheet description

| Field | Meaning |
|---|---|
| `fps` | Frame rate of every motion. Also the rate of the generated clips. |
| `motionSet` | Pose set the sheet was rendered with (informational). |
| `frameSize` | Legacy: the larger frame side. Used when `frameWidth` or `frameHeight` is missing. |
| `frameWidth`, `frameHeight` | Size of one frame in pixels, at the export scale. |
| `originX`, `groundPx` | The frame's pivot: `originX` px from the left, `groundPx` px from the bottom. |
| `scale` | Optional integer export scale. Missing or 0 reads as 1. |
| `clips` | One row per motion: `name`, `row`, `frames`, `loop`, and `events` with `name` and `frame`. |

Rows count from the top row of the PNG (row 0 is the top), and frames run left to right. `hit`, `cast` and `end` are the events the rig emits; other names are skipped with a warning.

## What the import generates

Next to the sheet, in `<name>_Animations/`:

| Asset | Content |
|---|---|
| `*.png` import settings | Sprite type, Multiple, point filter, no compression, no mipmaps, NPOT scale None, alpha is transparency, 32 × `scale` pixels per unit |
| Sprites | One per frame, named `<clip>_<index>` (index from 0), pivot at the frame's origin |
| `<clip>.anim` | One clip per motion at the sheet's fps, `loop` from the description, events as animation events |
| `<name>.controller` | One state per motion, named after the motion; default state `idle`, or the first motion when the sheet has no idle |
| `<name>.prefab` | SpriteRenderer, Animator and **LegionSheetEvents** (Return To Idle on), sprite set to the first idle frame |

- A looping clip repeats its first frame at the end, so the last frame stays on screen for a whole frame time.
- Events are clamped into the clip and sorted by time, so an event past the last frame still gets a valid time.
- `cast_start` moves on to `cast_loop` when it ends, as in the controller of the hero rig.
- The clips animate the sprite of the object the animator drives, so keep the SpriteRenderer on the Animator's GameObject.
- Pixels per unit is 32 × `scale`, the same unit the rig uses, so a sheet keeps the hero's size in the world.

## Events in your game

`LegionSheetEvents` uses the same event names and arguments as `LegionEvents`, so game code can treat both the same way ([Animation events](using-heroes.md#animation-events)).

| Event | When |
|---|---|
| `hit` | The attack connects: the blade lands, the arrow, bolt or bullet leaves, the thrown weapon leaves the hand |
| `cast` | The spell is released |
| `end` | The last frame of a one-shot motion |

```csharp
var events = prefab.GetComponent<LegionSheetEvents>();
events.returnToIdle = true;
events.Fired += (name, state) => { if (name == LegionSheetEvents.Hit) DealDamage(); };
// or wire onHit / onCast / onEnd in the inspector
```

The argument is the clip name (`attack`). **Return To Idle** plays `idle` after a one-shot clip; death stays on its last frame. `idleState` names the state to return to, so `attack@spear` returns to `idle@spear` when the clip names carry that suffix.

## Re-importing

Run the import again after changing the sheet or its description. It updates the same assets in place instead of making new ones.

- Frame sprites keep their names and IDs, so references to a sprite survive.
- Clips and the controller keep their asset GUIDs: a rebuilt clip is copied into the existing asset, and the controller keeps its asset while its states are refilled, so animator references in scenes survive.
- The prefab's contents are updated in place, so components and values you added to it (sorting order, a material, extra components) stay.

An import only writes what the description contains. A clip that an older sheet had keeps its `.anim` file until you delete it by hand.

## Built-in pipeline and URP

The import creates no material. The prefab's SpriteRenderer uses the default sprite material of the active pipeline, and the clips only swap sprites, so the result looks the same in the Built-in pipeline and in URP, including the 2D renderer. Colors are baked into the sheet.

- A material you assign on the imported prefab is kept across re-imports.
- Keep point filtering (the importer sets it) and view the hero at an integer pixel scale, or with `LegionPixelCamera` ([Pixel-perfect camera](sheets-and-camera.md#pixel-perfect-camera)).
- A sheet has no rig, parts or dye shader: it plays the frames you exported. Bake the look you need before exporting.

## From code

```csharp
using PixelUnitStudio.Editor;

string controller = LegionSheetImport.Import("Assets/Sheets/HERO_ARCHER.json");
string prefabPath = LegionSheetImport.PrefabPath("Assets/Sheets/HERO_ARCHER.json");

// A sheet from outside Assets/, such as another project's Exports/Heroes folder
string controllerPath = LegionSheetImport.ImportExternal("Exports/Heroes/HERO_ARCHER.png", "Assets/Sheets");
```

- `Import` needs the sheet inside `Assets/`; `ImportExternal` copies it there first and takes an optional target folder.
- `Parse` and `ReadSheet` check a description without importing. `PixelsPerUnit`, `Pivot`, `FrameRect`, `ClipLength` and `EventTime` are the pure helpers the import uses, handy for tools of your own.
- `PrefabPath(jsonPath)` and `AnimationsFolderPath(jsonPath)` give the paths the import writes.
