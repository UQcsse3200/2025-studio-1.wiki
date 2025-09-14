# Upgrade Stations System
The upgrade system will allow Entities to become "stations", in which the player can walk up and interact with the station to trigger events.

## Implementation
First, the `InteractableStationFactory` creates a base station which contains the bare necessaties such as the `ColliderComponent` and `TextureRenderComponent`. Then, a `StationComponent` is created. This component handles the collision between the station and player, and creates a text box on screen alerting the player of the upgrade. When a player is near, an event is created which allows the player to press 'E' to interact with the station. If they have sufficient funds, then the `upgrade()` function will be triggered, which handles the upgrade.

## UML 
<img width="471" height="544" alt="UpgradeSystem drawio" src="https://github.com/user-attachments/assets/de9c76b8-19ea-44a2-a2d6-8190a14dc6c9" />

## Sequence Diagram
<img width="878" height="538" alt="weapons" src="https://github.com/user-attachments/assets/10952969-0808-4ba4-a2f4-e06cd2043091" />
