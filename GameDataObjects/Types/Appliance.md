# GameDataObject - Appliance

## What is an Appliance?

...

## What overrides can I use?

### Appliance Overrides

```cs
GameObject Prefab
GameObject HeldAppliancePrefab
List<Appliance.ApplianceProcess> Processes
List<IApplianceProperty> Properties
IEffectRange EffectRange
IEffectCondition EffectCondition
IEffectType EffectType
EffectRepresentation EffectRepresentation
bool IsNonInteractive
OccupancyLayer Layer
bool ForceHighInteractionPriority
EntryAnimation EntryAnimation
ExitAnimation ExitAnimation
bool SkipRotationAnimation
bool IsPurchasable
bool IsPurchasableAsUpgrade
DecorationType ThemeRequired
ShoppingTags ShoppingTags
RarityTier RarityTier
PriceTier PriceTier
ShopRequirementFilter ShopRequirementFilter
List<Appliance> RequiresForShop
List<Process> RequiresProcessForShop
bool StapleWhenMissing
bool SelOnlyAsDuplicate
bool PreventSale
List<Appliance> Upgrades
bool IsNonCrated
Item CrateItem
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