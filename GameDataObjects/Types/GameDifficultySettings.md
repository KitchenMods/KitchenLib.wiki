# GameDataObject - GameDifficultySettings

## What is an GameDifficultySettings?

...

## What overrides can I use?

### GameDifficultySettings Overrides

```cs
bool IsActive                                                   // When TRUE : This GameDifficultySettings will be active.
float CustomersPerHourBase                                      // This is how many customers will arrive per hour.
float CustomersPerHourIncreasePerDay                            // This will decide how much CustomersPerHourBase will increase each day.
float CustomerSideChance                                        // This is the chance of a customer ordering a side.
float QueuePatienceTime                                         //
float QueuePatienceBoost                                        // 
float CustomerStarterChance                                     // This is the chance of a customer ordering a starter.
float GroupDessertChance                                        // This is the chance of a group ordering dessert.
```

### GameDataObject Overrides

```cs
int ID                                                          // This is the unique identifier for this GameDataObject. This should not be changed.
```

### KitchenLib Overrides

```cs
string UniqueNameID                                             // This is used to generate a hashed ID.
int BaseGameDataObjectID                                        // This is used to use another GameDataObject's values as a base for this GameDataObject.
```