# Heroes in code

A saved hero is a normal prefab with an Animator.

```csharp
using PixelUnitStudio;

var hero = Instantiate(heroPrefab);
hero.transform.localScale = new Vector3(-1, 1, 1);   // the rig faces left; flip to face right
var unit = hero.GetComponent<LegionUnit>();
unit.Play("attack");
```

## Motions

Every weapon style has 16 motion clips: `idle`, `running` (run), `walk`, `jump`, `attack`, `damaged`, `death`, `cast`, the channel set `cast_start` → `cast_loop` → `cast_end`, `stun`, and since 1.1.0 `defend`, `dodge`, `victory` and `running_v2`.

![Defend, dodge and victory for a sword, bow and staff hero](assets/images/new-motions.gif)

- `LegionUnit.Play` chooses the right version of the motion for the weapon kind (`attack@spear`, `attack@bow`, ...).
- One-shot motions (`attack`, `damaged`, `cast`, `cast_end`, `jump`, `death`, `defend`, `dodge`) stop on their last frame. Tick **Return To Idle** on the hero's `LegionEvents` component to go back to idle automatically (death stays down).
- `cast_start` plays once and then loops `cast_loop` automatically. Play `cast_end` when the channel ends.
- `victory` is a 24-frame loop for a win screen.
- `running_v2` is a second run (12-frame loop, same speed as `running`) for games where a swinging stride looks wrong. The legs never rotate: each leg pumps straight up and down in turn (piston style) while the upper body leans forward and bounces. Pick whichever run suits your game; `running` is unchanged.
- `defend` (16 frames) braces behind the off-hand and takes a shove; `dodge` (14 frames) sways back in place. The game moves the unit.
- Every attack has an impact hold: the pose at the contact is repeated two frames later, so the contact holds for three frames (hit-stop). The `hit` event keeps the frame it had in 1.0, and no other existing clip changed length.
- `jump` jumps in place; move the hero from your game code.

![Motions for each weapon style](assets/images/motions.png)

## Clean rotation in game

Rotating a pixel sprite on the GPU drops and doubles pixels and breaks outlines. Since 1.1.0 heroes carry a `LegionCleanRotation` component on the root, next to the Animator.

- It draws every rotated part from clean pre-rotated art at 15° steps instead of rotating the sprite, then holds the art upright on screen and snaps it to whole pixels.
- Head, torso, pelvis and back stay upright within 20°, so breathing and steps do not wobble the body. Angle steps and pixel positions have a little hysteresis (1.5° and 0.1 px), so a pose that only touches a rounding boundary for one frame does not flicker.
- It draws through hidden helper renderers and never changes the rig: the bones, the clips and your own components behave as before. If you remove it, the rig draws the way it did in 1.0.
- Weapons with pre-rotated turn art keep using that art; the component leaves them alone.
- Heroes assembled with `LegionBuilder.Create` and heroes saved by the editor get the component automatically. A hero prefab saved with 1.0 does not have it: re-save the hero in 1.1 or add the component to its root.
- Rotated sprites are cached per part and angle. After changing part art at runtime, call `LegionRotSprite.ClearCache()`.

## Custom actions in code

Saved heroes carry a `LegionActionPlayer` that knows the actions made in the editor ([Custom actions](custom-actions.md)).

```csharp
var actions = hero.GetComponent<LegionActionPlayer>();
actions.Play("Triple Strike");                      // false if the library has no such action
actions.Finished += action => Debug.Log(action.name + " done");
```

Hit and cast events fire for every step, so projectiles and damage work as with single motions. `Return To Idle` waits until the whole action ends. Playing a motion with `LegionUnit.Play` stops the action. Heroes built at runtime use `builder.Actions` (set its `library`, or pass a `LegionAction` to `Play`).

## Animation events

Every saved hero has a `LegionEvents` component. The clips call it at the moments a game needs:

| Event | When |
|---|---|
| `hit` | The attack connects: the blade lands, the arrow, bolt, bullet or orb leaves, the thrown weapon leaves the hand |
| `cast` | The spell is released (`cast`, and the end of `cast_start`) |
| `end` | The last frame of a one-shot motion |

```csharp
var events = hero.GetComponent<LegionEvents>();
events.returnToIdle = true;
events.Fired += (name, state) => { if (name == LegionEvents.Hit) DealDamage(); };
// or wire onHit / onCast / onEnd in the inspector
```

The string `state` is the animator state, for example `attack@bow`.

## Projectiles

Bows, crossbows, guns and staves shoot a projectile sprite from `Projectiles/` (arrow, bolt, bullet, orb). Thrown weapons fly as the weapon itself on an arc and spin through prebuilt turns, so pixels never smear.

```csharp
events.Fired += (name, state) =>
{
    if (name != LegionEvents.Hit) return;
    var shot = LegionProjectile.Launch(catalog, unit, target.position);   // null for melee weapons
    if (shot != null) shot.Arrived += _ => DealDamage();
};
```

`LegionProjectile.Launch(builder, target)` does the same for heroes built at runtime. Projectiles snap to the 1-pixel grid and only fly; your game decides what they hit.

Use point filtering and an orthographic camera. See [Pixel-perfect camera](sheets-and-camera.md#pixel-perfect-camera) for crisp pixels at any screen size.
