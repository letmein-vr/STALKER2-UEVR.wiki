# Scope System — Complete Technical Analysis

**Codebase:** \UnrealVRMod\Stalker2-Win64-Shipping`  
**Primary file:** `scripts/Base/scope.lua` (1,753 lines, 89 KB)  
**Supporting files:** `stalker2/gamestate.lua`, `libs/uevr_utils.lua`, `Config/CONFIG.lua`

---

## Overview — Two Distinct Scope Types

The mod handles two fundamentally different scope types with separate code paths:

| Type | Examples | Mechanism | Reticule |
|---|---|---|---|
| **PiP (magnified) scope** | x4scope, x8scope | SceneCaptureComponent2D → RenderTarget → Cylinder | ❌ None (unresolved) |
| **Reflex / red-dot sight** | goloscope, colimscope, deadeye_scope, margach_scope, colimscope_mini | Transparency material fix | ✅ Red sphere dot |

The two paths **mutually exclude each other** — `is_reflex_sight = true` skips PiP spawning.

---

## Part 1 — PiP Magnified Scope System

### 1.1 What It Does

The PiP system renders a secondary camera view (the scope's POV) onto a texture, then displays that texture on a flat cylinder placed inside the eyepiece of the scope mesh. When the player brings the scope to their eye (head within 15cm of the scope), the cylinder becomes visible — giving a see-through magnified view.

### 1.2 Components Involved

```
┌─────────────────────────────────────────────────────────┐
│  SceneCaptureComponent2D  (scope_controller.scene_capture_component)
│  • Attached to weapon mesh at "Muzzle" socket
│  • FOV = computed per-frame (Recalculate_FOV)
│  • bCaptureEveryFrame = 1
│  • bUseRayTracingIfEnabled = false
│  • Post-processing: motion blur / SSR / AO / bloom / lens flare / vignette all OFF
│  • Writes to → RenderTarget2D
└──────────────────────┬──────────────────────────────────┘
                       │ TextureTarget
                       ▼
┌─────────────────────────────────────────────────────────┐
│  RenderTarget2D  (scope_controller.render_target)
│  • Size: Config.scopeTextureSize × Config.scopeTextureSize (default 1024×1024)
│  • Format: 6 (RTF_RGBA16f — HDR colour)
│  • Created via uevrUtils.createRenderTarget2D()
└──────────────────────┬──────────────────────────────────┘
                       │ LinearColor texture param
                       ▼
┌─────────────────────────────────────────────────────────┐
│  Cylinder StaticMeshComponent  (scope_controller.scope_plane_component)
│  • Mesh: StaticMesh /Engine/BasicShapes/Cylinder.Cylinder
│  • Material: EmissiveMeshMaterial DMI ("scope_material")
│    - BlendMode = 7 (Opaque) — enforced every frame by reset_material_to_standard()
│    - "LinearColor" texture param = RenderTarget
│    - "Color" vec param = {R/G/B = Config.scopeBrightnessAmplifier (1.0), A=1.0}
│  • TranslucencySortPriority = 100
│  • Collision disabled
│  • Attached to scope mesh at "OpticCutoutSocket" socket (KeepRelative)
│  • Scale: {Config.scopeDiameter, Config.scopeDiameter, Config.cylinderTubeDepth}
│             (0.024, 0.024, 0.001 by default)
│  • Rotation: {0, 90, 90} relative
│  • Location: {Config.cylinderDepth, cylinderOffsetY, cylinderOffsetZ} relative
└─────────────────────────────────────────────────────────┘
```

### 1.3 Scope Mesh Detection

`GameState:get_scope_mesh(parent_mesh)` scans `parent_mesh.AttachChildren` (and grandchildren) for a `StaticMeshComponent` whose FName contains `"scope"`. It prefers a component that has an `OpticCutoutSocket` socket. Falls back to the first scope-named component found.

`GameState:get_all_scope_meshes(parent_mesh)` returns all scope-named children (used for applying material params to every scope piece).

**Key insight:** Scope attachments live on `WeaponInHandsMesh`, not on `WeaponData.WeaponMesh`. The code scans both.

### 1.4 Material Params Applied to Scope Meshes

On every weapon change and on the 1-second heartbeat, `attach_components_to_weapon()` calls:
```lua
mesh:SetScalarParameterValueOnMaterials("SightMaskScale", 0.0)
mesh:SetScalarParameterValueOnMaterials("Deactivate_RT", 0.0)
```
`SightMaskScale = 0.0` suppresses the game's own crosshair reticule (which would otherwise float in the scope view).  
`Deactivate_RT = 0.0` keeps the game's scope RT active (its value at 0 means "active" in the game shader).

### 1.5 Glass Hiding — `hide_scope_glass()`

The scope mesh has a glass eyepiece lens geometry. In VR this physically blocks the cylinder from view. The fix:

1. Find the `EmissiveMeshMaterial` asset and set `BlendMode = 2` (Translucent), `TwoSided = 0`, `MaterialDomain = 0`
2. Scan all scope mesh material slots
3. For each slot whose **parent material name contains "glass"**: create a DMI named `"ScopeGlassHideDMI"` from EmissiveMeshMaterial, set `Color = {0, 0, 0, 0}` (fully transparent)
4. Slots already carrying `"ScopeGlassHideDMI"` are skipped (idempotent)

This is called **after** the deferred GPU creation fires (not on the equip frame) and on weapon-swap via `glass_hide_applied` dirty flag.

### 1.6 The Full Equip-to-Render Flow

```
1. Weapon equipped (AnimScriptInstance changes)
   └→ Update() detects weapon_changed = true
       └→ spawn_scope() called
           └→ Check if scope is present on weapon
               • NO scope → pipDeferFrames = 0, return (no GPU work)
               • YES scope → arm countdown:
                   timeSinceSettle < 10s → pipDeferFrames = 300 (~3.3s at 90fps)
                   timeSinceSettle > 10s → pipDeferFrames = 30  (~0.33s at 90fps)

2. Per-frame ticker in Update() counts down pipDeferFrames
   • Countdown frozen while: warmupSphereDone=false OR GameState.inMenu=true

3. pipDeferFrames reaches 0 → DEFERRED FIRE:
   a. get_render_target()         → create RenderTarget2D (1024×1024 RGBA16f)
   b. spawn_scope_plane()         → create Cylinder SMC + EmissiveMeshMaterial DMI
   c. spawn_scene_capture_component() → create SCC (bCaptureEveryFrame=1)
   d. attach_components_to_weapon()   → attach SCC to Muzzle, cylinder to OpticCutoutSocket
   e. hide_scope_glass()          → hide glass lens with zero-colour DMI

4. Per-frame Update() thereafter:
   • update_scope_state() → distance gate (IsWithinActivationDistance)
   • IsWithinActivationDistance() → HMD distance to scope mesh
       < 15cm  → SetVisibility(true)  on cylinder + SCC
       ≥ 15cm  → SetVisibility(false) on cylinder + SCC
   • Recalculate_FOV() every 3 ticks when scope is active
```

### 1.7 FOV Calculation — `Recalculate_FOV()`

Two modes controlled by `Config.scopeExpandingFOV`:

**Fixed Content Mode** (default, `scopeExpandingFOV = false`):
```
disc_radius_cm = Config.scopeDiameter * 50.0  (0.024 × 50 = 1.2 UU)
ref_dist       = Config.scopeActivationDistance  (15.0 cm)
disc_fov_at_ref = atan(disc_radius_cm / ref_dist) × 2 × (180/π)
captured_fov   = disc_fov_at_ref × Config.scopeMagnifier  (× 0.7)
```
Effect: scope content is the same regardless of how close you lean in. Objects appear magnified as the disc physically fills more of your view.

**Expanding FOV Mode** (`scopeExpandingFOV = true`):
- Uses live HMD distance to scope cylinder each frame
- Closer = wider capture FOV = same apparent magnification but more of the world visible

### 1.8 Distance Activation Gate — `IsWithinActivationDistance()`

- Computes Euclidean distance between HMD controller position and scope mesh world location
- **Optimisation:** If scope was NOT active last tick, only checks every 10 ticks (10Hz) instead of every frame
- Threshold: `Config.scopeActivationDistance` (default 15.0 cm)
- Uses native scope mesh position (always world-space correct), NOT the cylinder (which returns relative-space coords)

### 1.9 Configuration Values

| Config key | Default | Description |
|---|---|---|
| `scopeTextureSize` | 1024 | RT resolution (square) |
| `scopeBrightnessAmplifier` | 1.0 | Color multiplier for cylinder material |
| `scopeDiameter` | 0.024 | Scale of cylinder X and Y (UE units) |
| `scopeMagnifier` | 0.7 | FOV multiplier (< 1.0 = magnified) |
| `cylinderDepth` | 0.001 | X offset of cylinder from socket |
| `cylinderOffsetY` | 0.0 | Y offset of cylinder |
| `cylinderOffsetZ` | 0.0 | Z offset of cylinder |
| `cylinderTubeDepth` | 0.001 | Z scale of cylinder (tube thickness) |
| `scopeActivationDistance` | 15.0 | Max cm from HMD to scope to activate |
| `scopeExpandingFOV` | false | Dynamic vs fixed FOV mode |
| `ocularLensLocation` | derived | Override for cylinder attachment offset |

---

## Part 2 — Reflex / Red-Dot Sight System

### 2.1 What It Does

Reflex sights are transparent-glass sights that the player looks *through*. The game renders a reticule via `SightMaskScale` on their materials. In VR the lens glass can be opaque or tinted. The fix makes the lens transparent so the red dot sphere behind it is visible.

### 2.2 Scope Detection — `scan_and_fix_materials()`

Scans `WeaponInHandsMesh` children and grandchildren, then falls back to `WeaponData.WeaponMesh`. Detects by StaticMesh asset name (lowercased):

| Pattern | Min material slot index | Shape |
|---|---|---|
| `goloscope` | 2 | rectangle |
| `colimscope_mini` | 1 | ellipse |
| `colimscope` | 2 | rectangle |
| `deadeye_scope` | 1 | rectangle |
| `margach_scope` | 2 | ellipse |

When detected: `is_reflex_sight = true`, `scope_mesh = this_mesh`.

**Gate:** Only runs `apply_transparency_fix()` when the scope component address changes (`transparency_fix_applied_addr`). Quick re-scans on the heartbeat just re-flag without repeating the expensive material calls.

### 2.3 Transparency Fix — `apply_transparency_fix()`

For each material slot from `min_material_index` to `num_materials - 1`:
1. Find `EmissiveMeshMaterial` and set `BlendMode = 2` (Translucent), `TwoSided = 0`, `MaterialDomain = 0`
2. Create a DMI named `"ScopeFixDMI_N"` where N is the slot index
3. Set `Color = {0, 0, 0, 0}` (fully invisible)

Also calls `mesh:SetCastShadow(false)` and `mesh:SetRenderCustomDepth(false)`.

The transparent lens allows the red dot sphere positioned behind it to be seen.

### 2.4 Red Dot Sphere — `get_or_create_reticule_component()`

A small sphere `StaticMeshComponent` is created:
- **Mesh:** `StaticMesh /Engine/EngineMeshes/Sphere.Sphere`
- **Material:** `Widget3DPassThrough` with `BlendMode = 1` (Additive)
- **Color:** Set on all possible parameter names: `EmissiveColor`, `BaseColor`, `Color`, `Tint`, `TintColor`, `LinearColor`, `Emissive`, `TintColorAndOpacity`  
  → `R = Config.redDotBrightness (150.0)`, G=0, B=0, A=1 (bright red, additive)
- **Scale:** `{Config.redDotScaleX, redDotScaleY, redDotScaleZ}` (default 0.007 each)
- **BoundsScale:** 10 (prevents frustum culling when partially visible)
- **Collision:** disabled

### 2.5 Parallax Correction — `UpdateParallaxCorrection()`

Called every frame when a reflex sight is active. Moves the red dot to the **exact position where the bore axis intersects the glass plane** from the HMD's current eye position. This makes the sight parallax-free.

**Algorithm:**
1. Get HMD eye position (controller 2)
2. Get scope mesh world position (glass plane anchor)
3. Get scope mesh forward axis in world space (bore direction)
4. Ray-plane intersection: `t = (sight_pos - eye_pos) · bore_fwd`
5. Hit point = `eye_pos + bore_fwd × t`
6. Express hit point in scope component local space (inverse quaternion rotation)
7. **Aperture cull:** If hit point is outside the glass aperture (ellipse or rectangle depending on scope type), hide the dot
8. Apply: X = `Config.redDotOffsetX` (bore depth fine-tune), Y/Z = intersection coords + per-profile offset

### 2.6 Aperture Culling

When the HMD is not looking through the glass (eye outside the aperture), the dot is hidden. Shape and aperture size are per-scope:

```lua
local SCOPE_SHAPES = {
    { "colimscope_mini", "ellipse"    },
    { "colimscope",      "rectangle"  },
    { "deadeye_scope",   "rectangle"  },
    { "goloscope",       "rectangle"  },
    { "margach_scope",   "ellipse"    },
}
```

Aperture semi-axes: `Config.redDotApertureY` / `redDotApertureZ` (default 5.0 UU each).  
Per-scope profiles in `Config.redDotProfiles[scopeName]` override these.

---

## Part 3 — Crash Prevention System

Three layered mechanisms ensure GPU resource creation never crashes:

### 3.1 Safe API Paths

All GPU resources created via `uevrUtils.*` functions which use UEVR's safe internal `uevr.api` path — NOT Kismet or `AddComponentByClass`:

| Resource | Safe creation call |
|---|---|
| RenderTarget | `uevrUtils.createRenderTarget2D({width, height, format=6})` |
| Cylinder SMC | `uevrUtils.createStaticMeshComponent("StaticMesh /Engine/BasicShapes/Cylinder.Cylinder", {...})` |
| SCC | `uevrUtils.createSceneCaptureComponent({visible=false, collisionEnabled=false})` |

### 3.2 Deferred Creation (30 / 300 frame countdown)

**No GPU work happens synchronously on weapon equip.** `spawn_scope()` only sets `pipDeferFrames`. The per-frame ticker in `Update()` does the actual creation when the countdown fires:

- `timeSinceSettle < 10s` → **300 frames** (~3.3s at 90fps) to outlast the D3D12 PSO recompilation window
- `timeSinceSettle ≥ 10s` → **30 frames** (~0.33s) for mid-session equips
- Countdown **frozen** while: `warmupSphereDone = false` OR `GameState.inMenu = true`

### 3.3 Warmup Sphere + Hook-Keeper SCC

On every pawn-ready event after a level load:

**Step A — Warmup Sphere:**
- Tiny `Sphere.Sphere` SMC spawned VISIBLE with Translucent EmissiveMeshMaterial
- Exercises `FScene::AddPrimitive` → populates null `FD3D12PipelineState*` in UEVR hook chain
- Also compiles the Translucent PSO that `spawn_scope_plane()` needs
- Scaled to `0.0001` (invisible to player)
- **Never destroyed** — kept alive as permanent hook-keeper to prevent UEVR's SMC vtable hook chain from dangling
- After 2 ticks: `EmissiveMeshMaterial` restored to `BlendMode=7`, `warmupSphereDone = true`

**Step B — Warmup SCC:**
- 64×64 RenderTarget2D (`warmupRT`) created
- `SceneCaptureComponent2D` with `bCaptureEveryFrame=0` (`warmupSCC`) created
- Initialises UEVR's SCC hook chain before the real scope SCC is created
- Stored in module-level `warmupSCC`/`warmupRT` — **separate** from `scope_controller.scene_capture_component` so real SCC is always created fresh

### 3.4 Scope-Presence Guard

`spawn_scope()` returns immediately (zero GPU work) if no scope mesh is found on the equipped weapon — prevents spurious GPU registrations when equipping pistols, shotguns, grenades, etc.

---

## Part 4 — Lifecycle Events

### On Level Change (`IsLevelChanged()` detects `PersistentLevel` swap)
1. `lastLevelChangeTime` stamped (pessimistic, at transition start)
2. `warmupSphereDone = false` — gate re-armed
3. `warmupSphereActor` destroyed
4. `scope_controller:Reset()` — all components nilled, PiP state cleared

### On Pawn Ready (first valid pawn after level change)
1. `lastLevelChangeTime` re-stamped (definitive — level fully loaded)
2. `pipDeferFrames = 0` — discard any countdown started before pawn was ready
3. Warmup sphere spawned
4. After 2 ticks: warmup SCC + RT created, `warmupSphereDone = true`

### On Script Reset (`on_script_reset` callback)
1. `scope_controller:Reset()` + `ResetStatic()` + `InitStatic()`
2. `warmupSphereActor = nil` (Lua ref dropped; actor stays alive in engine)
3. `warmupSphereDone = true` (mid-session reload: assume warm)
4. `warmupSCC/RT = nil` (Lua refs dropped)

### On Weapon Change (detected via `AnimScriptInstance` comparison)
1. Clear `transparency_fix_applied_addr`, `heartbeat_rescan_tick`, `pipDeferFrames`, `glass_hide_applied`
2. If new weapon has no scope: destroy lingering cylinder + SCC
3. `spawn_scope()` → arm countdown
4. `attach_components_to_weapon()` → scan materials, attach components
5. `material_fix_retry_timer = 60` (for PiP scopes) or `0` (for reflex sights)

### Per-Second Heartbeat (inside `update_scope_state()`)
- If `is_reflex_sight = true` AND `scope_mesh` still valid: skip (address-gated)
- Otherwise: re-run `attach_components_to_weapon()` to catch hot-swap attachments
- Safety re-scan forced every 30 seconds regardless

---

## Part 5 — State Variables Summary

| Variable | Purpose |
|---|---|
| `scope_plane_component` | Cylinder SMC showing RT |
| `scene_capture_component` | SCC writing to RT |
| `render_target` | RT texture |
| `scope_mesh` | Detected scope SMC on weapon |
| `scope_material` | DMI on cylinder |
| `current_weapon` | Last seen weapon mesh (change detection) |
| `is_reflex_sight` | true = reflex path active, false = PiP path |
| `tracked_main_mesh_addr` | Address of detected scope (swap detection) |
| `pipDeferFrames` | Countdown to GPU creation |
| `glass_hide_applied` | Dirty flag for glass hide |
| `transparency_fix_applied_addr` | Address gate for reflex transparency fix |
| `last_activation_result` | Cached distance gate result |
| `reticule_mesh_component` | Red dot sphere SMC (reflex only) |
| `reticule_material` | DMI on red dot sphere |
| `reticule_visible` | Cached visibility state (dirty check) |
| `warmupSphereDone` | Module-level gate: warmup complete |
| `warmupSphereActor` | Module-level hook-keeper sphere actor |
| `warmupSCC` / `warmupRT` | Module-level hook-keeper SCC + RT |

---

## Part 6 — Known Limitations / Open Problems

### PiP Scope Reticule — UNRESOLVED
The game's crosshair is suppressed (`SightMaskScale = 0.0`). No replacement reticule exists. Every approach attempted has either:
- Done nothing (wrong material parameters, wrong slot depth)
- Rendered as an opaque disc blocking the scope view (`EmissiveMeshMaterial` forced Opaque by `reset_material_to_standard()`)
- Crashed the engine (`_02_mark` on a cylinder, `CachedExpressionData` access)

The scope view renders cleanly but has no crosshair.

### `reset_material_to_standard()` Interference
Every frame (via `update_scope_state` → `scan_and_fix_materials` fallback path), `EmissiveMeshMaterial` is forced to `BlendMode=7` (Opaque). Any separate Translucent overlay using this material is immediately reverted. Any reticule solution must use a **different** material — not EmissiveMeshMaterial.

### Glass Hide Scope Only
`hide_scope_glass()` only hides slots whose parent material name contains `"glass"`. If the game updates slot materials or if a scope has non-standard naming, the glass may not be hidden and will block the cylinder.
