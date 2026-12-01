# FAQ

**Heroes look blurry.**
Use an orthographic camera with `LegionPixelCamera`, or a camera size that gives an integer pixel scale. Keep sprites on point filtering.

**A part does not show in the editor.**
Check that the file is in the right `Parts/<Slot>/` folder of a pack and that its name is not already used (the Console shows a warning), then run **Tools > Pixel Legion Maker > Build Catalog**.

**I cannot find a part.**
Type into the search field above the part grid; it matches file names, display names and content packs ([Find parts](hero-editor.md#find-parts)). The star on a card and the star button next to the search field keep a shortlist ([Favorites](hero-editor.md#favorites)).

**Randomize keeps changing a slot I want to keep.**
Lock the slot with the padlock on its row. Randomize keeps a locked slot's part and dye ([Slot locks](hero-editor.md#slot-locks)).

**Heroes face the wrong way.**
The rig faces left. Set the x scale of the hero root to −1 to face right.

**An attack stays on its last frame.**
One-shot motions hold their last frame by design. Tick **Return To Idle** on `LegionEvents`, or play `idle` from your game code ([Heroes in code](using-heroes.md)).

**The attack now holds for a moment before the recovery.**
That is the 1.1.0 impact hold: the contact pose is repeated two frames later, so the hit reads as a three-frame hold. The `hit` event fires on the same frame as before, so damage timing does not need to change.

**Heroes look different from 1.0, or the sheet is not byte-identical.**
1.1.0 renders the clean pass by default: clean rotation and, in exports, softened inner outlines ([The clean pass](sheets-and-camera.md#the-clean-pass)). Use the batch export's `-legionRaw` switch or `LegionExportQuality.Raw` to write the plain frames without the clean pass for a comparison ([Clean pass and `-legionRaw`](batch-export.md#clean-pass-and-legionraw)).

**A hero prefab from 1.0 rotates parts coarsely.**
Heroes saved with 1.0 do not have `LegionCleanRotation`. Re-save the hero in 1.1, or add the component to the prefab root ([Clean rotation in game](using-heroes.md#clean-rotation-in-game)).

**Rotated parts flickered for one frame at the peak of a sway in early 1.1 prototypes.**
Fixed before release: 1.1.0 ships with hysteresis in the clean rotation, so a part keeps its angle step and pixel until the pose clearly passes the boundary.

**Random heroes changed.**
Since 1.1.0 random heroes always have eyes (`LegionRecipe.FillChance` includes `Eye = 1`). A 1.0 seed that rolled no eyes now gets them; other seeds keep their hero.

**How do I use a theme from code?**
Load a `LegionTheme` asset from `Generated/Themes/` and pass it to `LegionRecipe.Random(catalog, theme, random)` ([Themed random heroes](themes-and-palettes.md)). `LegionTheme.CreateDefaults()` makes fresh copies of the six built-in themes.

**Where are my saved custom colors?**
In `Units/LegionPalettes.asset` in the hero save folder, next to `LegionActions.asset`. They show as swatches after the dye palettes ([Saved dye palettes](themes-and-palettes.md#saved-dye-palettes)).

**Can I use the heroes outside Unity?**
Yes. [Frame sheets](sheets-and-camera.md) are plain PNG files with JSON metadata. **Import Frame Sheet** turns a sheet into animations in another Unity project ([Importing frame sheets](sheet-import.md)).

**Does it work with URP?**
Yes. The dye shader is a plain sprite shader that renders in both the Built-in pipeline and URP, including the 2D renderer. HDRP is not supported.

**The editor buttons do not react.**
The editor adds a UI input module that matches your input settings. If you replaced the EventSystem in the editor scene, keep one in the scene.

**Where do I report a bug?**
See [Support and licenses](support-license.md). Known gaps are listed in [Known limitations](known-limitations.md).
