# GameDataObject - Dish

## What is an Dish?

...

## What overrides can I use?

### Dish Overrides

```cs
DishType Type
string AchievementName
HashSet<Dish.IngredientUnlock> ExtraOrderUnlocks
List<string> StartingNameSet
HashSet<Item> MinimumIngredients
HashSet<Process> RequiredProcesses
HashSet<Item> BlockProviders
GameObject IconPrefab
GameObject DisplayPrefab
List<Dish.MenuItem> ResultingMenuItems
HashSet<Dish.IngredientUnlock> IngredientsUnlocks
HashSet<Dish> PrerequisiteDishesEditor
```

### Unlock Overrides

```cs
RewardLevel ExpReward
bool IsUnlockable
UnlockGroup UnlockGroup
CardType CardType
int MinimumFranchiseTier
bool IsSpecificFranchiseTier
DishCustomerChance CustomerMultiplier
float SelectionBias
List<Unlock> HardcodedRequirements
List<Unlock> HardcodedBlockers
```

### GameDataObject Overrides

```cs
int ID
```

### KitchenLib Overrides

```cs
string UniqueNameID
int BaseGameDataObjectID
bool IsAvailableAsLobbyOption
bool DestroyAfterModUninstall
Dictionary<Locale, string> Recipe
```