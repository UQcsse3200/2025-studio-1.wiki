# CombatStatsComponent — Health & Attack (Design + Usage Guide)

## What it is

`CombatStatsComponent` is the single source of truth for an entity’s combat state:

* **Health system** (current HP, max HP, death)
* **Base attack** (damage dealt by this entity)
* **Damage intake** (two `hit` paths)
* **Cooldown** (seconds between hits; non-negative clamp)
* **Damage gating** (`disableDamage` flag)
* **Low-health buff trigger** (optional, via `LowHealthAttackBuff`)

It’s a regular ECS component (extends `Component`) that broadcasts events your UI and gameplay logic can subscribe to.

---

## Responsibilities & Invariants

* `health` is always in **\[0, maxHealth]**.
* `isDead()` is `true` iff `health <= 0`.
* `baseAttack >= 0` (negative sets are rejected and logged).
* `coolDown >= 0` (clamped with `Math.max(0, x)`).
* When `health` transitions **from >0 to 0**, a **single** `"death"` event is raised.
* Changing `maxHealth` clamps current health if needed and raises `"updateMaxHealth"`.

> Note: This code uses `Math.clamp(int, int, int)`. Ensure your codebase provides this helper (Java’s standard library doesn’t include it) or substitute with an equivalent.

---

## Public API (Quick Reference)

```java
CombatStatsComponent(int health, int baseAttack)

boolean  isDead()
int      getHealth()
void     setHealth(int health)         // clamps [0..maxHealth], emits events
void     addHealth(int delta)          // delegates to setHealth

int      getMaxHealth()
void     setMaxHealth(int maxHealth)   // clamps >=0, emits "updateMaxHealth"

int      getBaseAttack()
void     setBaseAttack(int attack)     // rejects <0, logs error

float    getCoolDown()
void     setCoolDown(float seconds)    // clamps >=0

void     hit(int damage)               // non-entity damage sources
void     hit(CombatStatsComponent atk) // uses atk.getBaseAttack()

void     setDisableDamage(boolean on)  // true = entity takes no damage
```

---