The Casino contains minigames which the player can play and gamble money.

## CasinoGameArea
[**Casino Room**](https://github.com/UQcsse3200/2025-studio-1/wiki/CasinoGameArea)

## Minigames

[**Blackjack**](https://github.com/UQcsse3200/2025-studio-1/wiki/Black-Jack)

[**WhackAMole**](https://github.com/UQcsse3200/2025-studio-1/wiki/Whack%E2%80%90A%E2%80%90Mole)

[**Slots**](https://github.com/UQcsse3200/2025-studio-1/wiki/Slots)

[**Pool**](https://github.com/UQcsse3200/2025-studio-1/wiki/8%E2%80%90Ball-Pool-Game)

[**Clanker Royale**](https://github.com/UQcsse3200/2025-studio-1/wiki/Clanker-Royale)

## BettingComponent

A `BettingComponent` class along with `BettingLogic` has been created. This component can be attached to games to easily add gambling.

### Usage

The constructor requires a winning multiplier (ie. double if the player earns back what they gambled for winning) and the player's inventory so currency can be accessed. 

The component opens from the "interact" event which is triggered by the `InteractComponent`. Once a bet has been placed, a "betPlaced" event is triggered so any games which use the component should start upon receiving this event. The component listens for "win", "lose" and "tie" events. It displays a dialog box telling the player how much money they won/lost for that round of the game. The component has a close button so the game should exit and display the betting component upon completion for the player to decide if they will play again or exit. 

BlackJack can be looked at as example usage. 

```blackjack.addComponent(new BettingComponent(2, player.getComponent(InventoryComponent.class)));```

### Sequence Diagram
<img width="896" height="1151" alt="GameSequence" src="https://github.com/user-attachments/assets/debd96dc-e886-4536-8f8e-5f5a25305db3" />

# Testing
[See testing page](https://github.com/UQcsse3200/2025-studio-1/wiki/Casino-Testing)