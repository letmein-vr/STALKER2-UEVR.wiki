# S.T.A.L.K.E.R. 2 VR Manual Reload Animation Analysis

This document provides a comprehensive technical breakdown of how the Physical Manual Reload (PTM) system in the S.T.A.L.K.E.R. 2 UEVR mod interacts with and manipulates Unreal Engine 5 animations to achieve physical reloads.

## 1. The Dual-Mesh Architecture

The reload system must manage two separate skeletal meshes simultaneously:
1. **The Character Mesh (`charMesh`):** Accessed via `pawn.Mesh`. This mesh handles the first-person arms and hands. The reload `AnimMontage` is played on this mesh's `AnimScriptInstance`.
2. **The Weapon Mesh (`weaponMesh`):** Accessed via the weapon data on the character's AnimBP (`pawn.Mesh.AnimScriptInstance.WeaponData.WeaponMesh`). This mesh handles the gun's moving parts (bolt, charging handle, mag release).

## 2. Animation Triggering (`Montage_Play`)

When the player physically inserts the proxy magazine into the weapon's socket (distance < `12.0` cm), the system must tell the game that a reload has occurred.

- **The Call:** The script uses UEVR's blueprint execution bridge to call `Montage_Play` natively on the character's `AnimScriptInstance`:
  ```lua
  plugin.executeFunction(charAnimInst, "Montage_Play", montageToPlay, 1.0)
  ```
- **Montage Selection:** The system heavily prefers the **Tactical Reload** montage (e.g., `MG_fp_ak74_reload_tactical`). This is the animation the native game plays when reloading a partially full weapon. It is preferred because it is the shortest animation path that still fires the required `AnimNotify` to replenish ammo.
- **Dynamic Discovery & Demand Loading:** If the specific montage is not loaded into memory (`GUObjectArray`) yet, the script employs several fallback methods:
  - **AnimBP Property Read:** It reads fields directly from the active AnimBP (e.g., `charAnimInst.ReloadMontage`, `charAnimInst.ReloadTacticalMontage`).
  - **Ghost-Play Demand Load:** It attempts to issue a `Montage_Play` at `0.001x` speed specifically to force the UE5 streaming engine to load the animation package into memory, then immediately stops it (`Montage_Stop`).
  - **Kismet Loading:** It attempts to force load the asset via `uevrUtils.getLoadedAsset`.

## 3. Pausing and Freezing Animations (`bPauseAnims`)

Because the player is manually performing the reload gestures at their own physical speed, the native animations must be suppressed so they don't override or desync with the player's actions.

- **Weapon Mesh Freezing:** 
  Every tick where the manual reload state machine is NOT idle (`currentState ~= STATE_IDLE`), the script forces:
  ```lua
  weaponMesh.bPauseAnims = true
  ```
  This ensures the weapon's bolt and internal mechanisms freeze exactly as they are while the player is holding the ejected mag.
- **Auto-Reload Interception:**
  If the weapon runs completely dry, the game engine will automatically attempt to play an empty-clip reload montage. The script intercepts this by forcing `charMesh.bPauseAnims = true`, freezing the native arm animations mid-air so the player retains physical control over the reload flow.

## 4. The 100x Fast-Forwarding Technique (`GlobalAnimRateScale`)

The core challenge of physical reloads in UE5 is that ammo replenishment is tied to an animation timeline event, not a simple function call. 

- **The `AnimNotify_WeaponAction`:** 
  The engine only gives the player bullets when the animation timeline crosses a specific `AnimNotify` marker (usually midway through the reload animation).
- **The Solution:**
  When the player inserts the physical mag, they expect ammo instantly. To achieve this, the script plays the native montage but artificially accelerates the timeline by 100x speed.
  
### The Execution Flow:
1. **Tick 0 (Insert):** 
   - `charMesh.GlobalAnimRateScale = 1.0` (ensure normal speed to start).
   - `Montage_Play` is called.
   - The fast-forward is *deferred* to the next tick (`charAnimFastForwardPending = charMesh`). 
   - *Why?* If the speed is 100x on the exact tick the montage starts, UE5 will skip the first frame evaluation, causing the `AnimNotify` to be entirely dropped/missed.
2. **Tick 1 (Fast-Forward):**
   - `charMesh.GlobalAnimRateScale = 100.0`
   - `weaponMesh.bPauseAnims = false` (unfreeze the weapon)
   - `weaponMesh.GlobalAnimRateScale = 100.0`
   - The montage blasts through the timeline in a fraction of a frame, hitting the `AnimNotify_WeaponAction` and instantly giving the player ammo.
3. **Tick +0.15s (Reset):**
   - Both rate scales are restored to `1.0`. 
   - *Why the delay?* UE5's animation system is multithreaded. If the rate is reset to `1.0` on the immediate next tick, the worker threads evaluating the animation timeline often miss the `100.0` spike entirely. The `0.15s` delay guarantees the Anim Thread sees the fast-forward state and processes the notify.

## Summary

The entire system is a complex state machine designed to **pause** the visual aspects of the native animation (so the VR hands/proxy meshes drive the visuals) while **accelerating** the logical aspects of the animation (so the native `AnimNotify` triggers instantly upon physical insertion).
