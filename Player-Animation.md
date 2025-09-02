# PlayerAnimationController
The PlayerAnimationController is a component which is responsible for the animation of the player. It uses event handlers to render the relevant animations using an AnimationRenderComponent. The controller is created in the PlayerFactory.

A player.png sprite sheet and an atlas are in the assets folder. The player has walking, running, jumping, standing and crouching animations available all facing either right or left.

[Sprite sheet source](https://seliel-the-shaper.itch.io/character-base)

## Usage
Animations are added to the AnimationRenderComponent in the PlayerFactory class in the add_animations method. These animations can then be used in the PlayerAnimationController by creating a method which is linked to an event listener. The animation order from the sprite sheet is shown below. The animation names can be found in player.atlas and are named according to their direction and event ie. "right_walk".

<img width="512" height="512" alt="animations, page 1" src="https://github.com/user-attachments/assets/71dfb21b-144d-4efb-829b-c241aa9bd8e4" />

## UML Diagram for PlayerAnimationController
<img width="471" height="356" alt="animation" src="https://github.com/user-attachments/assets/32f4e0cf-a1d8-4bb4-bda9-0cc53492005e" />


