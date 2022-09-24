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
bool ForceHighInteractionPriority //
bool IsAnUpgrade //
bool IsNonCrated //
bool IsNonInteractive //
bool IsPurchaseable //
bool IsPurchaseableAsUpgrade //
OccupancyLayer Layer //
string Name // This is the Name of the Appliance
bool PreventSale //
int PurchaseCost // This is the cost of the Appliance
RarityTier RarityTier //
List<Appliance> RequiresForShop //
List<Process> RequiresProcessForShop //
bool SellOnlyAsDuplicate //
ShoppingTags ShoppingTags //
ShopRequirementFilter ShopRequirementFilter //
bool SkipRotationAnimation // When TRUE the rotation animation won't play.
DecorationType ThemeRequired // Determines which cosmetic day your Appliance will spawn in.
List<Appliance> Upgrades // What can this Appliance upgrade into in a Blueprint Cabinet?
bool StapleWhenMissing //
PriceTier PriceTier //

Item CrateItem //
IEffectCondition EffectCondition //
IEffectRange EffectRange //
EffectRepresentation EffectRepresentation //
IEffectType EffectType //
GameObject HeldAppliancePrefab //
int ID // This is the internal ID of the GDO registered (We recommend leaving this alone as we generate one anyway)
GameObject Prefab // The prefab used when placing / spawning this Appliance
List<Appliance.ApplianceProcesses> Processes // The ApplianceProcesses assigned to this Appliance
List<IApplianceProperty> Properties // The Properties assigned to this Appliance
List<Appliance.Section> Sections //
List<string> Tags //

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