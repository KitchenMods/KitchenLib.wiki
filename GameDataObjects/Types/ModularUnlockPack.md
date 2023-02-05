# GameDataObject - ModularUnlockPack

## What is an ModularUnlockPack?

...

## What overrides can I use?

### ModularUnlockPack Overrides

```cs
List<IUnlockSet> Sets                                           //
List<IUnlockFilter> Filter                                      //
List<IUnlockSorter> Sorters                                     //
List<ConditionalOptions> ConditionalOptions                     //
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