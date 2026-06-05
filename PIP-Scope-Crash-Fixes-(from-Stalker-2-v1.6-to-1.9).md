# How We Fixed Scope PiP Crashing

## The Crash

**Crash signature:** Access violation at `0x000000000000000c` — a null `FD3D12PipelineState*` dereference in UEVR's `FFakeStereoRenderingHook` render thread.

**Root cause:** When a new GPU primitive (StaticMeshComponent, SceneCaptureComponent2D, or RenderTarget) is registered with the render scene as the **first new primitive after a level load**, UEVR's hook chain contains a stale null pointer. Registering any GPU resource while the hook chain is in this state causes the crash.

**Baseline that crashed:** `0. GITHUB/Hands Only/1.4/scripts/Base/scope.lua` (63 KB, 1,350 lines)

**Current fixed version:** `scripts/Base/scope.lua` (89 KB, 1,753 lines)

---

## Fix 1 — Safe GPU Creation API

The old code used UE Kismet and `AddComponentByClass` to create GPU resources. These paths trigger D3D12 PSO recompilation that races with UEVR's `FFakeStereoRenderingHook`.

| Resource | 1.4 (crashing) | Current (fixed) |
|---|---|---|
| Render Target | `self.Kismet:CreateRenderTarget2D(world, ...)` | `uevrUtils.createRenderTarget2D({...})` |
| Cylinder SMC | `scope_actor:AddComponentByClass(staic_mesh_component_c, ...)` | `uevrUtils.createStaticMeshComponent(...)` |
| SceneCaptureComponent2D | `scope_actor:AddComponentByClass(scene_capture_component_c, ...)` | `uevrUtils.createSceneCaptureComponent(...)` |

The `uevrUtils.*` paths go through UEVR's own safe internal API (`uevr.api`) and do **not** trigger PSO recompilation. This alone is a necessary condition, but not sufficient on its own — the deferred creation timing fix is also required.

---

## Fix 2 — Deferred GPU Creation (Most Important Fix)

### 1.4 behaviour (crashing)
`spawn_scope()` creates the RT, cylinder, and SCC **synchronously on the weapon-equip frame**:

```lua
-- 1.4 spawn_scope(): everything created immediately on equip
local rt = self:get_render_target(world)         -- GPU work: NOW
self:spawn_scope_plane(world, nil, pawn_pos, rt)  -- GPU work: NOW
self:spawn_scene_capture_component(...)           -- GPU work: NOW
```

This is fatal on the first equip after a level load — the UEVR hook chain is still unstable.

### Current behaviour (fixed)
`spawn_scope()` **only arms a countdown counter**. All GPU work is deferred to the per-frame ticker in `Update()`:

```lua
-- Current spawn_scope(): arms countdown only, no GPU work
self.pipDeferFrames = deferFrames  -- 300 at level load, 30 otherwise
return  -- no GPU resources created here
```

The per-frame ticker in `Update()` counts down and only creates resources once:
- The warmup sphere is done (`warmupSphereDone = true`)
- The world is not frozen (not in menu/loading)
- The countdown reaches zero

```lua
-- Update() deferred fire block:
if self.pipDeferFrames <= 0 then
    self:spawn_scope_plane(...)            -- safe: hook chain ready
    self:spawn_scene_capture_component(...)
    self:attach_components_to_weapon(...)
    self:hide_scope_glass(...)
end
```

**Defer timing:**
- `300 frames` (~3.3s at 90fps) on first equip within 10 seconds of a level load
- `30 frames` (~0.33s) on subsequent equips mid-session
- Countdown is **blocked** (frozen) until the warmup sphere completes

---

## Fix 3 — Warmup Sphere + Hook-Keeper SCC

**1.4:** Nothing. No warmup at all. The cylinder's `CreateDynamicMaterialInstance` call was the first ever `FScene::AddPrimitive` after a level load → crash.

**Current:** On every pawn-ready event after a level load, a multi-step warmup sequence runs:

### Step A — Warmup Sphere
A tiny `StaticMeshComponent` (Sphere mesh) is spawned **visible** with `EmissiveMeshMaterial` in `BlendMode=2` (Translucent):
- This calls `FScene::AddPrimitive` and populates the null `FD3D12PipelineState*` in UEVR's hook chain
- It also compiles the Translucent D3D12 PSO that `spawn_scope_plane()` needs later when it calls `CreateDynamicMaterialInstance`
- The sphere is scaled to `0.0001` so the player never sees it

### Step B — Sphere is kept alive permanently (hook-keeper)
After 2 ticks, `EmissiveMeshMaterial` is restored to `BlendMode=7`, but **the sphere actor is never destroyed**:

> UEVR hooks StaticMeshComponent vtables per-instance. Destroying the sphere leaves a dangling pointer in UEVR's hook chain. When the game later registers the PIP scope's own SMC, UEVR traverses the broken chain → crash at 0x0C.

This is why the reflex sight reticule sphere accidentally fixed crashes before — it stayed alive.

### Step C — Warmup SCC + RT (hook-keeper)
Immediately after the sphere warmup completes, a second hook-keeper is created:
- A 64×64 RenderTarget2D (`warmupRT`)
- A `SceneCaptureComponent2D` with `bCaptureEveryFrame=0` (`warmupSCC`)

This initialises the UEVR SCC hook chain **before** the real scope SCC is created. Stored in `warmupSCC`/`warmupRT` — separate from `scope_controller.scene_capture_component` — so the real scope SCC is always created fresh.

---

## Fix 4 — Scope-Presence Guard in `spawn_scope()`

**1.4:** `spawn_scope()` always proceeds to create GPU resources regardless of whether a scope is actually attached to the weapon. Every pistol/shotgun equip could trigger GPU resource creation.

**Current:** `spawn_scope()` checks for a scope mesh first, and **returns early with zero GPU work** if none is found:

```lua
local scope_present = (GameState:get_scope_mesh(weapon_mesh_for_check) ~= nil)
-- also checks WeaponInHandsMesh...
if not scope_present then
    self.pipDeferFrames = 0
    return  -- bail: no scope, no GPU work
end
```

This prevents spurious GPU registrations on scopeless weapon equips.

---

## Fix Summary

| Fix | 1.4 (crashing) | Current (fixed) |
|---|---|---|
| RT/SCC/cylinder creation API | ❌ Kismet + AddComponentByClass | ✅ uevrUtils.* safe paths |
| GPU creation timing | ❌ Synchronous on weapon-equip frame | ✅ Deferred 30–300 frames via per-frame ticker |
| Warmup sphere (primes FScene + PSO) | ❌ None | ✅ Spawned on pawn-ready, kept alive permanently |
| Warmup SCC + RT (primes SCC hook chain) | ❌ None | ✅ 64×64 hook-keeper created after sphere warmup |
| Scope-presence guard | ❌ Always creates GPU resources | ✅ Bails out if no scope attached |

> [!IMPORTANT]
> All five changes are required together. The safe API paths alone are not sufficient — creating via `uevrUtils.*` on the equip frame without the defer still crashes. The defer alone without the warmup sphere also crashes (the hook chain is still null on first primitive).
