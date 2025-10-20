# Description

The blackjack game can be accessed in the casino at the table which says blackjack. The game begins with the player placing a bet. The player is then shown their first 2 cards and the dealers first card along with the values of each of their hands. The player can choose to hit or stand and once the player stands or busts, the dealer has their turn. The goal is to be closest to value of 21 without exceeding it. If a player gets a 'blackjack' which is an ace and a card with a value of 10, they always win.


<img width="1536" height="1024" alt="blackjack_table" src="https://github.com/user-attachments/assets/8f915348-dd2b-4be7-a9d0-02f512589f9e" />

Sprite created by ChatGPT

## Gameplay

The game has a dealer and player hand initially. The player can choose to hit, stand, double and if possible, split, on their first turn. 'Double' doubles the players bet then draws another card and automatically ends the hand and either goes to the next hand if split, or to the dealers turn. 

'Split' allows the player to create another hand by splitting their 2 cards which have the same value. The current hand in play is highlighted with a green box. When the player splits, an additional bet is taken from their inventory and they are paid for each hand that wins.

<img width="822" height="1018" alt="Screenshot 2025-10-20 at 9 48 22 pm" src="https://github.com/user-attachments/assets/ac57526b-cb05-4380-ada0-fd08c73df1a2" />

The player wins their hand if:
* Value is smaller than or equal to 21 and larger than dealers hand
* Dealer busts and player does not
* Player gets a blackjack

If there is a tie ie. dealer and player have same value, the bet is returned to the player.

Split showing active hand:

<img width="763" height="278" alt="Screenshot 2025-10-20 at 9 48 35 pm" src="https://github.com/user-attachments/assets/be007e8d-f84c-408e-95fc-36a176f66235" />



## Game UI
The game uses card sprites from [here](https://screamingbrainstudios.itch.io/poker-pack)

# Backend
To create the game, multiple classes and enums were created to mimic a deck of cards. These are: `Hand, Deck, Card, Suit, Rank`. These classes are used to build the deck of cards and also each player and dealer hand of cards.

The game has a logic and display class.

## BlackJackGame

`BlackJackGame` handles all game logic and communicates with the display class through events such as `displayResult`. 

## BlackJackScreenDisplay

This class displays the blackjack game and creates all buttons and renders card images. The BlackJackGame is an attribute of the class so methods are directly accessed from this class. 



