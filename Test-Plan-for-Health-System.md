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

## Objective: Direct damage via `hit(int)`

* **Setup:** Health `100`
* **Execution:** `hit(30)`, `hit(0)`, `hit(-10)`
* **Expected:**

  * After `30`: `getHealth()` → `70`; `"updateHealth"` fired
  * `0` and `-10`: no effect (ignored by `applyDamage`)
* **Multiple hits accumulation:** `hit(10)`, `hit(15)`, `hit(5)` ⇒ final `70`
* **Overkill ⇒ dead:** `hit(100)` from `30` ⇒ `isDead()` true; health `0`
* **Never negative:** Health clamped to `0`

---

## Objective: Entity damage via `hit(CombatStatsComponent attacker)`

* **Setup:** Defender `health=100`; Attacker `baseAttack=25`
* **Execution:** `defender.hit(attacker)`
* **Expected:** Defender health → `75`
* **Null attacker:** `defender.hit(null)` ⇒ no change; error log “hit(attacker) called with null attacker”
* **Negative attacker attack (current behaviour):**

  * `new CombatStatsComponent(20, -5)` logs error and keeps `baseAttack` at `0`
  * `defender.hit(attacker)` ⇒ defender health remains `100`

---

## Objective: Damage ignored when already dead

* **Setup:** Health `0`
* **Execution:** `hit(999)` and `hit(attackerWith25)`
* **Expected:** Health remains `0`; no `"updateHealth"` event

---

## Objective: Base attack setter validation

* **Setup:** `baseAttack=10`
* **Execution:** `setBaseAttack(-5)`
* **Expected:** `getBaseAttack()` remains `10`; error log: “Can not set base attack to a negative attack value”

---

## Objective: `setMaxHealth` behaviour and event (reveals defect)

* **Setup:** Health `100`, max `100`; listener for `"updateMaxHealth"`
* **Execution:** `setMaxHealth(250)`
* **Expected (intended):** `getMaxHealth()` → `250`; event `"updateMaxHealth"(250)`
* **Actual (current code):** `getMaxHealth()` → `100` (bug: assigns `this.maxHealth = health`)
* **Fix:** change to `this.maxHealth = maxHealth;`

---

## Objective: Health doesn’t auto-cap to `maxHealth`

* **Setup:** Health `50`, max `50`
* **Execution:** `addHealth(200)`
* **Expected:** `getHealth()` > `getMaxHealth()` (e.g., `250 > 50`); event fired with `250`

---

## Objective: Event routing sanity

* **Setup:** Spy event bus
* **Execution:** Health changes via `setHealth` and via `hit(...)`
* **Expected:** All effective health changes go through `setHealth` and fire `"updateHealth"` once; no event when `applyDamage` early-returns (dead or non-positive)

---

## Stretch Objective (when UI binds): Health bar reacts to `"updateHealth"`

* **Setup:** Health bar subscribed to `"updateHealth"`
* **Execution:** `addHealth(-30)`, `addHealth(+10)`
* **Expected:** Bar reflects `currentHealth / maxHealth`; no update for `hit(0)` or when dead

---

## Logging Expectations

* Error on `setBaseAttack(negative)`
* Error on `hit(null)`
* No logs for normal `hit(int)` or `hit(attacker)`

---

## Defects / Intentional Gaps to Track

1. `setMaxHealth` bug: assigns `health` instead of `maxHealth`. Fix required.
2. Healing beyond `maxHealth`: currently allowed. Decide whether to cap in future.
3. Event consistency: if capping is added later, ensure event fires with the capped value.