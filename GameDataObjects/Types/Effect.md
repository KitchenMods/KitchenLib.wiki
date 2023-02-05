# GameDataObject - Effect

## What is an Effect?

...

## What overrides can I use?

### Effect Overrides

```cs
List<IEffectProperty> Properties                                // These are the Properties for this Effect.
IEffectRange EffectRange                                        // This is the Range for this Effect.
IEffectCondition EffectCondition                                // This is the Condition for this Effect.
IEffectType EffetType                                           // This is the Type of Effect.
EffectRepresentation EffectInformation                          // This is the localisation for this Effect.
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