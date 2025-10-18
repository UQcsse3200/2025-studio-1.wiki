## Powerup Component Test Plan

The ```PowerupComponent``` is responsible for managing temporary power-up effects applied to an entity or its equipped weapon. The component allows effects to be added, updated over time, and removed when they expire or become inactive. To fully validate the component, the following methods and behaviours need to be tested.

## ```getEquippedWeapon / setEquippedWeapon```
This is tested by creating a ```PowerupComponent``` and assigning an equipped weapon entity using ```setEquippedWeapon()```. The test then retrieves the weapon using ```getEquippedWeapon()``` to confirm that it returns the same entity. It is also tested by setting a new weapon and verifying that the component updates its reference correctly.

## ```addEffect```
This is tested by calling ```addEffect()``` with different effect types and verifying that they are applied correctly depending on the equipped weapon and the effect type.

* For ```RapidFireEffect```, ```UnlimitedAmmoEffect```, and ```AimbotEffect```, tests confirm that the effect is only added if a weapon is equipped and the apply() method returns true.
* For ```DoubleProcessorsEffect```, tests confirm that the effect is added when successfully applied to the entity, even without an equipped weapon.
It is also tested by ensuring that effects are not added when ```apply()``` returns ```false``` or when no weapon is equipped (for weapon-based effects).

# ```update```
This is tested by mocking the ```GameTime``` service to control the delta time and then calling ```update()```. Each active effect’s ```update(deltaTime)``` method is verified to be called once per frame. Tests also confirm that effects which return ```false``` from ```isActive()``` are removed from the active list. Additional tests verify that when no effects are active, ```update()``` performs no unnecessary operations, and that inactive effects are not updated after removal.
