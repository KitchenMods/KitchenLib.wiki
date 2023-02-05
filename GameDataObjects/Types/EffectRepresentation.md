# GameDataObject - EffectRepresentation

## What is an EffectRepresentation?

...

## What overrides can I use?

### LocalisedGameDataObject Overrides

```cs
LocalisationObject<EffectInfo> Info                             // This is the localisation for this EffectRepresentation.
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