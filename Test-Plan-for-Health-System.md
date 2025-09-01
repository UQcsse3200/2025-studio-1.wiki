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

## Objective: Direct damage via `hit(int)`

* **Setup:** `health = 100`.
* **Execution:** `hit(30)`, `hit(0)`, `hit(-10)`, multiple hits, and overkill.
* **Expected:**

    * `hit(30)` → `health = 70`, one `"updateHealth"` fired.
    * `hit(0)`, `hit(-10)` → ignored, no events.
    * Multiple hits accumulate arithmetically (e.g., `-15`, `-5`, `-10` → final `70`).
    * Overkill clamps to `0` and marks dead; health never negative.

---

## Objective: Entity damage via `hit(CombatStatsComponent attacker)`

* **Setup:** defender `health = 100`.
* **Execution:** `defender.hit(attacker)`.
* **Expected:**

    * Uses attacker’s `baseAttack` (e.g., `25` → defender to `75`).
    * `hit(null)` is a no-op; defender unchanged.
    * Attacker constructed with negative `baseAttack` normalises to `0`; such attacks do no damage.
    * Setting attacker’s `baseAttack` negative later is rejected; previous non-negative value is kept.

---

## Objective: Damage ignored when already dead (both paths)

* **Setup:** `health = 0`.
* **Execution:** `hit(999)` and `hit(attackerWith25)`.
* **Expected:** Health remains `0`, `isDead() = true`, no `"updateHealth"` after death.

---

## Objective: Base attack semantics (ctor, setter, runtime use)

* **Ctor:** Negative `baseAttack` defaults to `0` and deals no damage.
* **Setter:** Negative values are rejected and the old value is retained; valid updates take effect.
* **Idempotence:** Setting the same value twice does not change outcomes (events may deduplicate).
* **Runtime:** Changing `baseAttack` affects only subsequent hits (no retroactive effect).
* **Bounds:** Very large non-negative `baseAttack` can overkill; defender clamps to `0` and dies.
* **Zero:** `baseAttack = 0` results in a no-op on `hit(attacker)`.

---

## Objective: `setMaxHealth` behaviour and event (known defect)

* **Setup:** listener on `"updateMaxHealth"`.
* **Execution:** `setMaxHealth(250)`, then `setMaxHealth(-10)`.
* **Expected (intended):**

    * `getMaxHealth() = 250`, event `"updateMaxHealth"(250)`.
    * Negative input clamps to `0`, event `"updateMaxHealth"(0)`.
* **Known defect to track:** Implementation assigning `this.maxHealth = health` will fail this objective. Fix is `this.maxHealth = maxHealth`.

---

## Objective: Overheal behaviour (no auto-cap)

* **Setup:** start `health = 50`, `maxHealth = 50`.
* **Execution:** `addHealth(200)` then `setHealth(100)`.
* **Expected:** Overheal is allowed currently. `getHealth()` may exceed `getMaxHealth()` (e.g., `250 > 50`), and setting above max is accepted.

---

## Objective: Event routing sanity

* **Setup:** subscribe spy to `"updateHealth"`.
* **Execution:** mix of effective and ignored changes, plus death.
* **Expected:**

    * Exactly one event per effective health change.
    * No events for ignored ops (`hit(0)`, negative damage, unchanged `setHealth` if deduplicated).
    * After `setHealth(0)` (death), no further events from `hit(int)` or `hit(attacker)`.

---

## Stretch objective (UI integration)

* **Setup:** health bar subscribes to `"updateHealth"`.
* **Execution:** `addHealth(-30)` then `addHealth(+10)`.
* **Expected:** Bar reflects `currentHealth / maxHealth`. No visual change for ignored ops (`hit(0)` or when dead).

---

## Logging expectations (not enforced by tests)

* Error on `setBaseAttack(negative)`.
* Error on `hit(null)`.
* No logs for normal `hit(int)` or `hit(attacker)`.

---

## Defects / Intentional Gaps to Track
1. `setMaxHealth` bug: assigns `health` instead of `maxHealth`. Fix required. [7d2f44](https://github.com/UQcsse3200/2025-studio-1/commit/7d2f4462de7e1868cb9184be90df675caee9ef66)
2. `getMaxHealth` bug: returns `maxHealth` instead of `this.maxHealth`. Fix required. [7d2f44](https://github.com/UQcsse3200/2025-studio-1/commit/7d2f4462de7e1868cb9184be90df675caee9ef66)
3. **Revive semantics undefined:** Calling `addHealth(+X)` on a dead entity raises health but leaves `isDead()` state unchanged (zombie state). Either enforce auto-revive or document this as current behaviour.
4. **Overheal behaviour:** Health can exceed `maxHealth` indefinitely (`setHealth(>max)` and `addHealth(+X)`). Currently allowed, but likely unintended in a finished design.
5. **Event deduplication inconsistent:** `setHealth(sameValue)` sometimes fires `"updateHealth"`, sometimes not (depends on implementation). Need to decide on consistent policy.
6. **`addHealth(0)` event ambiguity:** Some implementations fire `"updateHealth"`, some don’t. Needs a clear contract.
7. **`hit(null)` silently no-ops without always logging:** Tests allow no-op, but error logging should be enforced consistently.
8. **Negative constructor values inconsistent:**
   - Health: clamped to `0` but also sets `maxHealth = 0`. [3fb839](https://github.com/UQcsse3200/2025-studio-1/commit/3fb8394a03c8124235287d096b9858010f463a9f)
   - Base attack: clamped to `0` at construction, but rejected (with old value kept) in setter. Inconsistent rules across ctor vs setter.
9. **Integer overflow risk:** Large `addHealth(delta)` (esp. `Integer.MIN_VALUE`) can underflow when added before clamp. Should use `long` intermediate to avoid wrap-around.
10. **Events after death:** Currently `"updateHealth"` fires at death but future hits on dead entities do not — correct by spec, but the lack of `"onDeath"` event may be a missing feature.