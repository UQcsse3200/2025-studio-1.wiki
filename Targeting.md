# Enemy AIs
Each enemy has it's own AI that controls its movements during the game. Each is made up of a collection of tasks, of which one will run at a time. The task that is run depends on the current game situation, which gives each a priority and the highest priority task will be run. There are two AIs that are being run in the game so far, each of which is listed and explained below. Each AI component follows the same general structure and, which is displayed in the UML diagram below. Some AI components may have additional functionality which may have additional dependencies.
<img width="536" height="274" alt="image" src="https://github.com/user-attachments/assets/101e9e0f-2820-437a-9714-32f4e7cbacbf" />


## ChatGPT AI (constant chase, visibility dependent)
This AI follows a conditional pattern. The ChatGPT enemy has two modes: slow chase and fast chase + shoot. ChatGPT will chase the player always, regardless of the distance and if the player is visible, it will chase the player in a straight line from itself to the player, not accounting for any objects in between. If the player is visible, it will chase fast and shoot projectiles and will chase slow otherwise.

<img width="131" height="243" alt="image" src="https://github.com/user-attachments/assets/28cbfae6-2ecb-47d2-baaa-c65a77aa858a" />
<img width="447" height="280" alt="Screenshot 2025-09-02 235241" src="https://github.com/user-attachments/assets/2c319157-a49c-482d-a747-f94e2ae41092" />


## Dash Attack AI
This AI follows a conditional pattern as well. The Copilot enemy has two modes: dash and wander. If there is no direct line of sight from the player to a Copilot enemy, the Copilot enemy will wander around it's current position. If the player is visible, however, it will target the player, chasing the player in dashes. It will chase at a constant speed for a given time with a cooldown in between each dash, all of which are set when the Task is instantiated.
<img width="321" height="289" alt="Screenshot 2025-09-02 234247" src="https://github.com/user-attachments/assets/d957cabc-4c4e-44fc-b41a-77fe9da5c961" />
<img width="202" height="201" alt="Screenshot 2025-09-02 234515" src="https://github.com/user-attachments/assets/dccd9c55-d59d-4280-bcea-a88e1bd1c9d4" />
