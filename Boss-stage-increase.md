# Overview
## Boss-3(Static Ground Boss):
Boss3 is a powerful enemy that evolves its visual state as the fight progresses.
When the boss’s health drops below defined thresholds, it visually cracks and changes appearance, signaling increased aggression and difficulty.

This mechanic increases the tension of the battle and provides clear feedback to players about the boss’s remaining strength.

# Health Threshold Phases
Boss3 transitions through three main phases based on its current health ratio (currentHealth / maxHealth):
## Phase 1 (≤ 50%)
* Boss begins to visually crack.
* Animation: phase1
## Phase 2 (≤ 40%)
* Cracks deepen and more visual damage is shown.
* Animation: phase2
## Phase 3 (≤ 25%)
* Boss is heavily cracked and unstable.
* Animation: phase3

Each phase corresponds to a different animation in the boss3_phase2.atlas file.
<img width="1536" height="1024" alt="34dbb648-d2ba-4f0c-92e6-eefa3c361023 copy" src="https://github.com/user-attachments/assets/556441eb-34ce-4e83-9471-bac47efca7d7" />


# Test plan

