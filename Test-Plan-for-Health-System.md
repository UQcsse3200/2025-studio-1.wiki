# Objectives – Health System (CombatStatsComponent)

## Objective: Verify initialisation

* **Setup:** `new CombatStatsComponent(100, 20)`
* **Execution:** —
* **Expected:**

  * `getHealth()` → `100`
  * `getBaseAttack()` → `20`
  * `getMaxHealth()` → `100` (initial max = initial health)
  * `isDead()` → `false`

---

## Objective: `setHealth` clamps at lower bound and fires event

* **Setup:** Component attached to entity listening for `"updateHealth"`.
* **Execution:** `setHealth(150)`, then `setHealth(-50)`
* **Expected:**

  * After `150`: `getHealth()` → `150`, event `"updateHealth"(150)`
  * After `-50`: `getHealth()` → `0` (clamped), event `"updateHealth"(0)`

---

## Objective: `addHealth` adjusts via `setHealth` (can heal or damage)

* **Setup:** Health `100`
* **Execution:** `addHealth(+25)` then `addHealth(-200)`
* **Expected:**

  * After `+25`: `getHealth()` → `125` (no upper cap this sprint)
  * After `-200`: `getHealth()` → `0` (clamped)

---
## Objective: Death state toggles correctly

* **Setup:** Health `1`
* **Execution:** `addHealth(-1)`
* **Expected:** `getHealth()` → `0`; `isDead()` → `true`

---

## Objective: Dead entities ignore further damage

* **Setup:** `new CombatStatsComponent(10, 5)`; `setHealth(0)`
* **Execution:** `hit(5)`
* **Expected:** `getHealth()` remains `0`; still dead

---

## Defects / Intentional Gaps to Track

1. `setMaxHealth` bug: assigns `health` instead of `maxHealth`. Fix required. [7d2f44](https://github.com/UQcsse3200/2025-studio-1/commit/7d2f4462de7e1868cb9184be90df675caee9ef66)
2. `getMaxHealth` bug: returns `maxHealth` instead of `this.maxHealth`. Fix required. [7d2f44](https://github.com/UQcsse3200/2025-studio-1/commit/7d2f4462de7e1868cb9184be90df675caee9ef66)