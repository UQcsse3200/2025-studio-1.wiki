# Description

The player interaction system allows for the user to use/interact with nearby entities within the game through the following steps:
1. Trigger a generic `"interact"` event to self on player pressing interact key 'E' seen in `KeyboardPlayerInputComponent`
2. Listener in `InteractComponent` (attached to player) receives event and attempts to trigger the `"interact"` event to the nearest 'interactable' entity within a range
3. If 'interactable' entity in range the entity will receive the event and it is the responsibility of the entity's components to decide how to handle the `"interact"` event

## `InteractComponent`

The class `InteractComponent` is a collider which is attached to the player entity at initialization from `PlayerFactory` which acts as a medium for the `"interact"` event to be received and conveyed to the nearest entity who is colliding with the `InteractComponent` collider and is deemed interactable (flag that can be set directly for the entity using `entity.setInteractable(bool)` and is `false` **by default**), if no entities are colliding or no entities within range are 'interactable' the component will ignore the `"interact"` event.

# Sequence Diagram

<img width="1321" height="1035" alt="Interact_Sequence_Diagram" src="https://github.com/user-attachments/assets/16463eb0-2b65-42f3-87c8-9c5746603c95" />



## How to Use

In order to utilise this interaction system the entity needs to have a `PhysicsComponent` and `ColliderComponent` as well as having their `interactable` flag set to `true`. The simplest way to achieve this is by using `InteractableStationFactory.createBaseStation()`. Finally, for the `"interact"` event to have an effect the entity must have a listener for the event that causes something to happen using for example `entity.getEvents().addListener("interact", this::function)`.