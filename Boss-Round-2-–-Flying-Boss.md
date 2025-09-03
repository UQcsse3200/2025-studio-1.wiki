## Overview
The Flying Boss is introduced in Boss Round 2 as a special enemy designed to provide a challenging mid-to-late game encounter.

Unlike ground bosses, it can move on the top of the the map, and add some crash.

It attacks players with two unique abilities:

Fireball: A ranged normal attack.

Blackhole: A attack which may can't let the player move  .

Charge: A attack that lock player's positon and speeded up to charge the player.
## boss design

the flying boss should be different from the other bosses. it should occur on the top of map, and  
remotely attack the player, to ensure the difficulty in the main of the boss, the flying boss should 
have a sudden up and down. also the boss should have some skills which different logic from the normal 
attack which control the player
each attack should have the colddown timer. the range of the attack

## Game Entities

### Boss factory
- A mechanical skull called robot-2
- A fireball entity
- A balckhole entity

## Boss skills(Components)

### fireball
#### fireball is a normal attack in this boss it should be shoot  fron the boss commonly
#### the fire ball needs track the boss by ai logic
#### the boss also need to removed by collopase.
#### there will be 2 component in the logic the first part is the used in the boss body 
the shoot conponment(Fireballattackconponment) which spwan and give the direction in the part for each fireball
the move conponment(Fireballmovementconponment) can follow the direction to the player to move

### charge
charge is a burst skill that triggers when the player stays inside a triggerRange for a dwellTime.
the boss locks the player’s position at trigger time, pauses wander/chase AI, and plays a short prepare (no movement).
after prepareTime, the boss dashes in a straight line toward the locked position at chargeSpeed for chargeDuration.
when the dash ends (or on collision with walls/targets), movement stops, animations swap back, and a cooldown starts.
after cooldown, the AI resumes (wander/chase) and the charge can trigger again if conditions are met.

### black hole
black hole can be control the movement of the player
it needs to be exists in near the player.
blackholeattackcomponment: if the player enter in the area of the black hole,the position of the ai must be switched to another position 

blackholecomponent it also contain like life time and coldtime and follow the logic 

## Test plan

### visble test
#### asserts apply
the picture and the animation of the boss need to be tested in the map to test the render .
#### logic effect
the movement of the boss like crashing's practical effect in the map
#### check running
run game to check like whether the dispose() work will break the first string
#### Health/Combat
if achieved the attack， should test the file with the work in the part

### Junit code test
each conponent in the logic should be test the function in the part especially spawn
now we have the 5 conponment in this part
we know have the logic of movement attack and the skills
movement logic we will test to ensure it can be greatly check
attack and skills first trying to check the spawn logic to enseure they will not affect other work
if achieve the attack and health, then also need use the code test to check whether it has been achieved

