### **Overview**

This feature adds a hidden story ending sequence to the game.
When the player finds and interacts with the terminal in the Tunnel Room,
they can input a secret password (0000) to unlock a previously locked door,
leading to a new Secret Room that concludes the story.

This implementation combines UI, gameplay logic, and world transitions
using the existing terminal and door systems.

### **UML**
<img width="1866" height="472" alt="image" src="https://github.com/user-attachments/assets/bf25ed52-8583-4a93-b114-7964dfdea6dd" />


### **Main components**

* Terminal.java: Handles terminal input and command processing, including password check.

* TunnelGameArea.java: Sets up the password terminal and locked door that leads to the Secret Room.

* DoorComponent.java: Updated to support a locked/unlocked state.

* SecretRoomGameArea.java: New minimal area loaded after the door unlocks, using the Office background.

* GoodWinAnimation.java: Animation with explosion animations and player running animation in front of factory background.

* BadWinAnimation.java: Animation with explosion animations in front of factory background.

### **Implement details**

**1. Password Logic**

Inside Terminal.java → processMessage():

    if (message.equals("0000")) {
            if (TunnelGameArea.exposedRightDoor != null) {
                TunnelGameArea.exposedRightDoor.setLocked(false);
                setEnteredMessage("");
                return true;
            }
    }

When the player types 0000, the right door in the Tunnel area unlocks.

Incorrect inputs are ignored.

**2. Door setup:**

    private DoorComponent rightDoorComp;
    public static volatile DoorComponent exposedRightDoor;
    private void spawnBordersAndDoors() {
        rightDoor.setPosition(b.rightX() - WALL_WIDTH - 0.001f, rightDoorY);
        rightDoor.addComponent(new com.csse3200.game.components.DoorComponent(this::loadBossRoom));
        spawnEntity(rightDoor);
        rightDoorComp = rightDoor.getComponent(DoorComponent.class);
        rightDoorComp.setLocked(true);
        TunnelGameArea.exposedRightDoor = rightDoorComp;
    }

**3. Password Terminal:**

A small hint station is placed above the door to teach players to use the terminal:

    private void spawnPasswordTerminal(GridPoint2 pos);
    private BenchConfig makeTerminalHintConfig();

**4. Secret Room:**

A new game area: SecretRoomGameArea.java
Uses the Office background but contains only:

A floor (so the player can stand)

Left and right walls (to prevent walking out)


