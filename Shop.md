# Shop System Overview

## Core Components
- **InventoryComponent**: Stores 5 item slots + processor (currency). Emits "add item", "remove item", "updateProcessor".
- **ItemComponent / EntityComponent**: Holds count, texture, name, type, id.
- **Catalog**: Static data (itemId, price, stackable, maxStack, bundleQty). Managed by CatalogService.
- **GameItemFactory**: Spawns entities for catalog items with proper components.
- **InventoryOps**: Helpers for stacking (addOrStack), consuming, and lookups.
- **ShopManager**: Purchase flow: validate → check funds → spawn → add/stack → debit → emit events.

## Events
- From Inventory: "add item", "remove item", "updateProcessor".
- From Shop/Ops: "stack updated", "consumed", "purchaseSucceeded", "purchaseFailed", "currencyAnimation".

## Example Flow
1. UI checks canPurchase.
2. Player buys item.  
3. ShopManager validates, spawns entity, adds/stacks via InventoryOps, debits currency.
4. Events fire → UI updates slots, counters, and animations.

[Shop UI](https://github.com/UQcsse3200/2025-studio-1/wiki/Shop-UI)
