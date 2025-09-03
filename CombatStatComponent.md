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

## Events (Emitted)

Subscribe via `entity.getEvents().addListener(...)`.

* `"updateHealth", int newHealth`
  Fired on every effective health change (including clamps).
  Use this to update HP bars, numbers, SFX, etc.

* `"updateMaxHealth", int newMaxHealth`
  Fired whenever `maxHealth` changes.

* `"death"`
  Fired **once** when `health` crosses from `>0` to `0`.

* `"buff"` *(conditional)*
  Fired when `health <= thresholdForBuff` **and** `LowHealthAttackBuff` is present **and** entity is not dead.

**Does not emit on no-ops** such as hitting with `damage <= 0`, hitting a dead entity, or setting the same values (some no-ops may still emit `updateHealth` depending on call path; tests allow either behaviour but favour “emit once per effective change”).

---

## Behaviour Details

### Health & Max Health

* `setHealth(h)` → `health = clamp(h, 0, maxHealth)`; emits `"updateHealth"`; emits `"death"` if crossed to 0.
* `addHealth(d)` → delegates to `setHealth(health + d)`.
* `setMaxHealth(m)` → `maxHealth = max(0, m)`; if `health > maxHealth` it clamps via `setHealth(maxHealth)`; emits `"updateMaxHealth"`.

### Damage Intake

* `hit(int damage)` → ignored if `damage <= 0`, if dead, or if `disableDamage == true`; else reduces health.
* `hit(CombatStatsComponent attacker)` → null attacker is logged and ignored; uses `attacker.getBaseAttack()`; same ignore rules apply.
* Overkill is safe: health won’t go below 0; `"death"` fires once.

### Base Attack

* Constructor and setter guarantee `baseAttack >= 0`. Negative sets are rejected (log an error) and the previous value is retained.

### Cooldown & Damage Disable

* `setCoolDown(x)` clamps to `>= 0`. UI can read `getCoolDown()` and display seconds.
* `setDisableDamage(true)` makes the entity temporarily immune to damage (useful for iframes, shields, spawns, cutscenes).

### Low-Health Buff Hook

* When health is set and `health <= thresholdForBuff` (default **20**) and the entity is alive:

  * If `LowHealthAttackBuff` is present on the entity, a `"buff"` event is emitted.
  * Your `LowHealthAttackBuff` system can listen to `"buff"` to apply or refresh its effect.

---

## Typical Usage

### Attach and listen

```java
Entity e = new Entity()
  .addComponent(new CombatStatsComponent(100, 15));
e.getEvents().addListener("updateHealth", (Integer hp) -> ui.updateHp(hp));
e.getEvents().addListener("updateMaxHealth", (Integer max) -> ui.updateHpMax(max));
e.getEvents().addListener("death", () -> fx.playDeathAndDespawn());
e.create();
```

### Apply damage (trap / projectile)

```java
e.getComponent(CombatStatsComponent.class).hit(20); // -20 HP
```

### Apply damage (attacker)

```java
var attacker = new CombatStatsComponent(50, 25);
defender.getComponent(CombatStatsComponent.class).hit(attacker); // -25 HP
```

### Heal / Overheal clamp

```java
var c = e.getComponent(CombatStatsComponent.class);
c.addHealth(+999); // caps at maxHealth
```

### Temporary invulnerability (iframes)

```java
c.setDisableDamage(true);
// ... after some time
c.setDisableDamage(false);
```

### Adjusting caps at runtime

```java
c.setMaxHealth(250); // emits updateMaxHealth; clamps current health if needed
```

---

## Testing Notes (what’s covered)

Unit tests validate:

* Construction & invariants (0/negative health, dead on zero, base attack normalisation).
* `setHealth` and `addHealth` clamping, overkill, and event emission semantics.
* `hit(int)` and `hit(attacker)` paths, including null attacker, zero/negative damage, and accumulation.
* Death semantics (fires once, ignores further damage).
* `setMaxHealth` event and clamping behaviour.
* Cooldown clamping non-negative.
* Optional low-health buff trigger is wired by event.

Manual UI checks verify:

* HP bar matches `updateHealth` at boundaries (0, max).
* Damage numbers reflect actual deltas.
* Death overlay appears once and only when health hits 0.
* Cooldown labels never show negatives.

---

## Extension Points & Tips

* **Custom damage model**: wrap `hit(int)` to accept a `DamageInfo` type (crit, resistances, elemental types).
* **Revive flow**: call `setHealth(>0)` to clear `isDead()`. If you need a dedicated `"revive"` event, emit one where appropriate.
* **Buff thresholds**: expose `thresholdForBuff` via setter if designers need to tune it.
* **UI consistency**: centralise UI updates off the `"updateHealth"` / `"updateMaxHealth"` events to avoid desync.

---

## Gotchas

* **`Math.clamp` availability**: confirm a project utility exists; otherwise implement your own clamp.
* **Event storms**: calling `setHealth` repeatedly with the same value may still emit events depending on call path. If you need strict “emit-on-change,” guard in `setHealth`.
* **Negative base attack**: setter rejects and logs; callers must ensure non-negative inputs.
* **Dead entities**: all damage is ignored once dead (both `hit` overloads). If you need post-mortem effects (e.g., corpse damage), extend accordingly.

---

## Rationale (Design Choices)

* **Event-driven updates** keep UI and other systems decoupled from internal state.
* **Clamp-first semantics** guarantee safe bounds and predictable `"death"` signalling.
* **Two `hit` overloads** cleanly support world hazards and entity combat.
* **Cooldown + disable flag** provide simple, orthogonal controls for combat pacing and invulnerability without over-engineering.

---

## Minimal Example (end-to-end)

```java
Entity enemy = new Entity()
  .addComponent(new CombatStatsComponent(120, 10))
  .addComponent(new LowHealthAttackBuff()); // optional
enemy.getEvents().addListener("buff", () -> enemyBuffs.applyEnrage());
enemy.getEvents().addListener("death", () -> loot.drop(enemy));

enemy.create();

CombatStatsComponent stats = enemy.getComponent(CombatStatsComponent.class);
stats.hit(30);            // HP: 90
stats.addHealth(-80);     // HP: 10 -> emits "buff" (<=20), still alive
stats.hit(999);           // HP: 0 -> emits "death", further hits ignored
```

---

## Future Work

* Add `"revive"` event and explicit revive API.
* Introduce `DamageInfo` (crit, armour, resistances).
* Emit `"cooldownChanged"` if/when cooldown becomes dynamic.
* Telemetry hooks for damage taken/dealt for balancing.