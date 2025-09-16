## `StationComponent` Tests
Extensive testing was done to ensure the `StationComponent` was working correctly.

### Setup
To setup these tests, the stationComponent, player (with inventory) and weapon were all created, with variables set to mimic a player colliding with the station. This was done by mocking services to allow these entites to be created. Each station was created like this.

### Currency Tests
Tests were used to ensure the following situations were working:
- Upgrades should not happen if the player has insufficient funds
- Funds decrease with upgrades
- Funds do not decrease when the upgrade is already maxed out
- Upgrading a non-weapon does not decrease funds
 
### Collision Tests
Tests were used to ensure that colliding with the station should create the buy prompt

### Upgrade Tests
Tests were used to ensure the following situations were working:
- Interacting with the upgrade bench with correct conditions upgrades the weapon
- Upgrading increases the damage of the weapon
- Upgrading on a non-weapon does nothing
- Upgrading an already maximum upgraded weapon does nothing

### Health Tests
Tests were used to ensure the following situations were working:
- Interacting with the health bench with correct conditions increases health
- Using the bench twice does not work on the second try
- Having insufficient funds does not work

### Speed Tests
Tests were used to ensure the following situations were working:
- Interacting with the spped bench with correct conditions increases speed
- Using the bench twice does not work on the second try
- Having insufficient funds does not work

## `InteractableStationFactory` Tests
This was tested by mocking and creating stations and ensuring they had the necessary components

## `Benches` Tests
The `Benches` test consisted of creating each type of bench and then asserting that the appropriate config was created.

## Bench Config Tests

The `BenchConfig` class consisted of the `ComputerBenchConfig`, `SpeedBenchConfig` and `HealthBenchConfig`. These were all tested by instantiating the class, and the asserting that components such as the config type, texture and prompt text were not null.

