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

