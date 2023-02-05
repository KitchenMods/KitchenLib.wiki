# GameDataObject - Appliance

## What is an Appliance?

...

## What overrides can I use?

### GameDataObject Overrides

```cs
int ID
```

### LocalisedGameDataObject Overrides

```cs
LocalisationObject<ApplianceInfo> Info
```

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
int PurchaseCost
EntryAnimation EntryAnimation
ExitAnimation ExitAnimation
bool SkipRotationAnimarion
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
bool IsAnUpgrade
bool IsNonCrated
Item CrateItem
string Name
string Description
List<Appliance.Section> Sections
List<string> Tags
```

### KitchenLib Overrides

```cs
bool ForceIsRotationPossible
bool IsRotationPossible(InteractionData data)
bool PreRotate(InteractionData data, bool isSecondary)
void PostRotat(InteractionData data)
bool ForceIsInterationPossible
bool IsInteractionPossible
bool PreInteract(InteractionData data, bool isSecondary)
void PostInteract(InteractionData data)

string UniqueNameID
int BaseGameDataObjectID
```