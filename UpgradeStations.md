# Upgrade Stations System
The upgrade system will allow Entities to become "stations", in which the player can walk up and interact with the station to trigger events. When upgrading the entities it will cost 500 processor for the player.

## Implementation
First, the `InteractableStationFactory` creates a base station which contains the bare necessaties such as the `ColliderComponent` and `TextureRenderComponent`. Then, a `StationComponent` is created. This component handles the collision between the station and player, and creates a text box on screen alerting the player of the upgrade. When a player is near, an event is created which allows the player to press 'E' to interact with the station. If they have sufficient funds, then the `upgrade()` function will be triggered, which handles the upgrade. A  [sound](https://pixabay.com/sound-effects/launching-missile-313226/) will play, notifying the user that the transaction was sufficient.

To specify which type of station this is, the `Benches` enum is used, along with `Config` files. For example, the `HealthBenchConfig` will be used to create the Health Bench Station.

## Example
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/fa2a1140-9c9b-43c8-9dc8-4e71c61222d1" />

The player can walk up the the table, and it will display text in the middle of the screen prompting the user. When they interact with the bench, it will play the sound and update the text.

## UML 
<img width="701" height="544" alt="UpgradeSystemFinal drawio" src="https://github.com/user-attachments/assets/2172711d-402b-4050-81a0-10f8ec019040" />

## Sequence Diagram
<img width="878" height="538" alt="weapons" src="https://github.com/user-attachments/assets/10952969-0808-4ba4-a2f4-e06cd2043091" />
