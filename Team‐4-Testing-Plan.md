# Overview

This is the testing procedures followed by team 4 to ensure code works well

## Testing Procedure

For the PlayerActions and StaminaComponent classes, test classes `PlayerActionsTest` and `PlayerStaminaTest` have been implemented.

Whenever classes are updated, these tests are also updated to reflect any extra tests needed or to change tests if functionality changes.

As player animation cannot be tested directly, it instead relies on visual tests. As player animation uses most of the same event listeners as PlayerActions, its success is closely linked to PlayerActions.

PlayerAnimationController has been manually tested for all animations including dashing, falling, running, walking, sprinting, crouching and jumping. Logger debug statements are also present wherever an animation is called to further ensure the intended animation is playing.