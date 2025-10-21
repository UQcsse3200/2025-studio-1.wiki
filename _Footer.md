# Boss & Friendly NPC Update System

## Overview
This document records three updates: **BossStageComponent multi-phase fix**, **Assistor NPC deadlock fix**, and **Remote Tip system update**.  
All follow the component-based architecture for modular reuse across entities and rooms.

---

## 1️⃣ BossStageComponent — Multi-Phase and Knockback Fix

### Summary
- Transitions based on HP thresholds: Stage2 = 50%, Stage3 = 30%.
- Fixed the Stage3 knockback issue by converting the Boss body to **Kinematic** and resetting its velocity.

### Key Points
- Stage2: disables Blackhole attacks, enables Charge movement.
- Stage3: disables Fireball/Blackhole/Charge, and **locks boss in place** (Kinematic + velocity=0).

#### Java (partial snippet)
```java
public class BossStageComponent extends Component {
    private final Entity boss;
    private final float stage2 = 0.5f, stage3 = 0.3f;
    private int currentStage = 1;

    @Override
    public void update() {
        var stats = boss.getComponent(CombatStatsComponent.class);
        int hp = stats.getHealth(), max = stats.getMaxHealth();
        if (currentStage == 1 && hp <= max * stage2) enterStage2();
        if (currentStage == 2 && hp <= max * stage3) enterStage3();
    }

    private void enterStage3() {
        var fireball = entity.getComponent(FireballAttackComponent.class);
        if (fireball != null) fireball.setAttack(false);
        var blackhole = entity.getComponent(BlackholeComponent.class);
        if (blackhole != null) blackhole.setAttack(false);
        var charge = entity.getComponent(BossChargeSkillComponent.class);
        if (charge != null) charge.setAttack(false);

        var phys = entity.getComponent(PhysicsComponent.class);
        if (phys != null && phys.getBody() != null) {
            var body = phys.getBody();
            body.setType(BodyDef.BodyType.KinematicBody);
            body.setLinearVelocity(0f, 0f);
            body.setAngularVelocity(0f);
            body.setGravityScale(0f);
        }
        currentStage = 3;
    }
}
```

---

## 2️⃣ Assistor NPC Deadlock Fix

### Summary
Previously, creating the **Assistor NPC** inside a dialogue callback caused a rendering/physics thread lock.  
The fix moves entity creation to the **main render thread** using `Gdx.app.postRunnable`.

#### Java (partial snippet)
```java
private void onDialogueEnd() {
    final float x = entity.getPosition().x;
    final float y = entity.getPosition().y;

    Gdx.app.postRunnable(() -> {
        Entity partner = FriendlyNPCFactory.createPartner(player);
        partner.setPosition(x, y);
        ServiceLocator.getEntityService().register(partner);
    });
}
```

### Result
✅ Prevents render-thread deadlock  
✅ Safely spawns assistor NPC at dialogue end  
✅ Ensures stable gameplay

---

## 3️⃣ Remote Tip & Opening Logic (Remotetipdisplay + RemoteOpenComponent)

### Summary
- Displays a small on-screen tip (`remotetip.png`) guiding the player to open the remote panel (default **C** key).
- When pressed:
  - Hide tip → Show panel.
  - Press again → Hide panel → Show tip.

### Tip Display Component (Remotetipdisplay)
#### Java (partial snippet)
```java
public final class Remotetipdisplay {
    private static final String UI_SKIN_PATH = "uiskin.json";

    public static Table attach(Stage stage, float sizeParam) {
        float minDim = Math.min(stage.getWidth(), stage.getHeight());
        float px = minDim * MathUtils.clamp(sizeParam, 0.06f, 0.60f);
        float target = MathUtils.clamp(px, 24f, minDim * 0.60f);

        Table root = new Table(trySkin());
        root.setFillParent(true);
        root.setTouchable(Touchable.disabled);
        root.left();
        stage.addActor(root);

        Drawable icon = getTipDrawable();
        Image tip = new Image(icon);
        tip.setScaling(Scaling.stretch);
        tip.setSize(target, target);

        Stack stack = new Stack();
        stack.setSize(target, target);
        stack.add(tip);

        root.add(stack).size(target, target).padLeft(16f).expandY().left();
        root.toFront();
        return root;
    }
}
```

### Open Logic Component (RemoteOpenComponent)
#### Java (partial snippet)
```java
public class RemoteOpenComponent extends Component {
    private Table tipRoot, panelRoot;
    private int key = Input.Keys.C;
    private float tipSizeParam = 0.22f, panelSizeParam = 0.44f;

    @Override
    public void create() { showTip(); }

    @Override
    public void update() {
        if (!Gdx.input.isKeyJustPressed(key)) return;
        Stage stage = ServiceLocator.getRenderService().getStage();
        if (stage == null) return;

        if (panelRoot == null || panelRoot.getStage() == null) {
            removeTip();
            panelRoot = CompanionControlPanel.attach(stage, entity, panelSizeParam);
        } else {
            removePanel();
            showTip();
        }
    }

    private void showTip() {
        if (tipRoot != null && tipRoot.getStage() != null) return;
        Stage stage = ServiceLocator.getRenderService().getStage();
        tipRoot = Remotetipdisplay.attach(stage, tipSizeParam);
    }
}
```

---

## Integration Notes

### ### Boss (e.g., BossFactory)
- After Boss entity creation:
  - Add `BossStageComponent` (pass the boss entity reference).
  - Ensure it doesn’t conflict with other stage handlers.

### ### Friendly NPC (e.g., FriendlyNPCFactory)
- In dialogue-end event handlers (like `npcDialogueEnd`), use the safe `postRunnable` spawn method.

### ### Assets
- Required assets: `images/remotetip.png`, `uiskin.json`.
- If using `CompanionControlPanel`, load its UI dependencies in advance.

---

## Summary of Changes
| Component | Issue | Fix | Result |
|------------|--------|------|--------|
| **BossStageComponent** | Knockback during Stage3 | Locked physics body | Stable phase transition |
| **Assistor NPC** | Render-thread deadlock | Safe spawn via postRunnable | Smooth dialogue spawning |
| **Remote Tip System** | No visual guidance | Added tip & toggle UI | Improved player experience |