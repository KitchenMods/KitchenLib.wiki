# GameDataObject - GardenProfile

## What is an GardenProfile?

...

## What overrides can I use?

### GardenProfile Overrides

```cs
Appliance SpawnHolder                                           // This is the Appliance used to hold the Garden
List<GardenProfile.SpawnProbability> Spawns                     // These are the possible spawns in the Garden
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