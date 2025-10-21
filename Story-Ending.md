### **Overview**
This feature implements the final story ending sequence of the game, providing a cinematic and interactive conclusion to the narrative.

After defeating the end of the Final Boss Room, the player will get the password "0000" and can interact with a terminal that unlocks access to a Secret Room. Inside this room, the player faces a final timed decision: destroy the AI factory or perish with it, if the player doesn't escape the factory on time.

Depending on the player’s reaction time, the game transitions into one of two outcomes:
	•Good Ending: Player escapes before the explosion.
	•Bad Ending: Player fails to escape in time.

This system integrates gameplay, UI, timer logic, and animation transitions to create a cohesive and meaningful ending experience.

### **Final room flow**
tunnel room -> static boss room -> secret room

### **Implement of the story ending**

**STEP 1 – Room & Object Setup:**
1. The Final Boss Room contains:
* The story terminal and message box (for narrative display).
* Both objects are non-collidable (no physics hitbox).

2. The Secret Room was built as the final environment:
* Contains an Orange Button (no physics hitbox) and door.
* When the player stands in front of the button, a prompt appears:
“Press ‘E’ To Destroy The Factory”

**STEP 2 – Button Interaction & Timer Logic:**

When the player presses E near the button:
1. The right door in the Secret Room unlocks.
2. The main countdown timer stops.
3. A new 5-second “escape timer” starts.
4. A message is displayed: “DOOR UNLOCKED! ESCAPE TO THE RIGHT!”

Escape outcomes:
1. If the player fails to exit within 5 seconds:
BadWinAnimation plays for 5 seconds, then transitions to BadWinAnimation.
2. If the player exits before the timer ends:
GoodWinAnimation plays for 5 seconds, then transitions to WinScreen.

### **UML**
<img width="2000" height="1000" alt="Untitled diagram-2025-10-21-081403" src="https://github.com/user-attachments/assets/96f1e3cb-e89d-4900-b1e2-3dd66356a2ed" />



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

* **A floor (so the player can stand)**

* **Left and right walls (to prevent walking out)**

* **Orange button:**

Implement button as a InteractableStationFactory, make it without hitbox, and trigger the interact with keypress "E" to unlock the door.
   
    private void addOrangeImageButton(GridPoint2 pos);

* **Door:**

When player presses the button, it will triggers transition when interacted with.
 
    private DoorComponent rightExitDoorComp;
    private void spawnRightLockedDoor();

* **Escape timer and Animations:**

When the button is pressed:

1. The main timer (CountdownTimerService) pauses.
2. A new 5-second timer starts.
3. Depending on whether the player reaches the right door in time, one of two animations plays:


### **Test plan**
**Manual testing**

1. Enter Secret Room: 
Player spawns in front of button

2. Walk near button:
“Press E to Destroy the Factory” prompt appears

3. Press E:
Door unlocks and message “DOOR UNLOCKED! ESCAPE TO THE RIGHT!” displays

4. Wait 5 seconds:
Bad ending animation plays, then WinScreen

5. Exit within 5 seconds:
Good ending animation plays, then WinScreen

6. Attempt to interact repeatedly:
Only first interaction triggers timer

7. Check door behavior
Door remains locked until button pressed
