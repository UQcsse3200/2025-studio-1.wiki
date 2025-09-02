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
black hole can be control the movement of the player
it needs to be exists in near the player.
if the player enter in the area of the black hole,the position of the ai must be switched to another position 
also
it also contain several things like life time and coldtime are must be used in the part in ai 

## Test plan
### visible test
#### need to use the original map area to check the wheather the boss can be builded in the map
#### some effect of the code like attack and movement can be checked the pratical use in the logic area in the map
#### asserts whether can be used in the map

### junit code test
#### logic like spawn or the safety protect like (the range to attack) to ensure the every thing of boss will not hurt other's work
#### test each conponment:the main logic of the code like the charge, may check whether the position will be changed
#### test the effect of the code like attack and skills can be useful in the part.


