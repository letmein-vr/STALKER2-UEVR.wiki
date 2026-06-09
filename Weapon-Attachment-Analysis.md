# Weapon Attachment Analysis

## Overview — Two Parallel Systems

There are **two completely separate systems** at work. The first analysis only found the secondary one:

### System 1: `UEVR_UObjectHook` Motion Controller State — **THE PRIMARY MECHANISM**
`Base/basic.lua` registers the **weapon mesh itself** with UEVR's `UEVR_UObjectHook` and assigns it to the right controller's tracking. UEVR then directly drives the weapon mesh's world transform to match the right controller's real-world position + rotation every frame. This is the core VR weapon tracking — the weapon *is* the controller from UEVR's perspective.

### System 2: VR Hand `PoseableMeshComponent` Attachment — **SECONDARY / VISUAL LAYER**
`libs/hands.lua` creates a `PoseableMeshComponent` copy of the pawn's arm mesh and attaches it to a socket on the weapon mesh. This provides the visible VR hand model that appears to grip the weapon. The hand *follows* the weapon, not the other way around.

---

## System 1 Deep Dive: `UEVR_UObjectHook` Weapon Binding (`Base/basic.lua`)

This runs inside `on_post_calculate_stereo_view_offset` — a callback that fires per-frame during UEVR's stereoscopic view calculation:

```lua
-- Base/basic.lua L174-176
UEVR_UObjectHook.get_or_add_motion_controller_state(weapon_mesh):set_hand(virtualGunstock and 2 or Config.dominantHand)
UEVR_UObjectHook.get_or_add_motion_controller_state(weapon_mesh):set_location_offset(lossy_offset)
UEVR_UObjectHook.get_or_add_motion_controller_state(weapon_mesh):set_permanent(true)
```

**What this does:**
- `get_or_add_motion_controller_state(weapon_mesh)` — registers the weapon mesh with UEVR's object hook system. UEVR will now override its world transform every frame.
- `set_hand(1)` — binds it to hand index 1 = **right controller** (or 2 = HMD for virtual gunstock/ADS mode).
- `set_location_offset(lossy_offset)` — applies a calculated positional offset so the grip point of the weapon aligns correctly with the controller's position (not the weapon origin).
- `set_permanent(true)` — persists the binding across frames.

This call happens **every frame** inside `on_post_calculate_stereo_view_offset`. The weapon mesh's world transform is continuously overridden by the controller pose + offset.

### How the Offset is Calculated

The offset is computed in `update_weapon_offset()` ([basic.lua L133](file:///C:/Users/xaero/AppData/Roaming/UnrealVRMod/Stalker2-Win64-Shipping/scripts/Base/basic.lua#L133)):

**Normal mode:**
```lua
local parent_transform = weapon_mesh:GetSocketTransform(weapon_mesh.AttachSocketName, 0)
local child_transform  = weapon_mesh:GetSocketTransform("jnt_offset", 0)
local offset_transform = kismet_math_library:MakeRelativeTransform(child_transform, parent_transform)
offset = offset_transform.Translation
```

**Virtual Gunstock / ADS mode** (scope near eye):
```lua
local child_transform  = scope_mesh:GetSocketTransform("OpticCutoutSocket", 0)
-- OR fallback: weapon_mesh:GetSocketTransform("AimSocket", 0)
offset.x = offset.x - 3.5
```

The coordinate system remapping from UE to UEVR:
```lua
-- UE  → UEVR: X→Z, Y→-X, Z→-Y
local lossy_offset = Vector3f.new(offset.y, offset.z + VertDiff, -offset.x)
```

`VertDiff` is the **recoil offset** — computed from gun firing state changes in `on_early_calculate_stereo_view_offset`.

### Key Socket: `jnt_offset`
The socket `"jnt_offset"` on the weapon mesh defines the **grip reference point**. The offset tells UEVR how far from the weapon mesh origin the right controller should be positioned — effectively snapping the controller location to where the hand physically grips the gun.

### Virtual Gunstock
When `Config.virtualGunstock = true` AND a scope is active, the hand index switches from `Config.dominantHand` (right=1) to `2` (HMD). This makes the weapon follow the **head** instead of the right controller during ADS, implementing a virtual gunstock where the rifle "locks" to your cheek.

---

## System 1b: Second MotionControllerActors System (`gestures/motioncontrolleractors.lua`)

This is a **parallel, independent** set of motion controller actors created by the gestures system. Used by mag_reload and zone-detection (HolsterScript):

```lua
-- motioncontrolleractors.lua L155-157
self.left_hand_component  = uevr.api:add_component_by_class(self.left_hand_actor,  motion_controller_component_c)
self.right_hand_component = uevr.api:add_component_by_class(self.right_hand_actor, motion_controller_component_c)
self.hmd_component        = uevr.api:add_component_by_class(self.hmd_actor,        scene_component_c)
-- HMD registered manually:
UEVR_UObjectHook.get_or_add_motion_controller_state(self.hmd_component):set_hand(2)
```

These are the `motionControllerActors.left_hand_component` / `.right_hand_component` globals used in:
- `mag_reload.init(pawn, motionControllerActors.left_hand_component)` — physical reload collision zones
- `HolsterScript.lua` — uses `right_hand_component`, `left_hand_component`, `hmd_component` (globals populated by `Trackers.lua`) for body zone haptics and holster detection

---

## System 1c: UObjectHook Property Pin (`uobjecthook/11603347258800647322_props.json`)

```json
{
  "path": ["Acknowledged Pawn","Properties","Mesh","Properties","AnimScriptInstance","Properties","WeaponData","Properties","AimingData"],
  "properties": [{"data": 0, "name": "bAiming"}],
  "type": "properties"
}
```

This is **not** a weapon attachment. It is a persistent UEVR property override that forces `bAiming = false` (0) on the pawn's animation blueprint `WeaponData.AimingData`. This prevents the game's native ADS transition animation from playing (which would fight against the VR controller-driven weapon transform).

---

## System 2 Deep Dive: VR Hand PoseableMesh (`libs/controllers.lua` + `libs/hands.lua`)

### Controller Infrastructure (`Base/Trackers/Trackers.lua` → `libs/controllers.lua`)

`Trackers.lua` (required by `Base/basic.lua` and `Base/HolsterScript.lua`) initialises the global `right_hand_component`, `left_hand_component`, `hmd_component` pointers and keeps them live every tick:

```lua
-- Trackers.lua L19-21
left_hand_component  = controllers.getController(0)
right_hand_component = controllers.getController(1)
hmd_component        = controllers.getController(2)
```

These are `MotionControllerComponent` instances — they track the physical controller pose but are **not the weapon mesh**.

### VR Hand Creation (`hands_parameters.json` → `libs/hands.lua`)

`tryAutoCreateHands()` reads `hands_parameters.json` every second and calls `M.createFromConfig()` which creates a `PoseableMeshComponent` cloned from the pawn's arm skeleton. Idle state:
```lua
controllers.attachComponentToController(hand, component)
-- → component:K2_AttachTo(motionControllerComponent, fname(""), 0, false)
```

### Weapon Equip → Hand Follows Weapon (`Entry.lua` L981)

```lua
hands.attachHandToMesh(Config.dominantHand, currentWeaponMesh, Config.weaponSocketName, ...)
-- → component:DetachFromParent(true, true)
-- → component:K2_AttachTo(weaponMesh, fname("S_Hand_R"), SnapToTarget=2, true)
-- → K2_SetRelativeRotation / K2_SetRelativeLocation (user-tunable offsets)
-- → SetWorldScale3D({1,1,1})
```

Because the weapon mesh is **already being moved by System 1** (UObjectHook), the hand that's attached to the weapon socket automatically follows too.

### Left Hand / Support Grip (`Entry.lua` L1404)

During reload, two-handing, or mag montage:
```lua
hands.attachHandToMesh(supportHand, weaponMesh, Config.reloadSocketName or "jnt_l_hand", ...)
```
Default left-hand socket: **`jnt_l_hand`**

### Montage Override — Both Hands to Pawn Skeleton (`Entry.lua` L1194)

When a montage is active (consumption, ladder, etc.):
```lua
hands.attachHandToMesh(0, pawn.Mesh, "jnt_l_ik_hand", leftRot, leftLoc)
hands.attachHandToMesh(1, pawn.Mesh, "jnt_r_ik_hand", rightRot, rightLoc)
```
Weapon mod montage overrides left socket to `"jnt_l_weapon"`.

---

## System 1 vs System 2 — Which Does What

| What | System 1 (UObjectHook) | System 2 (PoseableMesh) |
|---|---|---|
| **Moves weapon mesh in 3D world** | ✅ Yes — every frame | ❌ No |
| **Makes weapon follow controller** | ✅ Yes — direct transform override | ❌ No |
| **Provides visible hand model** | ❌ No | ✅ Yes |
| **Socket used** | `jnt_offset` (grip reference point) | `S_Hand_R` (hand attach point) |
| **Controller binding** | `set_hand(dominantHand)` | `K2_AttachTo(motionControllerComponent)` |
| **File** | `Base/basic.lua` | `libs/hands.lua` + `Entry.lua` |
| **Callback** | `on_post_calculate_stereo_view_offset` | `on_pre_engine_tick` (weapon change events) |

---

## Suppression Conditions

| Condition | Effect on System 1 | Effect on System 2 |
|---|---|---|
| `_G.SuppressItemAttachment` | ❌ No effect | Skips detector attach |
| Climbing / Guitar / Consumption montage | ❌ Weapon still follows controller | Hands redirect to `pawn.Mesh` IK sockets |
| Menu / Inventory open | VR_AimMethod → 0 (Game aim) | No change to attachment |
| Weapon unequipped | `update_weapon_offset()` not called (no `equipped_weapon`) | Hand returns to controller |
| Virtual Gunstock + Scope active | `set_hand(2)` → weapon follows HMD | No change |

---

## Key Config Variables

| Variable | Default | Purpose |
|---|---|---|
| `Config.dominantHand` | `1` (Right) | UObjectHook hand index + hand component hand |
| `Config.virtualGunstock` | `true` | Switch to HMD aim during ADS scope |
| `Config.weaponSocketName` | `"S_Hand_R"` | PoseableMesh socket on weapon (System 2) |
| `Config.weaponHandRotation` | `{0,0,0}` | Rotation offset for VR hand at socket |
| `Config.weaponHandLocation` | `{0,0,0}` | Location offset for VR hand at socket |
| `Config.reloadSocketName` | `"jnt_l_hand"` | Left hand socket during reload |
| `Config.reloadHandRotation` | `{-1.5, 0.6, -180.2}` | Left hand rotation during reload |

---

## Key Sockets Summary

| Socket | Mesh | Used By | Purpose |
|---|---|---|---|
| `jnt_offset` | Weapon | System 1 (UObjectHook) | Grip reference — offsets weapon to controller |
| `S_Hand_R` | Weapon | System 2 (PoseableMesh) | Right VR hand attachment point |
| `jnt_l_hand` | Weapon | System 2 (PoseableMesh) | Left VR hand attachment during reload |
| `AimSocket` | Weapon | System 1 (virtual gunstock fallback) | Fallback when no scope present |
| `OpticCutoutSocket` | Scope | System 1 (virtual gunstock) | Scope eye alignment point |
| `jnt_l_ik_hand` | Pawn.Mesh | System 2 (montage override) | Left hand IK target during montages |
| `jnt_r_ik_hand` | Pawn.Mesh | System 2 (montage override) | Right hand IK target during montages |
| `jnt_l_weapon` | Pawn.Mesh | System 2 (weapon mod montage) | Left hand during silencer/sight install |
