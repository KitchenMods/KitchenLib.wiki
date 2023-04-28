# GameDataObject - CompositeUnlockPack

## What is an CompositeUnlockPack?

A CompositeUnlockPack is a bundle of unlocks.

## Base Overrides

```cs
// Packs is used to decide what unlock packs to include in this CompositeUnlockPack.
public override List<UnlockPack> Packs => new List<UnlockPack>
{
    (CompositeUnlockPack)GDOUtils.GetExistingGDO(ModularUnlockPackReferences.FebruarySpecialCard),
    (CompositeUnlockPack)GDOUtils.GetExistingGDO(ModularUnlockPackReferences.HalloweenCards)
};
```

## KitchenLib Overrides

```cs
// UniqueNameID is used to generate the ID of the GDO. THIS MUST BE UNIQUE!
public override string UniqueNameID => "My Cool GDO";
```