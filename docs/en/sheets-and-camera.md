# Frame sheets and camera

## Frame sheet export

**Export** in the editor, or **Tools > Pixel Legion Maker > Export Saved Heroes (Batch)…**, writes `Exports/Heroes/HERO_<NAME>.png` and a `.json` file next to it, in the project folder (outside `Assets`).

- One row per motion, one column per frame, at 1:1 pixel size. Frames grow to fit large weapons.
- The JSON lists `fps`, `frameWidth`, `frameHeight`, the foot origin (`originX` from the left, `groundPx` from the bottom) and `clips` (name, row, frame count, loop, and `events` with the `hit`, `cast` and `end` frames). The format is unchanged from 1.0; only a batch export at a scale above 1 adds `"scale"`.
- Since 1.1.0 the sheet is rendered with the clean pass ([The clean pass](#the-clean-pass)). Every weapon style has 16 motions, so a 1.1 sheet has 16 rows; the new `running_v2` is the last row.

The sheets do not depend on Unity, so you can use them in other engines or tools. [Batch and command-line export](batch-export.md) adds PNG sequences, GIFs, scaling, padding and weapon stripping to the same render.

## The clean pass

The 1.1.0 frames are not a plain rig screenshot. The exporter (and the live rig, for the rotation part) draws heroes the way a hand-made sprite would:

![Plain rotation above, the 1.1 clean pass below](assets/images/clean-pass.png)

- **Clean rotation.** A body part that turns is drawn from art pre-rotated at 15° steps, not from one sprite rotated on the GPU. The rotated art is built with RotSprite: the part is enlarged 8× with Scale2x, rotated with nearest sampling about its pivot and sampled back at 1×. Only colors of the source are used, so dyes still match. The art is then held upright on screen and snapped to whole pixels, and small leftover steps are tidied: corner pixels of L-shaped lines, 1 px bumps on flat edges, and 1 px holes and shallow dents. Quarter turns are exact and skip the tidy step.
- **Upright core.** Head, torso, pelvis and back stay upright within 20°, so breathing, steps and small swings do not wobble the body. Angle steps and pixel positions have a little hysteresis (1.5° and 0.1 px), so a pose that only touches a rounding boundary for one frame does not flicker.
- **Selective outline (export only).** Where one part lies over another, the outline inside the silhouette takes a 40 % mix from ink toward that part's own darkest tone instead of pure black, which removes the "double outline" look at the overlap. The outer silhouette keeps its ink, eyes keep their own outline, and parts with fewer than 12 pixels keep their outline so studs and marks stay readable. This is applied only in exports; the live rig keeps black inner contours.
- **Cleaner part art.** The parts, weapons and the base body went through a one-pixel outline pass in 1.1.0, and the pre-rotated weapon turns were regenerated from the cleaned weapons, so 1.0 sheets and 1.1 sheets differ in pixels even before the two drawing passes.

Weapons that carry their own pre-rotated turn art use that art, so the clean rotation leaves them to it. A part whose angle is 0 and already on the pixel grid is drawn by its normal renderer.

Because the pixels change, a 1.1 export of an old hero is not byte-identical to its 1.0 sheet. To compare, write the plain frames without the clean pass with the batch export's `-legionRaw` switch or `LegionExportQuality.Raw` ([Clean pass and `-legionRaw`](batch-export.md#clean-pass-and-legionraw)).

## Pixel-perfect camera

Add **LegionPixelCamera** to an orthographic camera.

| Field | Meaning |
|---|---|
| Pixels Per Unit | 32 for hero art |
| Reference Resolution | The smallest view in art pixels. The screen always shows an integer multiple of it. |
| Upscale Render Texture | In play mode, render at art resolution and scale up by an integer factor. Rotated limbs and weapons then snap to the pixel grid. |

It works the same in the Built-in pipeline and URP. The game and assembly samples use it at 384×216.
