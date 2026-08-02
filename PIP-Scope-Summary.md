# PiP Scope Rendering Analysis (Stalker 2 UEVR)

This document provides a deep, comprehensive breakdown of exactly how Picture-in-Picture (PiP) scopes are physically constructed, rendered, and attached in the current Stalker 2 UEVR codebase (`scripts/Base/scope.lua`).

## 1. The Triad of Components

PiP scopes in this codebase rely on three distinct dynamic components spawned at runtime:
1. **The Render Target** (`TextureRenderTarget2D`): The memory buffer holding the image.
2. **The Camera** (`SceneCaptureComponent2D`): The virtual camera that takes the picture.
3. **The Screen** (`Cylinder` StaticMesh): The physical object your eye looks at, displaying the render target.

---

## 2. Component 1: The Render Target

The script creates a `TextureRenderTarget2D` with the resolution defined in your config (e.g., 1024x1024 or `Config.scopeTextureSize`). 
- It uses the format `6` (`RTF_RGBA16f` - 16-bit floating point) to preserve high dynamic range (HDR) colors.
- **Critical Detail:** It calls a custom wrapper `uevrUtils.createRenderTarget2D` rather than the native Unreal Kismet node. The script notes that the native Unreal node causes D3D12 pipeline recompilations which race against UEVR's stereo hook, causing a null pointer crash (0x0C) on injection.

---

## 3. Component 2: The Camera (`SceneCaptureComponent2D`)

The camera acting as the scope's objective lens is created and heavily optimized.

### Attachment Location
- It is attached directly to the **Weapon Mesh** (not the scope mesh) at the `"Muzzle"` socket.
- It is rotated exactly 90 degrees (`0, 0, 90`) to face perfectly forward down the barrel.

### Rendering & Performance Optimizations
The capture component uses `CaptureSource = 1` (`SCS_SceneColorHDRInSceneCapture`), meaning it captures the image *after* Temporal Anti-Aliasing (TAA/TSR) runs, ensuring the scope image isn't jagged.

To save performance in this second rendering pass, the script aggressively overrides the Post-Process Settings of the capture component:
- **Disabled Effects:** Motion Blur, Screen Space Reflections (SSR), Ambient Occlusion, Bloom, Lens Flares, and Vignette are all forced to `0.0`.
- **Lumen Disabled:** It explicitly sets `DynamicGlobalIlluminationMethod = 0` (No Lumen GI) and `ReflectionMethod = 0` (No Lumen Reflections) for the scope pass. This is a massive performance saver.

---

## 4. Component 3: The Screen (The Cylinder)

To display the image, the script physically spawns a flat cylinder and places it inside the scope tube.

### Mesh & Attachment
- It loads a generic engine primitive: `StaticMesh /Engine/BasicShapes/Cylinder.Cylinder`.
- It attaches this cylinder to the **Scope Mesh** (the physical attachment on the gun) at the `"OpticCutoutSocket"`. 
- The cylinder is scaled flat (using `Config.cylinderTubeDepth`, usually `0.001`) so it acts as a 2D screen rather than a 3D block.

### Material Application
- It finds the engine's default `EmissiveMeshMaterial`.
- It creates a Dynamic Material Instance (DMI) and feeds the `TextureRenderTarget2D` into the `"LinearColor"` texture parameter.
- It feeds `Config.scopeBrightnessAmplifier` into the `"Color"` vector parameter, allowing the script to artificially brighten the scope image.
- **Sorting Priority:** It sets `TranslucencySortPriority = 100` on the cylinder. This ensures the engine draws the cylinder *after* it draws the scope's physical glass, preventing depth-sorting glitches.

---

## 5. Hiding the Native Game Glass

Because the script spawns a new physical cylinder inside the scope, the game's native scope glass would block it. The script must make the native glass invisible.

- It calls `hide_scope_glass()`, which finds materials on the scope mesh with "glass" or "lens" in their name.
- It changes their Blend Mode to `2` (Translucent) and sets their opacity to `0.0`.
- It also sets scalar parameters `SightMaskScale = 0.0` and `Deactivate_RT = 0.0` on the scope mesh to shut down the game's native PiP rendering pipeline, saving performance and preventing visual conflicts.

---

## 6. The Parallax-Corrected Red Dot (Reticule)

If a red dot is used, the script handles it separately from the Render Target to prevent it from pixelating.

- A tiny `Sphere` static mesh is spawned and colored emissive red.
- **Ray-Plane Intersection:** In `UpdateParallaxCorrection()`, the script casts a ray from the HMD (your physical eye in the real world) down the bore axis of the weapon. It mathematically calculates exactly where that line intersects the cylinder plane, and physically moves the Sphere to that XYZ coordinate every frame.
- This creates a perfect reflex sight: the dot remains accurately zeroed on the target regardless of what angle your eye is looking through the scope.

---

## 7. Crucial Engine Architecture: GPU Deferral

Perhaps the most critical architectural piece of the PiP implementation is the **Deferral Timer** (`self.pipDeferFrames`).

The script explicitly states that creating the Render Target, Cylinder, and SceneCaptureComponent2D synchronously when you equip a weapon causes a fatal D3D12 pipeline crash in UEVR. 

To bypass this:
- When you equip a scope, or load a level, the script arms a ticker (typically 30 frames, or 300 frames after a level load).
- It skips all GPU creation immediately.
- Once the countdown hits 0 (about 0.3 to 3 seconds later), the engine rendering pipeline has "settled", and the script safely spawns the cylinder and camera.
- The attachment of the camera is also deferred to ensure it doesn't attach to a non-existent cylinder.
