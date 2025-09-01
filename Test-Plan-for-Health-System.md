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

1. `setMaxHealth` bug: assigns `health` instead of `maxHealth`. Fix required.
2. `getMaxHealth` bug: returns `maxHealth` instead of `this.maxHealth`. Fix required.