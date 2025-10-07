Each game has individual tests which are outlined below

# BettingComponent
`BettingLogicTest` tests `BettingLogic`
* Processors are removed from inventory when bet is placed
* Correct amount is added when "win" event received
* Bet is refunded for "tie" event
* Winnings are calculated correctly based on multiplier

`BettingComponent` is UI so tested visually
* Bet displayed matches what is removed from inventory
* +/- 10 buttons work
* Shows and hides at appropriate times

# CasinoGameArea
`CasinoGameAreaTest` tests `CasinoGameArea`

### Player spawn uses factory
* Verifies `PlayerFactory.createPlayer()` is called and the player entity is placed with `spawnEntityAt(...)`.

### Traversal to Forest
* Invokes the private `loadSpawnFromCasino()` and asserts it calls `clearAndLoad(()` -> new `ForestGameArea(...)`).

### Asset lifecycle
* Confirms `unloadAssets(...)` is called during traversal (textures/sounds are released)

### Manual Visual Testing
* Room overlay and tint are applied on load.
* Left wall and right-door geometry spawn correctly; door transitions to Forest on interact.

# BlackJack
`BlackJackGameTest` tests `BlackJackGame`
* Dealer and player are dealt 2 cards each at game start
* Player wins when under 21 and above dealer value or dealer busts
* Dealer wins when player busts or when dealer value is higher than players
* Tie when both have same value
* Ace is worth 1 if 11 would cause bust

`BlackJackScreenDisplay` does not have unit tests but has instead been tested visually. This includes:
* Dealer only displays one card until player stands
* Value displayed matches cards value
* Screen showing and hiding appropriately in game
* Main game pausing whilst playing blackjack

# WhackAMole
`WhackAMoleTest` tests `WhackAMoleGame`

### Bet Gate
* `wm:start` without "betPlaced" → shows “Place a Bet” dialog and does not start.
* `wm:start` after "betPlaced" → game starts.

### Interact toggles UI
* First `interact` → opens UI and prepares (score reset, not running yet).
* Second `interact` → hides UI and stops the game.

### Start/Stop lifecycle
* `wm:start` → sets running state and resets runtime state.
* `wm:stop` → cancels timers, hides all moles, sets running = false.
* `wm:hit` while stopped → ignored.

### Scoring & win condition
* `wm:hit` below target (score < 20) while running → continues running.
* Score ≥ 20 then `wm:hit` → stops, score resets, triggers "win", shows “You Win!”.

### Misses & lose condition
* First miss → still running.
* Second miss → stops, score resets, triggers "lose", shows “You Lose”.

### Bet state reset
* After win/lose, bet gate resets (must place a new bet to start again).


`WhackAMoleDisplay` does not have unit tests but has instead been tested visually. This includes:
* Score label updates as moles are clicked.
* Start/Stop button text toggles correctly.
* “Place a Bet” / “You Win!” / “You Lose” dialogs appear with expected text.
* Grid shows one mole at a time; moles hide when timer elapses or on Stop.
* Screen shows/hides appropriately and the main game pauses while the UI is open.

# Slots

SlotsTest tests SlotsText

* Returns null if message list is null

* Returns null if message list is empty

* Returns only element if there is one

* Always returns a value contained in the list when multiple exist

SlotsGame (entity) tested with lightweight interaction check

* Interacting with the slots entity toggles the UI (shown flag flips each time)

### SlotsDisplay

SlotsDisplay is UI so tested visually

* Balance label reflects the player’s inventory before and after spins

* Bet validation: cannot spin with bet ≤ 0

* Bet validation: cannot spin with bet greater than balance

* Payouts update balance correctly for:

* Triple match (uses symbol’s triple multiplier)

* Adjacent pair match (0–1 or 1–2, uses symbol’s pair multiplier)

* No match (only bet is deducted)

* Reel images change on each spin

* Result text uses green on win, red on loss, and white for neutral prompts

* “Bet” +/- 10 buttons update the input field correctly

* UI opens centered with dim background and “Close” hides the overlay

* Main game pauses while the slots UI is open and resumes after closing
