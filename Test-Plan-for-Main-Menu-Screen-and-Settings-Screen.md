# Test Environment
**Unit tests:** JUnit

# Main Menu Screen
## ScreensTest
### 1. `constructor_initializesMainMenu_withoutErrors()`
* Objective: Main Menu Screen builds background and registers its UI entity
* Setup: 
  * Mock `images/menu_background.png` texture
  * `new MainMenuScreen(game)`
  * Capture actors added to `Stage` and entities registered in `EntityService`
* Assert: 
  * A background `Image` is added to the `Stage`
  * Registered `Entity` contains `MainMenuDisplay`, `InputDecorator`, and `MainMenuActions`
### 2. `mainMenu_render_callsEntityUpdate_andRendererRender()`
* Objective: `render()` updates entities and draws a frame
* Setup: 
  * Mock `images/menu_background.png` texture
  * Create `MainMenuScreen`
  * Call `render(0.016f)`
* Assert: 
  * `EntityService.update()` called once
  * `Renderer.render()` called once
### 3. `mainMenu_resize_forwardsToRenderer()`
* Objective: Resize events are forwarded to the renderer
* Setup: 
  * Mock `images/menu_background.png` texture
  * Create `MainMenuScreen`
  * Call `resize(1280, 720)`
* Assert: 
  * `Renderer.resize(1280, 720)` called once
### 4. `mainMenu_dispose_cleansServicesAndAssets()`
* Objective: Disposing releases renderer, unloads assets, and clears services
* Setup: 
  * Mock `images/menu_background.png` texture
  * Create `MainMenuScreen`
  * Call `dispose()`
* Assert: 
  * `renderer.dispose()` called once
  * `resourceService.unloadAssets(new String[]{"images/logo.png","images/menu_background.png"})` called once
  * `renderService.dispose()` and `entityService.dispose()` called once
  * `ServiceLocator.clear()` called twice

# Settings Screen
## ScreensTest
### 1. `constructor_initializesSettingsScreenUiAndStage_withoutErrors()`
* Objective: Settings Screen builds background and registers its UI entity
* Setup: 
  * Mock `images/menu_background.png` texture
  * `new SettingsScreen(game)`
  * Call `settings.createUIScreen(settings.getStage())`
* Assert: 
  * `settings.getStage()` is not null
  * Returned `Entity` contains `SettingsMenuDisplay` and `InputDecorator`