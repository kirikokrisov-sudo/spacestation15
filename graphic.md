# Space Station 15 — Graphics checklist

Sprite limit: **32×32 pixels maximum**. Missing images must always have color-fill fallbacks, so the project remains runnable without art assets.

## Update 0.1 — First runnable prototype

| Sprite key | Used by | Suggested file | Status |
|---|---|---|---|
| `debug_flooring` | All 8×8 floor tiles | `sprites/debug_flooring.png` | Color-fill fallback |
| `debug_wall` | Border structures | `sprites/debug_wall.png` | Color-fill fallback |
| `debug_critter` | Starting mob at X2 Y2 | `sprites/debug_critter.png` | Color-fill fallback |

### Art notes
- Canvas size: 32×32 or smaller.
- Transparent backgrounds recommended for entities.
- Keep flooring visually distinct from structures.
- Keep the critter readable at native tile scale.

## Future updates

Every update introducing new sprite keys must add a dated/update-numbered section here. Keep keys stable where possible; changing a key requires updating its registry references in `index.html`.
