# S.T.A.L.K.E.R. 2 VR: Full Physical Manual Reload System Analysis

The Physical Manual Reload (PTM) system in the Stalker 2 UEVR mod is a highly complex interception layer. It converts standard reloads into a fully physical, spatial state machine while deceiving the underlying UE5 engine into processing the ammo replenishment.

This document breaks down the entire architecture across its five primary domains: State Management, Input & Spatial Triggers, Visual Proxies, Animation Control, and Profile Data.

---

## 1. The Core State Machine & Flow

The reload sequence is governed by a strict, linear state machine evaluated every tick (`M.on_pre_engine_tick`) and on input events (`M.on_xinput_get_state`).

*   **`STATE_IDLE` (0):** 
    Normal gameplay. The native weapon mag is visible.
*   **`STATE_EJECT_HOLD` (1):** 
    Triggered when the player manually grabs the native magazine (Left Grip + spatial overlap). The native mag meshes are hidden, and an "empty" proxy mag is spawned attached to the player's left hand. The player must hold the left grip.
*   **`STATE_DROPPING_EMPTY` (2):** 
    Triggered ONLY via auto-reload interception (when the weapon runs dry and the game forces a reload). A proxy is spawned at the weapon's mag socket and falls kinematically (gravity simulated at 980 cm/s² via `K2_SetWorldLocation`) until it drops 120cm below the player, at which point it is destroyed and the state advances to `STATE_DROPPED`.
*   **`STATE_DROPPED` (3):** 
    The empty mag is gone (either destroyed manually by releasing grip in `EJECT_HOLD`, or hitting the floor via `DROPPING_EMPTY`). The player's left hand is free. The system waits for the player to reach into their designated "hip zone" and press the grip button.
*   **`STATE_HIP_HOLD` (4):** 
    Triggered when gripping in the hip zone. A new "full" proxy mag is spawned in the player's left hand.
    *   **Release far from socket:** Proxy is destroyed, returns to `STATE_DROPPED`.
    *   **Release near socket (< 12cm):** Triggers the `INSERT` sequence, completing the reload.

---

## 2. Input Interception & Spatial Triggers

The system does not use button presses (like X or B) to trigger reloads. Instead, it relies entirely on spatial overlap checks combined with the left grip button, managed in `on_xinput_get_state`.

*   **Manual Eject (Grip + Mag Overlap):** 
    If the player presses the left grip while their left hand overlaps the weapon's magazine (`magReload.isHandOverlappingMag()`), the state instantly transitions to `STATE_EJECT_HOLD`. The grip input is suppressed (`~GRIP_BUTTON`) so it doesn't leak into the game engine.
*   **Manual Drop (Grip Release):** 
    When the player releases the grip while holding the ejected mag (`EJECT_HOLD`), the proxy is **destroyed instantly in the hand** (it does not fall to the floor). The state transitions to `STATE_DROPPED`.
*   **Auto-Reload Intercept (Empty Clip):** 
    If the weapon runs dry and the player pulls the trigger, the game natively attempts to auto-reload. The system detects this by watching for specific empty-clip montages beginning to play on the character. It immediately intercepts this by pausing the character's animation (`charMesh.bPauseAnims = true`) and forcing the state to `STATE_DROPPING_EMPTY`. The proxy mag drops to the floor automatically.
*   **Grab New Mag (Grip + Hip Overlap):** 
    When the player's hand enters the left hip zone (`handInHipZone = true`) and they press the left grip, a new mag is spawned in hand (`STATE_HIP_HOLD`).

---

## 3. The Visual Proxy System (Smoke & Mirrors)

Because the native reload animation is suppressed/paused, the visual illusion of moving a magazine relies entirely on proxy meshes.

*   **Mesh Discovery (`collectMagMeshes`):** 
    When a weapon is equipped, the system scans all `StaticMeshComponent` (and `SkeletalMeshComponent`) children of the weapon. It uses complex substring matching (e.g., `_mag_full`, `_mag_empty`, `drumag_`, `bigmag_`) to identify the native magazines.
*   **Hiding the Native Mag:** 
    Upon entering `EJECT_HOLD` or `DROPPING_EMPTY`, all discovered native mag meshes are hidden (`SetVisibility(false)`, `SetHiddenInGame(true)`). They remain hidden until the reload is successfully completed via `INSERT`.
*   **Spawning Proxies (`spawnMagProxy`):** 
    The system spawns a standalone `StaticMeshComponent` dynamically. It clones the mesh asset (`StaticMesh`) discovered during the collection phase, meaning it works automatically for almost any weapon without hardcoded paths. The proxy is attached to the VR left hand joint (`jnt_l_hand`).
*   **The PKP Exception (`skipReload`):** 
    Weapons like the PKP use a `SkeletalMeshComponent` for their belt boxes. Because the proxy system specifically spawns a `StaticMeshComponent`, it cannot visually represent the PKP's mag. Therefore, the PKP uses a `skipReload = true` flag in its profile to intentionally bypass the entire manual reload system.

---

## 4. Animation Manipulation & The 100x Fast-Forward

The most technically complex part of the system occurs exactly at the moment of `INSERT`. The system must force UE5 to replenish ammo instantly.

*   **The Problem:** 
    UE5 does not replenish ammo via a simple function call. It relies on an `AnimNotify_WeaponAction` event triggered halfway through the native reload `AnimMontage`.
*   **The Solution (`GlobalAnimRateScale`):** 
    When the player physically inserts the proxy mag, the script does the following over three consecutive ticks:
    1.  **Tick 0:** Unhides the native weapon mag. Calls `Montage_Play` natively on the character's AnimBP to start the shortest available reload montage (usually the "Tactical" variant). 
    2.  **Tick 1:** Sets both `charMesh.GlobalAnimRateScale` and `weaponMesh.GlobalAnimRateScale` to **`100.0`**. It also unpauses `bPauseAnims`. The montage blasts through its entire timeline in a fraction of a frame, instantly hitting the `AnimNotify` and granting the player ammo.
    3.  **Tick +0.15s:** Restores the `GlobalAnimRateScale` to `1.0` for both meshes. The 150ms delay is critical—if reset too quickly, the multithreaded UE5 Anim Thread will miss the speed spike and the ammo will never be granted.
*   **Demand Loading (Ghost Play):** 
    If the required montage isn't loaded in memory yet, the system employs a "Ghost Play" technique: playing the montage at `0.001x` speed for one tick. This forces the UE5 streaming engine to load the asset into `GUObjectArray` so it is ready by the time the player reaches the `INSERT` phase.

---

## 5. Data-Driven Weapon Profiles (`WEAPON_PROFILES`)

While the system is heavily automated, anomalies in game data require a profile system for edge cases.

*   **Prefix Matching:** 
    The current equipped weapon is identified by its `get_fname()` (e.g., `SK_m86000`). The profile table uses a descending-length prefix matcher. This ensures that a specific variant (`sk_m86000`, 9 chars) matches before a base variant (`sk_m860`, 7 chars).
*   **Montage Overrides:** 
    Many profiles explicitly define the `charMontage` path. This acts as a safety net if dynamic discovery fails, preventing "dry fires" where the player inserts a mag but receives no ammo because the script didn't know which montage to fast-forward.
*   **Architectural Flags:** 
    Flags like `skipReload = true` allow the system to gracefully opt-out of weapons (like belt-fed LMGs) that do not fit the standard removable-magazine physical paradigm.
