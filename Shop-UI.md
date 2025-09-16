# Description

The shop has its own screen which is displayed by the ShopScreenDisplay. The shop displays the available items in a 4x4 grid showing the icon and price of each. THe game is paused while shop is displayed. Where an icon is not given, the text name is instead shown. The shop is accessed by pressing '0' while standing near the vending machine icon.

<img width="312.5" height="554" alt="VendingMachine" src="https://github.com/user-attachments/assets/7f2c19c6-fb6f-42a3-a2bf-02ed28dee44d" />

[Source](https://www.freepik.com/premium-vector/vending-machine-pixel-art-syle-illustration_159198859.htm)

Items are purchased by clicking on their icon. The 'info' button can be pressed to show information about the item. If an error occurs, an error message is shown in a dialog box for the user to acknowledge.

## Backend

To implement shop UI, ShopFactory, ShopScreenDisplay and ItemScreenDisplay classes were made. ShopScreenDisplay uses libgdx's built in ui capabilities to create a dynamic grid containing clickable icons and info buttons. ItemScreenDisplay uses information from each CatalogEntry to display. The ShopFactory was created to link the backend and frontend of shop together to create one entity which can be interacted with  and allows events to be shared between ShopManager and ShopScreenDisplay to show errors. 

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/5f30ce7d-6f2b-4c40-9940-580f0d709532" />

## Design

The shop colours were chosen as to contrast with the background and allow the items to be easily seen. Additionally, the dark blue background suits the futuristic theme whilst the green info button conforms with the formatting of other buttons in the game.