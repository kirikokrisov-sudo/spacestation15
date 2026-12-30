# Space Station 15 — Graphics checklist

Sprite files are loaded from **/textures/<sprite_key>.png**. Keep source canvases at **32×32 pixels maximum**. Entity sprites should use transparent backgrounds. Every absent or failed PNG has a procedural color/shape fallback, so the prototype remains runnable while art is unfinished.

## Update 0.2 — Sprite layers, gas, humanoids and hands

| Sprite key | Required file | Used by | Canvas / notes | Status |
|---|---|---|---|---|
| `debug_flooring` | `textures/debug_flooring.png` | Interior floor tiles | 32×32, opaque | Fallback active |
| `debug_wall` | `textures/debug_wall.png` | Border structures | 32×32, opaque | Fallback active |
| `debug_critter` | `textures/debug_critter.png` | Wandering test mob | 32×32, transparent preferred | Fallback active |
| `debug_item` | `textures/debug_item.png` | Generic pickup item | 32×32, transparent | Fallback active |
| `hum_head` | `textures/hum_head.png` | Human Generic head limb | 32×32, transparent | Fallback active |
| `hum_torso` | `textures/hum_torso.png` | Human Generic torso limb | 32×32, transparent | Fallback active |
| `hum_left_arm` | `textures/hum_left_arm.png` | Left arm limb | 32×32, transparent | Fallback active |
| `hum_right_arm` | `textures/hum_right_arm.png` | Right arm limb | 32×32, transparent | Fallback active |
| `hum_left_leg` | `textures/hum_left_leg.png` | Left leg limb | 32×32, transparent | Fallback active |
| `hum_right_leg` | `textures/hum_right_leg.png` | Right leg limb | 32×32, transparent | Fallback active |

### Humanoid sprite construction notes

- All six limb textures are independently rendered as transparent overlays in one 32×32 tile.
- Keep each limb in the same 32×32 coordinate space. Do not crop individual limbs to their visible bounds; transparent padding is important for alignment.
- Limb health reaching zero hides that limb layer. Other limbs remain independently visible.
- No separate whole-body `human_generic.png` is required.
- The prototype draws limbs back-to-front in this order: left leg, right leg, torso, left arm, right arm, head.

### Item sprite notes

- `debug_item.png` is the example item only. Future item sprites should register a new key and file path, but use the same generic `Item` component and pickup/drop pipeline.
- The item is drawn on the floor when its `Position` is a tile coordinate, and in a hand slot when its `Position` is null and a humanoid `Hands` component references its entity ID.
- Pickup and drop animations are generic and do not require per-item animation frames.

### Gas rendering

No gas texture is required. The optional gas overlay displays per-tile pressure labels.

## Earlier checklist

The three original prototype sprites (`debug_flooring`, `debug_wall`, `debug_critter`) remain required. Their canonical paths are now under `textures/` (the previous checklist mentioned `sprites/`).

## Adding art in future updates

1. Add the sprite key and exact `textures/<key>.png` path to the registry in `index.html`.
2. Add the same key/path to this table.
3. Keep the fallback defined in `SPRITES`.
4. Use 32×32 transparent PNGs for entity layers; flooring may be opaque.


## Update 0.3 — Damage rendering and sprite reuse

- Valid PNGs now replace their fallback completely; the procedural fallback is shown only while the PNG is missing or fails to load.
- Tiles, structures, items and humanoid layers share the same sprite-node loader. Keep reusable generic art in the existing registry rather than creating one-off sprites for damage states.
- No separate damage sprites are required. Damaged humanoid limbs receive a procedural, deterministic noise overlay tinted by damage group:
  - **Brute:** bright red
  - **Burn:** dark red
  - **Ray:** pale/dark red
  - **Misc:** muted red
- Overlay opacity scales with limb damage and is capped at 85%; a short red flash marks the impact itself.
- Structures use their existing main sprite and a brief dark-red flash. No structure damage-state PNG is required.
- Organ ejection reuses the generic debug_item sprite unless a future organ definition specifies a dedicated sprite. Each organ item carries its originating organ ID in item metadata.
- Movement and item pickup/drop animations are generated at runtime; they do not need additional sprite frames.
