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

## LightSpawner
** A class that can be imported into GameAreas to allow the creation and spawning of ConeLights (Can be updated to include other light types) at desired positions.

```java
boolean xray = true;
        //Loops through all positions and creates a ConeLight at that position
        for (GridPoint2 pos : positions) {
            Entity CeilingLight = new Entity()
                    .addComponent(new ConeLightComponent(
                            color,
                            xray,
                            new Vector2(0f,0f)
                    ));
            area.spawnEntityPublic(CeilingLight, pos, true, true);
        }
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
* **Shadows:**`RayHandler#setShadows(true/false)` globally; per-light set xray true to ignore occluders.

## ConeLightComponent
Static ConeLight creation with some predefined parameters as all ceiling lights shine in the same directions.
When called by methods of `LightSpawner` colour can be assigned to the lights (Usually blue, but TunnelGameArea features red lights).

```java
RayHandler rh = ServiceLocator.getLightingService().getEngine().getRayHandler();
        Vector2 p = entity.getPosition();

        light = new ConeLight(rh, 96, color, 10f, 0f, 0f, -90f, 60f);
        light.setXray(xray);
        light.setSoftnessLength(1f);
        light.setPosition(p.x + offset.x,p.y + offset.y);
```

## Testing
See **[Lighting Testing](https://github.com/UQcsse3200/2025-studio-1/wiki/Lighting-Testing)**

## Class Diagram



