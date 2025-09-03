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