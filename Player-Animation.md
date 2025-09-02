# PlayerAnimationController
The PlayerAnimationController is a component which is responsible for the animation of the player. It uses event handlers to render the relevant animations using an AnimationRenderComponent. The controller is created in the PlayerFactory.

A player.png sprite sheet and an atlas are in the assets folder. The player has walking, running, jumping, standing and crouching animations available all facing either right or left.

[Sprite sheet source](https://seliel-the-shaper.itch.io/character-base)

## Usage
Animations are added to the AnimationRenderComponent in the PlayerFactory class in the add_animations method. These animations can then be used in the PlayerAnimationController by creating a method which is linked to an event listener. The animation order from the sprite sheet is shown below. The animation names can be found in player.atlas and are named according to their direction and event ie. "right_walk".

<img width="512" height="512" alt="animations, page 1" src="https://github.com/user-attachments/assets/71dfb21b-144d-4efb-829b-c241aa9bd8e4" />

## Design Decisions

The player outfit and pixel art style suit the futuristic AI theme of the game as well as the pixel art style which was chosen. Additionally, the chosen sprite sheet has various other animations which could allow for future expansion. The various movement animations make it easy for the player to understand what is happening and is visually appealing, overall enhancing the gameplay. 
