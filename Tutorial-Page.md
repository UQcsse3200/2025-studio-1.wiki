# Tutorial Page
The tutorial system show new players the basic game controls and machanics through a sequence of steps. Each step contains a title, a description and an animated clip. The tutorial UI allows players to navigate between steps using Next and Previous button and provides option to return to the main menu.

## Example
A `tutorial` button is provided in the main menu for player to access the tutorial. When the tutorial is opened, the Tutorial Screen displays the first step of the tutorial.
The UI includes:
* A title
* A description
* An animated clip
* Navigation buttons:
  * Previous - goes to the previous step (hidden on the first step)
  * Next - goes to the next step (hidden on the last step)
* Main Menu button -> returns to the main menu
<img width="800"  alt="TutorialExample" src="https://github.com/UQcsse3200/2025-studio-1/blob/d5481e6d9a7bd2206724a4fce4bb8fc739918c62/assets/wiki/tutorial_screen.png" />

## UML
### Classes
**TutorialClip**: Describes an animated clip made from PNG frames.

**TutorialStep**: Represents a single tutorial step (title, description, and optional clip).

**TutorialScreen**: ScreenAdapter that sets up the tutorial screen and registers UI.

**TutorialScreenDisplay**: UI component that renders tutorial steps, handles navigation, and provides return to main menu.

**AnimatedClipImage**: Scene2D `Image` that plays an animation built from a `TutorialClip` (PNG frame sequence).

<img width="1000" height="377" alt="TutorialUML" src="https://raw.githubusercontent.com/UQcsse3200/2025-studio-1/81d26b05ca14340523230a9541ad34f0194ddd0c/assets/wiki/tutorial_uml.png" />



## Implementation
### Tutorial Screen
* Creates a list of TutorialStep objects, including title, description and clip.
* Passes these steps to a new TutorialScreenDisplay
```
List<TutorialStep> steps = List.of(
                new TutorialStep("Welcome!", "Use WASD to move your character.",
                        new TutorialClip("images/tutorial/move", "frame_%04d.png", 25, 12f, true)),
                new TutorialStep("Attack", "Use space to attack enemies.",
                        new TutorialClip("images/tutorial/move", "frame_%04d.png", 25, 12f, true)),
                new TutorialStep("Pick up item", "Walk on an item to pick it up",
                        new TutorialClip("images/tutorial/move", "frame_%04d.png", 25, 12f, true))
        );

        Entity ui = new Entity();
        ui.addComponent(new TutorialScreenDisplay(game, steps))
                .addComponent(new InputDecorator(stage, 10));
```

## TutorialScreenDisplay
* Render the tutorial UI and handle navigation
** Next and Previous Button listeners**
* Next button
```
nextBtn.addListener(new ChangeListener() {
            @Override
            public void changed(ChangeEvent event, Actor actor) {
                if (currentStep < steps.size() - 1) {
                    currentStep++;
                    showStep(currentStep);
                }
            }
        });
```
* Previous button
```
prevBtn.addListener(new ChangeListener() {
            @Override
            public void changed(ChangeEvent event, Actor actor) {
                if (currentStep > 0) {
                    currentStep--;
                    showStep(currentStep);
                }
            }
        });
```

## TutorialStep
```
public TutorialStep(String title, String description, TutorialClip clip) {
        this.title = title;
        this.description = description;
        this.clip = clip;
    }

    public String getTitle() { return title; }
    public String getDescription() { return description; }
    public TutorialClip getClip() { return clip; }
```

## TutorialClip
```
public class TutorialClip {
  public final String folder;
  public final String pattern;
  public final int frameCount;
  public final float fps;
  public final boolean loop;

  public TutorialClip(String folder, String pattern, int frameCount, float fps, boolean loop) {
    this.folder = folder;
    this.pattern = pattern;
    this.frameCount = frameCount;
    this.fps = fps;
    this.loop = loop;
  }
}
```

## AnimatedClipImage
* Validate and load frame textures from a `TutorialClip`
* Build `Animation<TextureRegion>` with the configured FPS/looping
* Play frames by updating a reusable `TextureRegionDrawable`
* Unload textures on `remove()`/`disposeAssets()`
```
public class AnimatedClipImage extends Image {
    private final Animation<TextureRegion> animation;
    private final boolean looping;
    private final List<String> loadedPaths;
    private float stateTime = 0f;
    private final TextureRegionDrawable drawable;

    public AnimatedClipImage(TutorialClip clip) {
        Built built = buildAnimation(clip);
        this.animation = built.animation;
        this.looping = clip.loop;
        this.loadedPaths = built.paths;

        this.drawable = new TextureRegionDrawable(animation.getKeyFrame(0));
        setDrawable(drawable);
    }

    private record Built(Animation<TextureRegion> animation, List<String> paths) { }

    private static Built buildAnimation(TutorialClip clip) {
        ResourceService rs = ServiceLocator.getResourceService();
        List<String> paths = new ArrayList<>(clip.frameCount);

        // Build and validate the list of frame paths
        for (int i = 1; i <= clip.frameCount; i++) {
            String filename = String.format(clip.pattern, i);
            String path = new File(clip.folder, filename).getPath();
            FileHandle fh = Gdx.files.internal(path);
            if (!fh.exists()) {
                throw new GdxRuntimeException("Missing tutorial frame: " + path);
            }
            paths.add(path);
        }

        rs.loadTextures(paths.toArray(new String[0]));
        rs.loadAll();

        // Convert each Texture into a TextureRegion
        TextureRegion[] regions = new TextureRegion[clip.frameCount];
        for (int i = 0; i < clip.frameCount; i++) {
            Texture tex = rs.getAsset(paths.get(i), Texture.class);
            if (tex == null) {
                throw new GdxRuntimeException("Null texture: " + paths.get(i));
            }
            tex.setFilter(Texture.TextureFilter.Linear, Texture.TextureFilter.Linear);
            regions[i] = new TextureRegion(tex);
        }

        float frameDuration = 1f / Math.max(1f, clip.fps);
        return new Built(new Animation<>(frameDuration, regions), paths);
    }

    @Override
    public void act(float delta) {
        super.act(delta);
        stateTime += delta;
        drawable.setRegion(animation.getKeyFrame(stateTime, looping));
    }

    public void disposeAssets() {
        if (!loadedPaths.isEmpty()) {
            ServiceLocator.getResourceService().unloadAssets(loadedPaths.toArray(new String[0]));
            loadedPaths.clear();
        }
    }

    @Override
    public boolean remove() {
        disposeAssets();
        return super.remove();
    }
}
```
**Usage in `TutorialScreenDisplay.showStep()`:**
```
AnimatedClipImage anim = null;
        if (step.getClip() != null) {
            try {
                anim = new AnimatedClipImage(step.getClip());
                anim.setScaling(Scaling.fit);
                anim.setSize(800f, 450f);
            } catch (Exception ex) {
                logger.error("Failed to load tutorial clip", ex);
            }
        }
```