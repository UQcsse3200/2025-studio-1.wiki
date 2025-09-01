# Objectives – Health System (CombatStatsComponent)

## Objective: Verify initialisation

* **Setup:** `new CombatStatsComponent(100, 20)`
* **Execution:** —
* **Expected:**

  * `getHealth()` → `100`
  * `getBaseAttack()` → `20`
  * `getMaxHealth()` → `100` (initial max = initial health)
  * `isDead()` → `false`

## Defects / Intentional Gaps to Track

1. `setMaxHealth` bug: assigns `health` instead of `maxHealth`. Fix required. [7d2f44](https://github.com/UQcsse3200/2025-studio-1/commit/7d2f4462de7e1868cb9184be90df675caee9ef66)
2. `getMaxHealth` bug: returns `maxHealth` instead of `this.maxHealth`. Fix required. [7d2f44](https://github.com/UQcsse3200/2025-studio-1/commit/7d2f4462de7e1868cb9184be90df675caee9ef66)