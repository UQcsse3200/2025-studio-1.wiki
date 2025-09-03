# Overview

## Ground Boss

The Ground Boss makes its first appearance in Boss Round 3, serving as a formidable late-game encounter designed to test players’ skill, awareness, and resource management.
Unlike the first two bosses, the Ground Boss is a stationary enemy. It cannot roam the battlefield, instead anchoring itself firmly to the ground. Its immobility is compensated for by its overwhelming durability and its devastating area-control attacks, which force players to engage carefully rather than relying on movement-based strategies.

## Abilities

* Mudball
A ranged, heavy-hitting projectile attack that targets players from a distance. Although single-target, the mudball travels quickly and deals significant damage on impact, punishing careless positioning.

* Mud Spray
A powerful 360-degree area attack that showers mud fragments in all directions. This ability prevents players from crowding too close to the boss, forcing them to time their approaches and retreats carefully.

## Strategy

* Keep moving between mudball attacks to avoid taking direct hits.
* Watch for the wind-up animation of Mud Spray-this attack can deal damage in all directions, so be prepared to retreat to a safe distance.
* Since the boss is immobile, ranged weapons and spells are particularly effective.

## Test Plan & Implementation

The Ground Boss and its supporting NPCs are validated using a set of JUnit 5 tests. These tests are intentionally made lenient for the first sprint to avoid false failures during early development, but they still ensure that core components exist and behave consistently.

### Test Coverage
**1. BossFactoryTest**
**File:** BossFactoryTest.java

**Purpose:**
Validates that Boss Round 3’s Ground Boss is created with the correct core components and attack abilities.

**Test:** createBoss3_shouldAddCoreComponentsAndAttacks_lenient
* Entity Creation: Confirms that the BossFactory.createBoss3 method runs without throwing errors and produces an entity. 
* Physics & Collision:
 1.  Checks for PhysicsComponent, ColliderComponent, and HitboxComponent.
 2.  If present, verifies that the hitbox layer is consistent with the NPC layer.
* Rendering & Scaling:
 1.  Confirms the presence of TextureRenderComponent.
 2.  Retrieves the entity scale and performs non-failing sanity checks.
* Combat Stats:
 1.  Ensures CombatStatsComponent is attached if present.
* Special Abilities:
 1.  Verifies the optional presence of EnemyMudBallAttackComponent and EnemyMudRingSprayComponent.
* Leniency:
 1.  If a component is missing, the test skips the assertion rather than failing—allowing incremental development.


**2. BossFactoryBaseNPCTest**
**File:** BossFactoryBaseNPCTest.java

**Purpose:**
Validates that Base NPCs (support enemies) are created with the correct physics, AI, and combat setup.

**Test:** createBaseNPC_shouldHaveMovementAIAndTouchAttack_lenient

* Entity Creation: Ensures BossFactory.createBaseNPC(player) executes without errors.
* Physics & Movement:
 1.  Verifies presence of PhysicsComponent, PhysicsMovementComponent, ColliderComponent, and HitboxComponent.
 2.  Confirms the hitbox is configured on the NPC layer.
* Touch Attack:
 1.  Ensures TouchAttackComponent exists.
 2.  Uses reflection to attempt to read internal fields such as targetLayer or targetLayerMask.
 3.  Does not fail if the expected target layer is not accessible.
* AI Tasks:
 1.  Confirms AITaskComponent exists.
 2.  Uses reflection to retrieve the list of tasks.
 3.  Checks for the presence of WanderTask and ChaseTask, but passes even if they are absent.


### Key Characteristics of the Tests
* Lenient Assertions:
Tests are designed to pass even when components are missing, focusing on detecting crashes or catastrophic misconfigurations rather than enforcing strict contracts.
* Reflection Usage:
Reflection is used in BossFactoryBaseNPCTest to inspect AI task lists and private fields within TouchAttackComponent, since direct getters may not exist.
* Focus Areas:
 1.   Entity spawning: Ensures no exceptions occur during boss or NPC creation.
 2.  Component presence: Confirms that essential components are attached to entities.
 3.  Attack logic: Validates that offensive components (mudball, spray, touch attack) are at least instantiated.
 4.  AI validation: Confirms that NPCs can use wandering and chasing behaviors.

###  Limitations

These tests do not validate exact damage values, cooldowns, or animation frames.
They cannot detect logic errors inside attack execution or visual bugs (handled in gameplay/visual testing).
Since they are lenient, missing components may go unnoticed until stricter validation or integration tests are written.
