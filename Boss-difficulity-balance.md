## Overview
This document explains how **boss difficulty** scales with room progression and user-selected difficulty.
It covers:
- The **Difficulty** service (and `DifficultyType` enum)
- The **DifficultyMenuDisplay** UI
- Using the service inside **BossFactory** to scale **health** and **attack**
- The **GameArea** `roomNumber()` provider
- UML diagrams (class + sequence) of the interactions

---

## Concepts at a Glance
- **Room-based scaling**: later rooms → larger `roomNumber()` → higher scale
- **Player-selected difficulty**: `EASY/NORMAL/HARD/INSANE` → base scalar 1–4
- **Final scale** used by a boss: `scale = diff.getRoomDifficulty(roomNumber)`
- **What gets scaled**: boss **HP**, **touch attack damage**, and **weapon attack**

---

## Class & Package Layout (UML)

### Class Diagram
```mermaid
classDiagram
  direction LR

  class ServiceLocator {
    +static Difficulty getDifficulty()
    +static void registerDifficulty(Difficulty)
    +static GameArea getGameArea()
  }

  class Difficulty {
    -DifficultyType diffType
    +Difficulty(DifficultyType)
    +float getRoomDifficulty(float roomDifficulty)
    +String toString()
  }

  class DifficultyType {
    <<enum>>
    EASY
    NORMAL
    HARD
    INSANE
    -float diffScaler
    +float getScaler()
  }

  class DifficultyMenuDisplay {
    -GdxGame game
    -Table table
    -DifficultyType diffType
    +create()
    -applyDiff()
  }

  class GameArea {
    <<abstract>>
    +float roomNumber()
  }

  class BossFactory {
    +Entity createBoss(Entity target)
  }

  class Entity

  ServiceLocator --> Difficulty
  ServiceLocator --> GameArea
  DifficultyMenuDisplay ..> DifficultyType : selects
  DifficultyMenuDisplay --> ServiceLocator : registerDifficulty()
  BossFactory --> ServiceLocator : getDifficulty(), getGameArea()
  BossFactory --> Difficulty : getRoomDifficulty(room)
  BossFactory --> Entity : create & configure
  GameArea <|-- ConcreteRooms
```

### Boss Creation Sequence (mermaid)
```mermaid
sequenceDiagram
  autonumber
  participant UI as DifficultyMenuDisplay
  participant SL as ServiceLocator
  participant D as Difficulty
  participant BF as BossFactory
  participant GA as GameArea
  participant E as Entity (Boss)

  UI->>SL: registerDifficulty(new Difficulty(diffType))
  Note over SL,D: Difficulty is globally available

  BF->>SL: getGameArea()
  SL-->>BF: GameArea
  BF->>GA: roomNumber()
  GA-->>BF: float room

  BF->>SL: getDifficulty()
  SL-->>BF: Difficulty
  BF->>D: getRoomDifficulty(room)
  D-->>BF: float scale

  BF->>E: new Entity() + components (HP, Attacks) using scale
  Note over E: HP, damage etc. scaled by \nroom difficulty & player difficulty
```

---

## Integration Points

### 1) Difficulty Service
```java
package com.csse3200.game.areas.difficulty;

/** Computes a per-room scalar based on global difficulty + room number. */
public class Difficulty {
    private final DifficultyType diffType;

    public Difficulty(DifficultyType diffType) {
        this.diffType = diffType;
    }

    /** roomDifficulty: typically 1..10 (but not strictly required). */
    public float getRoomDifficulty(float roomDifficulty) {
        return (0.1f * roomDifficulty + (diffType.getScaler() - 1));
    }

    @Override
    public String toString() {
        return this.diffType.toString();
    }
}
```

```java
package com.csse3200.game.areas.difficulty;

/** Player-selectable base difficulty. */
public enum DifficultyType {
    EASY(1f), NORMAL(2f), HARD(3f), INSANE(4f);

    private final float diffScaler;

    DifficultyType(float diffScaler) {
        this.diffScaler = diffScaler;
    }

    public float getScaler() {
        return diffScaler;
    }
}
```

**Notes**
- `EASY=1`, `NORMAL=2`, `HARD=3`, `INSANE=4` are **base multipliers**.
- The final return `getRoomDifficulty(roomNumber)` increases slightly as `roomNumber` rises.

---

### 2) Difficulty Menu (UI → ServiceLocator)
```java
package com.csse3200.game.components.difficultymenu;

public class DifficultyMenuDisplay extends UIComponent {
    // ...
    private DifficultyType diffType;

    private void diffEasy()   { this.diffType = DifficultyType.EASY; }
    private void diffNormal() { this.diffType = DifficultyType.NORMAL; }
    private void diffHard()   { this.diffType = DifficultyType.HARD; }
    private void diffInsane() { this.diffType = DifficultyType.INSANE; }

    /** Applies the difficulty to ServiceLocator and returns to main menu. */
    private void applyDiff() {
        ServiceLocator.registerDifficulty(new Difficulty(this.diffType));
        game.setScreen(ScreenType.MAIN_MENU);
    }
    // ...
}
```

**Key idea**: The menu **stores** the player’s choice globally by calling `ServiceLocator.registerDifficulty(...)`.

---

### 3) GameArea — Room Number Provider
```java
// In GameArea (base class)
public float roomNumber() {
    return getRoomNumber(); // your implementation returns a numeric index for the room
}
```
**Usage**: `roomNumber()` is used as input to `getRoomDifficulty(room)`.  
If `ServiceLocator.getGameArea()` is `null`, default to `1`.

---

### 4) Boss Factory — Apply the Scale
Below is the **partial snippet** that shows how to integrate the scale into HP and attacks.

```java
// Inside BossFactory#createBoss(...) where animator and target are resolved

Vector2 moveSpeed = new Vector2(2.5f, 2.5f);
float scale = 1f;

// Pull current difficulty and room
var diff  = ServiceLocator.getDifficulty();
GameArea area = ServiceLocator.getGameArea();
float room = (area != null) ? area.roomNumber() : 1f;

// Compute scale (if difficulty exists)
if (diff != null) {
    scale = diff.getRoomDifficulty(room);
}

// Example: scale HP and attacks
int hp = (int) (1000f * scale);

Entity robot = new Entity()
        .addComponent(new PhysicsComponent())
        .addComponent(new PhysicsMovementComponent(moveSpeed))
        .addComponent(new ColliderComponent())
        .addComponent(new HitboxComponent().setLayer(PhysicsLayer.NPC))
        .addComponent(new BossAnimationController())
        .addComponent(new TouchAttackComponent(PhysicsLayer.PLAYER, 1.5f * scale))
        .addComponent(new CombatStatsComponent(hp))
        .addComponent(new WeaponsStatsComponent(Math.max(1, Math.round(5f * scale))))
        .addComponent(new BossStatusDisplay("Boss_1"))
        .addComponent(new BossDeathComponent())
        .addComponent(animator);

animator.startAnimation("Idle");
animator.scaleEntity();
```

**What’s scaled?**
- **HP** — proportional to `scale`
- **Touch attack damage** — proportional to `scale`
- **WeaponsStatsComponent base attack** — proportional to `scale`

---

## Balancing Tips

### Choose a Comfortable Range
- If rooms range from **1..10**, your returned scale from `getRoomDifficulty(room)` will rise steadily.
- If bosses feel too tanky, reduce the `1000f` base HP or adjust `DifficultyType` scalers.

### Keep Damage Growth Gentle
- Multiplying attack by `scale` can quickly snowball. Consider:
  - Capping min/max attack: `Math.max(1, Math.min(MAX, ...))`
  - Using a **non-linear** scale for damage, linear for HP.

### Fail-safe Defaults
- If `ServiceLocator.getDifficulty()` is `null`, keep `scale = 1f`.
- If `ServiceLocator.getGameArea()` is `null`, assume `room = 1f`.

---

## Testing Checklist

### Functional
- [ ] Selecting difficulty in the menu updates the ServiceLocator.
- [ ] Boss created in Room 1 has lower HP/DMG than in Room 5.
- [ ] Easy vs. Insane shows clear difference in boss stats.

### Edge Cases
- [ ] Works when entering the boss room directly (no prior menu).
- [ ] Works when changing difficulty mid-session (if your flow allows).
- [ ] No crashes when `ServiceLocator.getGameArea()` returns `null`.

---

## FAQ

#### Q: My scale looks too small (e.g., near 1.1–1.6). Is that intended?
**A:** Yes—`getRoomDifficulty()` adds a small room growth on top of the base difficulty. If you want stronger growth, increase `diffType` scalers or change the formula.

#### Q: How should I scale projectiles?
**A:** Use the same `scale` when configuring projectile damage or fire rate; test carefully to avoid overwhelming players.

#### Q: Can I make late rooms spike difficulty?
**A:** Yes. You can modify `getRoomDifficulty(room)` to apply a curve (e.g., quadratic for >7).

---

## Appendix — Minimal Snippets

### Difficulty Service Registration
```java
// somewhere in boot/menu flow
ServiceLocator.registerDifficulty(new Difficulty(DifficultyType.NORMAL));
```

### Read Scale Anywhere
```java
float scale = 1f;
var diff = ServiceLocator.getDifficulty();
var area = ServiceLocator.getGameArea();
float room = (area != null) ? area.roomNumber() : 1f;
if (diff != null) scale = diff.getRoomDifficulty(room);
```

---

*End of document.*