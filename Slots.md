# Slots

### Overview  
A simple **Slot Machine** mini-game inside the `CasinoGameArea`, accessed by interacting with a slot machine entity. Players can place a bet using their in-game currency (connected to the `InventoryComponent`) and spin three reels to test their luck.  
Each spin deducts the entered bet from the player’s balance and randomly generates three symbols. Players win based on matching symbols — three of a kind yields the highest multiplier, while two adjacent symbols provide smaller payouts. The UI displays balance, bet amount, results, and dynamically updates the reel symbols.

### Screenshots & Art  

<img width="400" height="400" alt="slots_kiosk" src="https://github.com/user-attachments/assets/fc583e21-c07d-43ca-afbd-75d3bc2140ce" />

Symbols

<img width="281" height="360" alt="cherry" src="https://github.com/user-attachments/assets/1013e7bc-e876-4535-b812-2f342784b86e" />
<img width="271" height="329" alt="lemon" src="https://github.com/user-attachments/assets/a620a64f-b486-4c11-9e4b-3af72b6e6528" />
<img width="332" height="348" alt="watermelon" src="https://github.com/user-attachments/assets/cbc218fb-a42e-4b2c-9528-5cfd166c11c5" />
<img width="322" height="329" alt="bell" src="https://github.com/user-attachments/assets/f2b4404b-f8b6-42cb-a5aa-78eefcafc84e" />
<img width="319" height="330" alt="diamond" src="https://github.com/user-attachments/assets/5fcc0a62-fa97-4774-a702-dae0414f0c15" />

### What’s Included  
* **Logic:** `SlotsGame` – handles the slot machine entity, toggling the display, and interactions  
* **UI:** `SlotsDisplay` – full screen modal overlay for spinning reels, displaying results, and managing bets  
* **Text Helper:** `SlotsText` – provides randomized text messages (for flavor text or in-game hints)  
* **Station:** Interactable world entity created via `InteractableStationFactory`  
* **Economy:** Integrated with `InventoryComponent` for real in-game money balance and betting  

--

### How to Play  
* Interact with the slot machine entity in the **Casino** room to open the UI  
* Enter your desired bet or use the **+10 / –10** buttons  
* Press **Spin** to roll the reels  
  * Matching 3 symbols yields a large payout  
  * Matching 2 adjacent symbols yields a smaller payout  
  * No match results in losing the bet  
* Click **Close** to exit the slot machine  
* The game pauses while the Slots UI is open and resumes upon closing  