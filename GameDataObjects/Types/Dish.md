# GameDataObject - Dish

## What is an Dish?

...

## What overrides can I use?

### Dish Overrides

```cs
DishType Type                                                   // This decides the Type of Dish this is.
string AchievementName                                          // This is the internal Achievement ID for Steam (Useless to us.).
HashSet<Dish.IngredientUnlock> ExtraOrderUnlocks                // These are the ingredients customers can order after this Dish.
List<string> StartingNameSet                                    // These are the names which the restaurant can start with.
HashSet<Item> MinimumIngredients                                // These are the Items required for this Dish.
HashSet<Process> RequiredProcesses                              // These are the Processes required for this Dish.
HashSet<Item> BlockProviders                                    // Thses are the Items which are blocked when this Dish is active.
GameObject IconPrefab                                           // This is the Icon used in the HQ.
GameObject DisplayPrefab                                        //
List<Dish.MenuItem> ResultingMenuItems                          // These are the items customers can order when this Dish is active.
HashSet<Dish.IngredientUnlock> IngredientsUnlocks               // These are the ingredients which will unlock when this Dish is active.
HashSet<Dish> PrerequisiteDishesEditor                          // This isn't being used in the Base Game.
```

### Unlock Overrides

```cs
RewardLevel ExpReward                                           // This decides the change to experience this Unlock will have.
bool IsUnlockable                                               // When TRUE : this Unlock can appear as an option.
UnlockGroup UnlockGroup                                         //
CardType CardType                                               // This decides when this Unlock should appear as an option.
int MinimumFranshise                                            // This decides what the Minimum Franchise Tier is for this card to appear as an option.
bool IsSpecificFranchiseTier                                    // When TRUE : This card will only appear on the same franchise tier as MinimumFranshise.
DishCustomerChange CustomerMultiplier                           // This decides the change to customers this Unlock will have.
float SelectionBias                                             //
List<Unlock> HardcodedRequirements                              // These Sub Unlocks are required before this Unlock appears as an option.
List<Unlock> HardcodedBlockers                                  // These Sub Unlocks are blocked from appearing when this Unlock is active.
```

### GameDataObject Overrides

```cs
int ID                                                          // This is the unique identifier for this GameDataObject. This should not be changed.
```

### KitchenLib Overrides

```cs
string UniqueNameID                                             // This is used to generate a hashed ID.
int BaseGameDataObjectID                                        // This is used to use another GameDataObject's values as a base for this GameDataObject.
bool IsAvailableAsLobbyOption                                   // When TRUE : this Dish will appear in the HQ.
bool DestroyAfterModUninstall                                   // When TRUE : this Dish will not be kept in the Save File.
Dictionary<Locale, string> Recipe                               // This is the localisation for this Dish's recipe.
```