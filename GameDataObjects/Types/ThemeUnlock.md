# GameDataObject - ThemeUnlock

## What is an ThemeUnlock?

...

## What overrides can I use?

### ThemeUnlock Overrides

```cs
bool IsPrimary
DecorationType Type
ThemeUnlock ParentTheme1
ThemeUnlock ParentTheme2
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