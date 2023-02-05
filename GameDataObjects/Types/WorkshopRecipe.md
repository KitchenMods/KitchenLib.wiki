# GameDataObject - WorkshopRecipe

## What is an WorkshopRecipe?

...

## What overrides can I use?

### WorkshopRecipe Overrides

```cs
List<IWorkshopIndividualCondition> Conditions                   //
List<IWorkshopGroupCondition> GroupConditions                   //
IWorkshopProduct Output                                         //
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