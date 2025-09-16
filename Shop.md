# Shop System Overview

---

## Core Components

### InventoryComponent
Stores 5 item slots + processor (currency).  
Emits `"add item"`, `"remove item"`, `"updateProcessor"`.

### CatalogEntry
Record describing a purchasable item: `(item Entity, price, enabled, maxStack, bundleQuantity)`.  
- `getItemName()` → reads `ItemComponent.name`  
- `getIconActor(Skin)` → builds an **ImageButton** using the item’s texture  

### CatalogService
Holds the list of `CatalogEntry`.  
- `get(entry)` returns the same instance if present  
- `list()` iterates  

### InventoryOperations
Returns slot index on success, or a negative error code that maps to `PurchaseError` 
(via `PurchaseError.fromCode()`).  
Errors returned include:  
- **LIMIT_REACHED**  
- **INVENTORY_FULL**  
- **INVALID_ITEM**  
- **UNEXPECTED**

Stacking/Insert logic:  
- `addOrStack(inventory, itemEntity, amount, maxStack)`  

### ShopManager
Validates purchases (checks funds, availability, stack limits) 
and handles transactions (charges the player, updates inventory).

### ShopScreenDisplay
Models the shop UI with a grid of items, **Close Shop** button centred, and balance bottom-right.  
Subscribes to player `updateProcessor` to keep the balance label in sync.  

- `show()` / `hide()` also pause/unpause the game 
via `ServiceLocator.getTimeSource().setPaused(...)`.  
- Shows error dialog when `purchaseFailed` fires.  

### ShopInteractComponent
Press `0` → finds nearest entity with `ShopManager` (within range) and triggers its interact event, 
which `ShopScreenDisplay` listens to.  

### ShopFactory Example
```java
Entity shop = new Entity()
  .addComponent(new PhysicsComponent())      // StaticBody
  .addComponent(new HitboxComponent())       // setAsBox + sensor
  .addComponent(new TextureRenderComponent(kioskTexture))
  .addComponent(manager)                     // ShopManager
  .addComponent(new ShopScreenDisplay(area, manager));
shop.create();
```
---

## Shop UI
See **[Shop UI](https://github.com/UQcsse3200/2025-studio-1/wiki/Shop-UI)**

## Testing
See **link**


## Events
- From Inventory: "add item", "remove item", "updateProcessor".
- From Shop/Ops: "stack updated", "consumed", "purchaseSucceeded", "purchaseFailed", "currencyAnimation".

## Example Flow
1. Player presses 0 near a shop → ShopInteractComponent triggers the shop’s interact.
2. ShopScreenDisplay handles interact → show() (also pauses the game). 
3. Player clicks an item icon → ShopManager.purchase(...).
4. If valid and funds sufficient → InventoryOperations.addOrStack(...) succeeds → processors debited.
   If not → purchaseFailed event is emitted and the UI shows a message.
5. Inventory/UI react to events (updateProcessor, update item count) and refresh visuals.

## How To Place A Shop
```java
CatalogService catalog = new CatalogService(myEntries);
ShopManager manager = new ShopManager(catalog);
Entity shop = ShopFactory.createShop(forestArea, manager, "images/kiosk.png");
ServiceLocator.getEntityService().register(shop);
```
## Add A Catalog Item
1. Create an Entity with ItemComponent (set name, texture, initial count).
2. Wrap it in CatalogEntry(item, price, enabled, maxStack, bundleQuantity).
3. Add to CatalogService’s list.

## Player UML
<img width="1900" height="991" alt="uml" src="https://github.com/user-attachments/assets/a0645395-02e1-4481-a940-829cb2c2975d" />


