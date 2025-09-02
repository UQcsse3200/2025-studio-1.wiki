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
-

## Boss skills(Components)

### fireball
#### fireball is a normal attack in this boss it should be shoot  fron the boss commonly
#### the fire ball needs track the boss by ai logic
#### the boss also need to removed by collopase.

### charge
charge is a burst skill that triggers when the player stays inside a triggerRange for a dwellTime.
the boss locks the player’s position at trigger time, pauses wander/chase AI, and plays a short prepare (no movement).
after prepareTime, the boss dashes in a straight line toward the locked position at chargeSpeed for chargeDuration.
when the dash ends (or on collision with walls/targets), movement stops, animations swap back, and a cooldown starts.
after cooldown, the AI resumes (wander/chase) and the charge can trigger again if conditions are met.

### black hole
black hole can be control the movement of the player
it needs to be exists in near the player.
if the player enter in the area of the black hole,the position of the ai must be switched to another position 
also
it also contain several things like life time and coldtime are must be used in the part in ai 

## Test plan

### charge
Verify the finite-state flow of BossChargeSkillComponent (IDLE → PREP → CHARGING → COOLDOWN → IDLE).
Confirm time/distance gates behave correctly: triggerRange, dwellTime, prepareTime, chargeDuration, cooldown.
Ensure movement occurs only during CHARGING toward the locked target point, and position is stable outside CHARGING.




