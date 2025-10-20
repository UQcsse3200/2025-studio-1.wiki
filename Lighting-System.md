## Overview
The lighting system used within the game utilises Box2DLight’s RayHandler with LibGDX to render real-time, ray-cast lights. It supports a global ambient, per-light shadow control (via “xray”), and simple animated effects (e.g. a disco ball style lighting).

## Lighting Overview

The lighting system implements the following features:
* **Dynamic lights:** point, directional, chain, and “follow” lights as ECS components
* **Ambient light:** room-wide brightness/tint you can tweak per area.
* **Shadows (optional):** enable/disable globally; individual lights can ignore occluders via xray.
* **Animation:** `DiscoBallLightComponent` cycles colour and radius for a simple strobe vibe.

## LightingService
`LightingService` is the single access point for lighting. It owns one `LightingEngine` and is registered in the `ServiceLocator`.
This is done in the `MainGameScreen`:
```java
LightingService lightingService =
    new LightingService(renderer.getCamera(), physicsEngine.getWorld());
ServiceLocator.registerLightingService(lightingService);

lightingService.getEngine().setAmbientLight(0.75f);
lightingService.getEngine().getRayHandler().setShadows(true); // or false
```
**Key API**
* `getEngine()` → returns the shared `LightingEngine`.

## Lighting Engine
`LightingEngine` wraps the project’s single RayHandler. It pushes ambient, sets the camera matrix each frame, renders lights, and disposes safely.

**Render call (renderer’s lighting-aware path):** 
```java
renderer.render(ServiceLocator.getLightingService().getEngine());
```
**Key API**
* `getRayHandler()` → raw `RayHandler` (for advanced tweaks).
* `setAmbientLight(float value)` → sets global ambient [0..1].
* `setCamera(CameraComponent cam)` → swap matrix source if needed.
* `render()` → `setCombinedMatrix(...)` then `updateAndRender()`.
* `dispose()` → disposes the `RayHandler`.

## LightFactory
`LightFactory` creates entities pre-wired with light components.

**Helpers**
* `createPointLightEntity(int rays, Color c, float dist, boolean xray, Vector2 at)`
* `createDirectionalLightEntity(int rays, Color c, float deg, boolean xray)`
* `createChainLightEntity(int rays, Color c, float dist, float[] chainXY, boolean xray)`

**Example (CasinoGameArea)**
```java
// faint top wash
spawnEntity(LightFactory.createDirectionalLightEntity(
    64, new Color(1f,1f,1f,0.12f), 270f, true));

// neon strip along top wall
spawnEntity(LightFactory.createChainLightEntity(
    48, new Color(1f,0.25f,0.85f,0.35f), 12f,
    new float[]{6f, 13.1f, 28f, 13.1f}, true));
```

## DiscoBallLightComponent
Animated point light used for the casino “disco ball”. It follows its entity’s position, rotates between two colours, and pulses radius. Defaults to xray so it won’t cast shadows.

**Attach and Place**
```java
Bounds b = getCameraBounds(cameraComponent);
float cx = (b.leftX() + b.rightX()) * 0.5f;

Entity disco = new Entity().addComponent(
  new DiscoBallLightComponent(
     64, new Vector2(0f, 0f),
     new Color(1f, 0.25f, 0.85f, 0.70f),
     new Color(0.20f, 0.95f, 1f, 0.70f),
     17.5f, 4.5f, 1.5f,
     /*xray=*/true
  )
);
disco.setPosition(new Vector2(cx, b.topY() - 0.6f));
spawnEntity(disco);
```

**How to Tweak**
* **Brightness:** tweak ambient via `LightingEngine#setAmbientLight`.
* **Wash strength:** lower/raise alpha of directional light colour.
* **Neon strips:** tune distance and colour alpha on chain lights.
* **Shadows: **`RayHandler#setShadows(true/false)` globally; per-light set xray true to ignore occluders.

## Testing
See **[Lighting Testing]**

## Class Diagram



