# GameDataObject - CompositeUnlockPack

## What is an CompositeUnlockPack?

...

## What overrides can I use?

### CompositeUnlockPack Overrides

```cs
List<UnlockPack> Packs
```

### Unlock Overrides

```cs
RewardLevel ExpReward
bool IsUnlockable
UnlockGroup UnlockGroup
CardType CardType
int MinimumFranshise
bool IsSpecificFranchiseTier
DishCustomerChange CustomerMultiplier
float SelectionBias
List<Unlock> HardcodedRequirements
List<Unlock> HardcodedBlockers
```

### LocalisedGameDataObject Overrides

```cs
LocalisationObject<ApplianceInfo> Info
```

### GameDataObject Overrides

```cs
int ID
```

### KitchenLib Overrides

```cs
string UniqueNameID
int BaseGameDataObjectID
```