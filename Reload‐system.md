# Reload System

The reload system introduces ammunition as a scarce resource in the game, forcing the user to play with more consideration. The ammunition system runs primarily on two components: the magazine component for a given weapon and the ammo stats for the player. The following UML diagram summarises how these additional components have been implemented into the code
<img width="1066" height="684" alt="Untitled Diagram drawio (1)" src="https://github.com/user-attachments/assets/8fc11c44-02ba-4967-8b82-884096082bc8" />

The magazine component stores information regarding the bullets loaded into its weapon entity. The magazine component stores the weapon's current amount of ammo, which can be either retrieved or set. It can also be reloaded, which replenishes the weapon's ammunition from the player's reserve ammo. This can be executed using the keybind "Q". The reload sequence takes 1.5 sequence, in which the user cannot shoot or reload. 

The AmmoStatsComponent tracks the player's reserve ammo. Upon defeating an enemy enemy, there is a 1/4 chance of the player's current ammunition being replenished by 30 rounds. The player's reserve ammo as well as the ammo within their current weapon is displayed in the UI in the top left corner, as seen in the image below:

<img width="273" height="246" alt="image" src="https://github.com/user-attachments/assets/8bfe4ce6-d97e-4ea2-a24a-9a771f04166c" />





