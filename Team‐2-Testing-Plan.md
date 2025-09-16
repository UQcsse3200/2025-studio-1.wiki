# Overview
This wiki page describes the testing procedures followed by team 2 to ensure the code is well written.

## Testing Procedure
For the `EnemyWaves`, `EnemyHealthDisplay`, `WavesCommand` and `VroombaSuicideComponent` there are dedicated test classes `EnemyWavesTest`, `EnemyHealthDisplayTest`, `WavesCommandTest` and `VroombaSuicideComponentTest` implemented. Whenever these classes were updated, the tests were also updated. `EnemyWaves` class has a coverage of 88.2% as seen in Sonar Cloud which is good. `EnemyHealthDisplayTest` class has a coverage of 30.2% as seen in Sonar Cloud. `WavesCommandTest` class has a coverage of _ as seen in Sonar Cloud. `VroombaSuicideComponentTest` class has a coverage of _ as seen in Sonar Cloud.

There have been tests implemented for other features that the enemy has such as jumping, which has been tested in the `EnemyJumpTest` class.

For the animation additions, the team visually checked the animations during the game so as to test if they were working or not. This is because it is not possible to check these through JUnit testing. 

There have been thorough in game debugging sessions as well which had resulted in a quite a few bugs which were then immediately fixed, examples being, the game crashing when going to the next room with enemies alive or after defeating all enemies, or the kill enemy button crashing the game. Logger statements are also present at all critical points throughout the code to ensure that the intended branch is being accessed during execution. 

### EnemyHealthDisplayTest explanation
```java
private Drawable makeColorDrawable(Color color)
private ProgressBar.ProgressBarStyle makeBarStyle(Color fill, float barHeight)
```
The private methods in EnemyHealthDisplay component above aren’t directly covered in tests because they’re tied to LibGDX graphics and require an OpenGL context, which is really hard to run in normal unit tests.

To get around this, we overrode the create() method in our test to mock the `healthBar` instead of creating a real one. This way we can still test the main logic of `EnemyHealthDisplay `(like `update()` and `dispose()`) without needing actual graphics. That’s why the tests don’t reach 100% code coverage.