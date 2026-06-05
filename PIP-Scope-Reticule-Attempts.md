# Scope Reticule – Complete Attempt History

## Context

The mod uses a **PiP (Picture-in-Picture) scope system**:
- A `SceneCaptureComponent2D` (SCC) renders the scope view to a `RenderTarget` (RT)
- An `EmissiveMeshMaterial` cylinder SMC (our "scope plane") displays the RT
- The cylinder uses `BlendMode=7` (Opaque), enforced every frame by `reset_material_to_standard()`
- The scope glass mesh (`WeaponAttachmentSM_as02_ru_x4scope_17F...`) has 2 material slots:
  - Slot 0: a glass MIC (parent name contains "glass")
  - Slot 1: a game-created DMI (`MaterialInstanceDynamic_2147459277`)

**Goal:** Show a crosshair/reticule inside the scope view.

**Confirmed working:** Scope view cylinder renders correctly.  
**Problem:** Every reticule approach either shows nothing, shows a black disc, blocks the scope view, or crashes the game.

---

## Attempt 1 — `SightMaskScale = 0.0` Removal (keep original glass material)

**Theory:** The original glass material already has a reticule controlled by `SightMaskScale`. We were zeroing it. Stop zeroing it, keep `Deactivate_RT = 0.0` to suppress the game's scope RT.

**What we did:**
- Removed `SightMaskScale = 0.0` from `attach_components_to_weapon`
- Rewrote `hide_scope_glass` to keep the original glass material in place (no DMI replacement)
- Set `reticule_on_glass = true` to skip `spawn_reticule_overlay`

**Result:** The scope glass geometry itself blocked the RT cylinder entirely.  
**Why it failed:** The eyepiece glass mesh polygon renders in front of (or at the same depth as) our cylinder. Even without the game's RT, the glass SHADER itself (tint, reflections) renders and occludes the cylinder.

---

## Attempt 2 — `Deactivate_RT = 1.0` (inverted parameter)

**Theory:** Maybe `Deactivate_RT = 0.0` means "RT is active" (opposite of assumed). Try `1.0` to deactivate it.

**What we did:**
- Changed `SetScalarParameterValueOnMaterials("Deactivate_RT", 0.0)` → `1.0`
- Still keeping original glass material (no DMI hide)

**Result:** Still blocking. `Deactivate_RT = 1.0` deactivated the game's RT view but the glass **geometry itself** (glass shader tint/reflections) still rendered on top of the cylinder.  
**Why it failed:** Same root cause — the glass geometry is in front of the cylinder. RT on or off doesn't matter. The glass material renders _something_ regardless.

---

## Attempt 3 — `_02_mark` DMI on glass mesh slot 0 (earlier sessions)

**Theory:** `M_PBR_WeaponGlass_02_mark` is a scope mark/reticule material. Apply it to the glass mesh slot to show only the reticule (transparent background + crosshair).

**What we did:**
- In `hide_scope_glass`: created a DMI from `_02_mark` on glass mesh slot 0
- Set `SightMaskScale = 1.0`, `SightMaskID = 0.0`, `SightMask = T_RU_X4_texture` on the DMI

**Result:** Showed nothing. No reticule visible.  
**Why it failed (theories):**
  - The glass mesh slot 0 polygons are at the **objective lens end** (far from eye) — deeper Z than our cylinder → depth test fails → not rendered
  - OR `_02_mark` requires the game's scope RT to show anything (the reticule may be alpha-blended over the RT, not standalone)
  - OR parameter names (`SightMaskScale`, `SightMask`) don't exist in `_02_mark`

---

## Attempt 4 — `_02_mark` DMI on a separate cylinder overlay (earlier sessions)

**Theory:** Apply `_02_mark` to a separate cylinder SMC positioned at the same location as the RT cylinder. `_02_mark` should be Translucent, rendering after the Opaque RT cylinder.

**What we did:**
- `spawn_reticule_overlay` created a cylinder SMC
- Applied EmissiveMeshMaterial (not `_02_mark`) with the reticule texture on `LinearColor` param
- **Note:** At this point the cylinder used EmissiveMeshMaterial, not `_02_mark` directly

**Result:** Showed a black opaque disc covering the scope view.  
**Why it failed:** `EmissiveMeshMaterial` is forced to `BlendMode=7` (Opaque) every frame by `reset_material_to_standard()`. A second Opaque cylinder at the same position covers the RT cylinder.

---

## Attempt 5 — `_02_mark` on a cylinder (this session, latest attempt)

**Theory:** Use `_02_mark` (natively Translucent) instead of EmissiveMeshMaterial for the reticule cylinder. Since it's Translucent, depth test at equal Z passes and it renders on top of the Opaque RT cylinder without blocking it.

**What we did:**
- Restored `hide_scope_glass` to use EmissiveMeshMaterial (zero color) to hide the glass
- Modified `spawn_reticule_overlay` to use `_02_mark` material with `SightMask` texture param + `SightMaskScale = 1.0`
- Removed the `reticule_on_glass` early-return skip

**Result:** CRASHED THE GAME.  
**Why it failed:** Unknown — `CreateDynamicMaterialInstance` from `_02_mark` on the cylinder SMC in `spawn_reticule_overlay` may have triggered an engine crash (possibly during RT cylinder's render pass or a race with `reset_material_to_standard()`).

---

## Attempt 6 — Accessing `CachedExpressionData` via Lua (diagnostic, earlier session)

**Theory:** Read the material parameter names directly from the UMaterial object to know what params `_02_mark` actually has.

**Result:** Immediate engine crash. Accessing `CachedExpressionData` via Lua script hits a null pointer in the render thread. **This approach is abandoned permanently.**

---

## What We Know For Certain

| Fact | Evidence |
|---|---|
| Glass geometry at eyepiece blocks cylinder | Attempts 1 & 2 confirmed: even with RT disabled, glass shader renders and occludes |
| Must hide glass with EmissiveMeshMaterial | The only way to stop blocking. Zero-color DMI makes glass invisible |
| `_02_mark` on glass mesh slot 0 = wrong depth | Shows nothing — likely objective lens end, behind our cylinder |
| EmissiveMeshMaterial is always Opaque for PIP | `reset_material_to_standard()` forces `BlendMode=7` every frame |
| `CachedExpressionData` access crashes engine | Confirmed crash in earlier session |
| `_02_mark` parameter names are unknown | We assume `SightMask`/`SightMaskScale` but cannot verify without crashing |
| `_02_mark` on a separate cylinder crashes | Attempt 5 — game crashed |

---
