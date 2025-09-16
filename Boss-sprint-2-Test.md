# Overview
## objective: 
Verify the correctness and stability of boss-related core components and AI behaviors in this iteration.
## Test list:
* Damage Reduction (DamageReductionComponent)

* Defense Threshold Trigger (BossDefenseComponent + DamageReductionComponent)

* Chase AI (BossChaseTask)

* Fury Enhancement (BossFuryTask)

* Intrusive Integration with the Combat System (CombatStatsComponent)
## Testing framework: 
JUnit, Mockito, built-in GameExtension, ServiceLocator, physics/rendering/time service stubs.

# Test environment
branch: boss-fix

# Test detail
## DamageReductionComponentTest
### inactive_keepsIncoming
Object:By default, when not activated, input damage is not changed.
Key step:
Expectation：
### fullImmunity_returnsZero

### partialReduction_rounds

### expiresImmediately_whenDurationZero


## BossDefenseComponentTest

## BossChaseTaskTest

## BossFuryTaskTest

## CombatStatsComponentTest