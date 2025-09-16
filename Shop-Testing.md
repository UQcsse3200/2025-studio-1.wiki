# Team-4 Shop: Testing Overview

---

## CatalogEntryTest

### Constructor Validation
- Rejects `null` item  
- Rejects non-positive `price` or `bundleQuantity`  
- Rejects `maxStack < 1`  

### Accessors
- `getItem()`  
- `getItemName()`  
- Record fields correctly echo constructor values  

---

## InventoryOperationsTest

### addOrStack(...)
- Inserts into empty inventory  
- Rejects when inventory is full  

### Stacking
- Updates count within `maxStack`  
- Rejects when addition would exceed `maxStack`  

### Failure Codes
- Invalid inputs (`null`s, non-positive amount/maxStack)  
- Missing `ItemComponent`  

---

## ShopManagerTest

### Success Path
- Funds debited  
- Item added/stacked  

### Failures
- **INSUFFICIENT_FUNDS**  
- **NOT_FOUND**  
- **DISABLED**  
- **INVENTORY_FULL**  
- **LIMIT_REACHED**  
- **UNEXPECTED** (no inventory)  

### Error Mapping
- Ensures error codes from `InventoryOperations` map correctly via `PurchaseError.fromCode(...)`  

---

## ShopScreenDisplayTest (Basic)

- `show()` pauses the game  
- `hide()` unpauses  
- UI layout deliberately out of scope (see separate UI tests)  

---

## ShopInteractComponentTest (Basic)

- Pressing `0` triggers interact on nearest `ShopManager` within range  
- Ignores non-zero keys  
- Returns `false` when nothing is in range  

## Not Covered
PurchaseError: Pure enum + integer codes. There’s no logic beyond constants. We already assert specific failure modes in ShopManager/InventoryOperations tests, which indirectly verify we’re using the right enum values.

PurchaseResult: Immutable record with two static constructors (ok(...), fail(...)). Again, no behaviour beyond data holding.

CatalogService: The lookup is implicitly covered by ShopManager tests (where catalog.get(item) must return the same entry to proceed). Standalone tests would just repeat that record equality works.
