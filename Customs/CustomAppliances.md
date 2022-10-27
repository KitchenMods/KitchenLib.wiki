# Custom Appliances

## What is an Appliance?

Appliances are anything you can see in the game world, including trees, walls, doors, counters, hobs, etc.

## How do I make a Custom Appliance?

To make a Custom Appliance, you need to create a class sub-classing `CustomAppliance` and register that class with `AddAppliance<>()`

## Example

```cs
namespace {
    public class MyAppliance : CustomAppliance {
        public override string Name { get { return "My Appliance"; } } //This is setting the name of the Appliance
        public override int PurchaseCost { get { return 50; } } //This is setting the price of the Appliance
    }
}
```

And in your base mod class you need to register this Appliance

```cs
public class Mod : BaseMod{
    public override void OnApplicationStart(){
        AddAppliance<MyAppliance>();
    }
}
```

## Overrides

`CustomAppliance` has a number of overrides which can be used to alter various aspects of the Custom Appliance being registered.

```cs
string Description // This is the Description of the Appliance
EntryAnimation EntryAnimation // This is the animation played when the Appliance is spawned
ExitAnimation ExitAnimation // This is the animation played when the Appliance is destroyed
bool ForceHighInteractionPriority // When TRUE this Appliance will be interacted with over another Appliance if they're in the same tile space (ie. Default & Wall spaces)
bool IsAnUpgrade // Is never used.
bool IsNonCrated // When FALSE, this Appliance will not be in a crate in the workshop.
bool IsNonInteractive // When TRUE this Appliance can't be interacted with.
bool IsPurchaseable // When FALSE this Appliance won't appear in shops.
bool IsPurchaseableAsUpgrade // When TRUE this Appliance won't appear in shops.
OccupancyLayer Layer // Determines how the Appliance is placed in the game world, ie. Default, Floor, Wall, Ceiling.
string Name // This is the Name of the Appliance
bool PreventSale // When TRUE you are unable to trash this Appliance.
int PurchaseCost // This is the cost of the Appliance
RarityTier RarityTier // This does not affect game-play, only changes the color of the blueprint border.
List<Appliance> RequiresForShop // What Appliances are required to spawn in shop.
List<Process> RequiresProcessForShop // What Processes are required to spawn in shop.
bool SellOnlyAsDuplicate // When TRUE this Appliance can only be trashed if it isn't required by another Appliance or has a copy
ShoppingTags ShoppingTags // Categories used for shop generating.
ShopRequirementFilter ShopRequirementFilter // Used to mark Appliances with special conditions to spawn in the shop.
bool SkipRotationAnimation // When TRUE the rotation animation won't play.
DecorationType ThemeRequired // Determines which cosmetic day your Appliance will spawn in.
List<Appliance> Upgrades // What can this Appliance upgrade into in a Blueprint Cabinet?
bool StapleWhenMissing // When TRUE this Appliance is guaranteed to spawn in the shop if not already owned.
PriceTier PriceTier // Determines what the price of this Appliance is (If PurchaseCost is not already set).

Item CrateItem // This determines what Item is displayed when the Appliance is in the workshop.
IEffectCondition EffectCondition // Determines when this Effect is applied.
IEffectRange EffectRange // Determines how far this Appliance affects other objects.
EffectRepresentation EffectRepresentation // Determines which Icon is shown for Effects
IEffectType EffectType // Determines what effects this Appliance has on other objects.
GameObject HeldAppliancePrefab // Sets the Prefab of the GameObject spawned when Holding the Appliance
int ID // This is the internal ID of the GDO registered (We recommend leaving this alone as we generate one anyway)
GameObject Prefab // The prefab used when placing / spawning this Appliance
List<Appliance.ApplianceProcesses> Processes // The ApplianceProcesses assigned to this Appliance
List<IApplianceProperty> Properties // The Properties assigned to this Appliance
List<Appliance.Section> Sections // Determines the headers displayed when standing over the Appliance blueprint
List<string> Tags // Each tag provided is listed on the Appliance blueprint.


* Unconfirmed information about variable.
```

We have also added a couple custom overrides to assist in other mechanics.

```cs
void OnRegister(Appliance appliance) // This is called when the actual Appliance is created as a GDO and registered.

bool ForceIsRotationPossible() { return false; } // When this returns TRUE IsRotationPossible() will run regardless of the situation.
bool IsRotationPossible(InteractionData data) { return true; } // When this returns TRUE PreRotate() and PostRotate() will run.
bool PreRotate(InteractionData data, bool isSecondary) { return false; } // When this returns TRUE the base RotateAppliance() will run. (isSecondary will return TRUE when holding SPACE_BAR)
void PostRotate(InteractionData data) { } // This fires after the rotation is complete.

bool ForceIsInteractionPossible() { return false; } // When this returns TRUE IsInteractionPossible() will run regardless of the situation.
bool IsInteractionPossible(InteractionData data) { return true; } // When this returns TRUE PreInteract() and PostInteract() will run.
bool PreInteract(InteractionData data, bool isSecondary) { return false; } // When this returns TRUE the base InteractAppliance() will run. (isSecondary will return TRUE when holding SPACE_BAR)
void PostInteract(InteractionData data) { } // This fires after the interaction is complete.
```

---

## Credits
### Ajvr
Information about `StapleWhenMissing`, and `ShopRequirementFilter`

### Rolo
Information about `OccupancyLayer`, `PreventSale`, `SellOnlyAsDuplicate`, `RarityTier`, and `ShoppingTags`