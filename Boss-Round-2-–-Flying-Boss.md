## Overview
The Flying Boss is introduced in Boss Round 2 as a special enemy designed to provide a challenging mid-to-late game encounter.

Unlike ground bosses, it can move on the top of the the map, and add some crash.

It attacks players with two unique abilities:

Fireball: A ranged normal attack.

Blackhole: A attack which may can't let the player move  .

Charge: A attack that lock player's positon and speeded up to charge the player.

## Game Entities

### Boss
- A mechanical skull called robot-2

## Boss skills(Components)

### fireball

### charge
#### Params:
triggerRange, dwellTime, prepareTime, chargeSpeed, chargeDuration, cooldown.
#### Flow:
In IDLE/CHASE, if player stays within triggerRange for dwellTime, lock their position (lockedPos), pause AI, switch to prep animation (optional), wait prepareTime.
#### CHARGING: 
move along dir = normalize(lockedPos - bossCenter) with pos += dir*chargeSpeed*dt for chargeDuration. (Tip: use step = min(timer, dt) on last frame to prevent overshoot.)
#### COOLDOWN: 
stop, switch back to idle/move animation, wait cooldown, resume AI.
#### Animation hooks: 
start “attack” on PREP/CHARGING, restore “idle/move” on COOLDOWN.
#### these are from orgin file
WanderTask(new Vector2(4f, 4f), 2f) — random movement in a small box at speed 4.
ChaseTask(target, 10, 6f, f) — detect at 10 tiles, min speed 6, max 8 (match your project’s implem).

### black hole

## Test for components

### BossChargeSkillComponentTest:
Three scenarios are covered.

#### Trigger and stop: 
The target stays within triggerRange long enough to satisfy dwellTime. We assert the boss does not move before dwell is met, does move during charging, and returns to a stable position after chargeDuration + cooldown.

#### Leave early: 
The target enters range but exits before dwellTime. We assert the boss never moves, proving the dwell requirement resets when the target leaves.

#### Retrigger: 
After one full cycle (dwell → charge → cooldown), we run another equal window and assert the boss moves further, confirming the skill can trigger again post-cooldown.

If all assertions hold, Gradle reports BUILD SUCCESSFUL and the test suite shows all green. Any mismatch (e.g., unintended movement, failure to stop, or retrigger issues) raises an AssertionFailedError, marks the test red, and Gradle reports :core:test FAILED with an HTML report for details.

