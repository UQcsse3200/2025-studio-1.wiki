## LightingServiceTest

**getEngine_shouldReturnInjectedEngine**
* Verifies `LightingService` returns the same `LightingEngine` it was constructed with (simple DI sanity check).

## LightingEngineTest

**getRayHandler_notNullWhenInjected**
* Engine exposes the `RayHandler` it was built with.

**render_usesCameraMatrixAndUpdates**
* `render()` pushes the camera’s projection matrix into the `RayHandler` and calls `updateAndRender()` exactly once.

**setAmbientLight_forwardsToRayHandler**
* Calling `engine.setAmbientLight(x)` forwards to `rayHandler.setAmbientLight(x)`.

**setCamera_changesMatrixSource**
* After `setCamera(newCam)`, subsequent `render()` functions uses the new camera’s matrix.

**dispose_disposesRayHandler**
* Engine disposes the underlying `RayHandler`.

## DiscoBallLightComponentTest

**create_initializesPointLight**
* On `create()`, component builds a `PointLight` with the configured rays/color/distance.
* Sets x-ray and softness as expected
* Positions light at entity.position + offset.

**Positions light at entity.position + offset.**
* `update()` moves the light to follow the entity each frame.
* Uses time delta to test simple color changing and radius pulse (we assert the calls happen; not the exact visuals).

**dispose_removesLightSafely**
* `dispose()` removes the light from the handler and nulls it (safe to call once).

## ConeLightComponentTest

**createsConeLight**
* ConeLight is created and attached to an entity
* Asserts that the ConeLight exists and is not null

**disposesConeLight**
* ConeLight is created and attached to an entity
* Asserts that `dispose()` throws no errors
* Verifies that the ConeLight is removed

## LightSpawnerTest

**spawnsLight**
* `spawnCeilingCones()` creates new ConeLights at position parameters
* Loops through locations and ensures something was spawned there

## Not Tested
* **Visual output / shadows / color correctness:** Rendered visuals are out of the scope for unit tests, validated through visual inspection inside the game.
