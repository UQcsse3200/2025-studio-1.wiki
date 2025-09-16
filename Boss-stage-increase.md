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
<img width="1000" height="600" alt="34dbb648-d2ba-4f0c-92e6-eefa3c361023 copy" src="https://github.com/user-attachments/assets/556441eb-34ce-4e83-9471-bac47efca7d7" />

# Implementation Details
## Boss3HealthPhaseSwitcher Component
* Handles phase transitions dynamically.
* Monitors the boss’s health ratio every frame.
* When a threshold is crossed:
  * Disables the static TextureRenderComponent.
  * Enables the AnimationRenderComponent.
  * Plays the relevant cracking animation.
Key thresholds are sorted and applied immediately on creation, in case the boss spawns below full health.

## Boss3 Entity Setup (createBoss3)
The boss is configured with:
* Combat stats: 500 HP, attack damage based on config.
* Rendering:
  * Static PNG at full health.
  * Phase animations from boss3_phase2.atlas.
* Attack Components:
  * EnemyMudBallAttackComponent (CPU/tech-based projectile).
  * EnemyMudRingSprayComponent (radial spray attack).
* Phase Switching:
  * Boss3HealthPhaseSwitcher manages transitions at 50%, 40%, and 25% health.

# Visual Feedback for Players
* Above 50% health: Boss looks stable, static image.
* 50%–40% health: Cracks begin to show.
* 40%–25% health: Damage intensifies, cracks spread.
* Below 25% health: Boss is heavily damaged, signaling near defeat.
This progressive cracking effect ensures players can read the boss’s state without needing the UI.

# Test plan


# Summary
Boss3’s stage increase system adds tension, clarity, and pacing to the fight.
* It’s implemented using the Boss3HealthPhaseSwitcher component.
* Animations are triggered at health thresholds (50%, 40%, 25%).
* The system swaps the rendering component seamlessly from static textures to animated cracking states.