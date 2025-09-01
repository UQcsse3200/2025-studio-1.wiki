# Objectives – Health System (CombatStatsComponent)

## Objective: Verify initialisation

* **Setup:** `new CombatStatsComponent(health, baseAttack)`
* **Execution:** —
* **Expected:**

    * `(100, 20)` → `getHealth() = 100`, `getBaseAttack() = 20`, `getMaxHealth() = 100`, `isDead() = false`.
    * `(0, 5)` → `getHealth() = 0`, `isDead() = true`.
    * `(-5, 3)` → `getHealth() = 0`, `getMaxHealth() = 0`, `isDead() = true` (ctor clamps negatives to zero).

---

## Objective: `setHealth` clamps at lower bound and fires event

* **Setup:** component attached to an entity listening for `"updateHealth"`.
* **Execution:** `setHealth(150)` then `setHealth(-50)`.
* **Expected:**

    * After `150`: `getHealth() = 150`, event `"updateHealth"(150)` fired once.
    * After `-50`: `getHealth() = 0` (clamped), event `"updateHealth"(0)` fired once, `isDead() = true`.
    * Setting to the same value may or may not emit a duplicate event (both acceptable).
    * `setHealth(0)` when already `0` should emit at most one event total (implementation dependent).

---

## Objective: `addHealth` adjusts via `setHealth` (heal and damage)

* **Setup:** start at `health = 100`.
* **Execution:** `addHealth(+25)`, `addHealth(-200)`, `addHealth(0)`.
* **Expected:**

    * After `+25`: `getHealth() = 125`, `"updateHealth"(125)` observed.
    * After `-200`: `getHealth() = 0`, `"updateHealth"(0)` observed, `isDead() = true`.
    * `addHealth(0)` leaves health unchanged; it may or may not fire a redundant event (both acceptable).
    * `hit(0)` must not fire `"updateHealth"`.

---

## Objective: Death state toggles correctly

* **Setup:** `health = 1`.
* **Execution:** `addHealth(-1)`.
* **Expected:** `getHealth() = 0`, `isDead() = true`.
* **Note:** Healing from dead (`setHealth(0)` then `addHealth(+10)`) currently increases health, but revive semantics are unspecified (test does not assert `isDead()` flips).

---

## Objective: Dead entities ignore further damage

* **Setup:** `new CombatStatsComponent(10, 5)`; then `setHealth(0)`.
* **Execution:** `hit(5)` and `hit(attacker)`.
* **Expected:** Health stays `0`, no `"updateHealth"` events after death, `isDead() = true`.

---
## Defects / Intentional Gaps to Track

1. `setMaxHealth` bug: assigns `health` instead of `maxHealth`. Fix required. [7d2f44](https://github.com/UQcsse3200/2025-studio-1/commit/7d2f4462de7e1868cb9184be90df675caee9ef66)
2. `getMaxHealth` bug: returns `maxHealth` instead of `this.maxHealth`. Fix required. [7d2f44](https://github.com/UQcsse3200/2025-studio-1/commit/7d2f4462de7e1868cb9184be90df675caee9ef66)