## **Overview**

The **Nurse** is a friendly, static NPC that heals the player *when the dialogue ends*.
Player flow:  Player approach the Nurse and press **F** to talk → advance lines with  click → on dialogue end the player is healed by **+50 HP**.

## **Components**
- `NpcInterationComponent` — Starts/stops the dialogue (press **F** near the NPC).
- `DialogueDisplay` — Renders lines; **click** to advance; should fire `npcDialogueEnd` on last line / close.
- `NpcDialogueDataComponent` — Holds `name`, `portraitPath`, and `lines`.
- `NpcHealingComponent` — Listens for `npcDialogueEnd` and adds **+50 HP** to the player.
- `CombatStatsComponent` (on the player) — Stores and updates health.

## **Code Samples**

Healing component:
```java
public class NpcHealingComponent extends Component {
  private final Entity player; private final int healAmount;
  public NpcHealingComponent(Entity player, int healAmount){ this.player=player; this.healAmount=healAmount; }
  @Override public void create(){ entity.getEvents().addListener("npcDialogueEnd", this::onDialogueEnd); }
  private void onDialogueEnd(){
    CombatStatsComponent stats = player.getComponent(CombatStatsComponent.class);
    int current = stats.getHealth();
    stats.setHealth(current + healAmount);
  }
}
```
Bind dialogue data (name + lines)
```java
public void bindData(NpcDialogueDataComponent data) {
  speaker = (data == null || data.getName() == null) ? "" : data.getName();
  lines   = (data == null || data.isEmpty()) ? new String[0] : data.getLines();
  index   = -1;
}
```
Click to advance
```java
public void nextOrHide() {
  if (dialogueTable == null || !dialogueTable.isVisible()) return;
  if (++index < lines.length) {
    setLine(index);
  } else {
    hide();
    entity.getEvents().trigger("npcDialogueEnd"); // Nurse heals here
  }
}
```

## **Test**
- [x] Approach Nurse; press **F** to open dialogue.
- [x] Click the advance lines; close at the end.
- [x] On end, player gains **+50 HP** (subject to your `setHealth` behavior).
- [x] If `npcDialogueEnd` is not emitted → no heal.
- [x] If player has no `CombatStatsComponent` → expect runtime error.

## **Known Limitations**

No cooldown / distance validation in healer.

No UI events (e.g., “+50 HP” toast) emitted by healer itself.
