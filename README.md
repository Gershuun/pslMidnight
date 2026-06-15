# Bugfix: OrdersQueue.lua — nil index error on line 89

## Error

```
...ddOns/ProfessionShoppingList/modules/OrdersQueue.lua:89: attempt to index field '?' (a nil value)
```

## Root Cause

In `UpdateOrdersQueue()`, the loop iterates over `ProfessionShoppingList_Data.Recipes` to build the orders queue. For each recipe entry, it checks conditions including `app.OrderInfo[key].view.orderType` — but there is no guard ensuring `app.OrderInfo[key]` actually exists before trying to index into it.

When a recipe exists in `ProfessionShoppingList_Data.Recipes` but has no corresponding entry in `app.OrderInfo` (e.g. stale saved data, a recipe added by a work order that hasn't been fully processed yet, or a recrafted order), `app.OrderInfo[key]` is `nil`, and attempting to access `.view` on `nil` causes the crash.

## Fix

**File:** `modules/OrdersQueue.lua`, line 89

**Before:**
```lua
if recipe and recipe.professionID == professionID and recipe.orderID and app.OrderInfo[key].view.orderType == Enum.CraftingOrderType.Npc and C_CurrencyInfo.GetCurrencyInfo(concID).quantity > app.OrderInfo[key].concentrationCost then
```

**After:**
```lua
if recipe and recipe.professionID == professionID and recipe.orderID and app.OrderInfo[key] and app.OrderInfo[key].view and app.OrderInfo[key].view.orderType == Enum.CraftingOrderType.Npc and C_CurrencyInfo.GetCurrencyInfo(concID).quantity > app.OrderInfo[key].concentrationCost then
```

Two nil guards were added before the `.view.orderType` access:
- `app.OrderInfo[key]` — ensures the OrderInfo entry exists for this recipe key
- `app.OrderInfo[key].view` — ensures the `view` sub-table is populated before accessing `orderType`

Both guards use Lua's short-circuit `and` evaluation, so if either is nil the rest of the condition is skipped safely with no error.

## Reproduction Scenario

The crash is triggered when the Orders Queue panel is opened and the addon iterates recipes that include work orders (e.g. `orderID` is set) but whose `OrderInfo` entry is missing or incomplete. This can happen with:
- Stale saved variable data referencing orders that no longer exist in `OrderInfo`
- Recrafted orders (`recraft=true`) that may be processed differently
- Any order whose info hasn't been fully populated when the queue update fires
