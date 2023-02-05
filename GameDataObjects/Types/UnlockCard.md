# GameDataObject - UnlockCard

## What is an UnlockCard?

...

## What overrides can I use?

### UnlockCard Overrides

```cs
List<UnlockEffect> Effects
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
```