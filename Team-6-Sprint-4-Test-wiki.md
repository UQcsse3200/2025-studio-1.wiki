# Overview 
It includes all test plan that include in sprint 4 for team 6.

# Test list
* BlackholeAttackComponentTest 

* FireballMovementComponentTest

* Boss2HealthPhaseSwitcherTest

* BossDeathComponentTest 


# Testing framework
JUnit 5, Mockito, headless LibGDX (if Scene2D is touched), ServiceLocator stubs (render/resource/time).

# Test environment
Branch: Boss-NPC_improvement

# Test details
## **BlackholeAttackComponentTest**

* update_returnsEarly_whenEntityIsNull: Verifies that update() exits immediately when the component is not attached to any entity.

* update_returnsEarly_whenTargetIsNull: Verifies that update() exits immediately when there is no target entity.

* update_appliesPull_whenWithinRadius: Verifies that the player is pulled toward the blackhole when inside its radius.

* update_doesNotPull_whenOutsideRadius: Verifies that no pull effect occurs when the player is outside the blackhole’s radius.

* update_disposesOnLifetimeExpiry_onlyOnce: Verifies that the blackhole entity is disposed exactly once after exceeding its lifetime, with no repeated disposals afterward.
## **FireballMovementComponentTest**

*
## **Boss2HealthPhaseSwitcherTest**

*
## **BossDeathComponentTest**

*