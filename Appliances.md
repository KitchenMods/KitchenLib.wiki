# Custom Appliances

To create appliances, you will need to create a class using `CustomAppliance` as a subclass, and register it `OnApplicationStart()` as done in the following example.

## Creating Custom Appliances Example
First you will need to create your Appliance class

```csharp
using KitchenLib.Appliances;
public class MyCustomAppliance : CustomAppliance
{
	public override string Name { get { return "My Custom Appliance"; } }
	public override string Description { get { return "For when the base game just.. isn't enough"; } }
}

```

Then, you will need to register this in your Mod class `OnApplicationStart()`

```csharp
public class Mod : BaseMod
{
	public override void OnApplicationStart()
	{
		base.OnApplicationStart();
		AddAppliance<MyCustomAppliance>();
	}
}

```

## Built-In Appliance Overrides
As seen in the previous example, you have access to some overrides when creating an Appliance. The following is a list of the variables.

Note: This list is not yet complete.

`string Description` - Description of the Appliance

`EntryAnimation EntryAnimation` - The animation used when the Appliance is spawned / placed

`ExitAnimation ExitAnimation` - The animation used when the Appliance is grabbed / destroyed

`bool ForceHighInteractionPriority`

`bool IsAnUpgrade`

`bool IsNonCrated`

`bool IsNonInteractive`

`bool IsPurchasable`

`bool IsPurchasableAsUpgrade`

`OccupancyLayer Layer`

`string Name` - Name of the Appliance #default: "Appliance"

`bool PreventSale`

`int PurchaseCost`

`RarityTier RarityTier`

`List<Appliance> RequiresForShop`

`List<Process> RequiresProcessForShop`

`bool SellOnlyAsDuplicate`

`ShoppingTags ShoppingTags`

`ShopRequirementFilter ShopRequirementFilter`

`bool SkipRotationAnimation` - Prevents the rotation animation from playing

`DecorationType ThemeRequired` - Appliance only spawns with a certain theme [(Exclusive, Affordable, etc.)](https://wiki.plateupgame.com/index.php/Cards#List_of_Theme_cards)

`List<Appliance> Upgrades` - What this appliance can upgrade to in a [Blueprint Cabinet](https://wiki.plateupgame.com/index.php/Appliances:BlueprintCabinet)

`bool StapleWhenMissing`

`PriceTier PriceTier`

`Item CrateItem`

`IEffectCondition EffectCondition`

`IEffectRange EffectRange`

`EffectRepresentation EffectRepresentation`

`IEffectType EffectType`

`GameObject HeldAppliancePrefab`

`int ID` - ID of the registered Appliance (Recommended: Leave blank for a generated ID)

`GameObject Prefab` - Prefab used for the Appliance model

`List<Appliance.ApplianceProcesses> Processes`

`List<IApplianceProperty>`

`List<IAppliance.Section>`

`string Tags`

## Custom Appliance Overrides

`int BaseApplianceID` - Uses all the default values of the provided Appliance ID (Done before your overrides)

`int BasePrefabID` - Uses the prefab from the provided Appliance ID (Done before your overrides)

`void OnRegister(Appliance appliance)` - Method is called once Appliance is registered

Note: `bool isSecondary` returns `true` if the player is holding `StopMoving` (Stand Still Keybind (default: Space)) 

`bool ForceIsRotationPossible()` - Force the base `IsPossible()` to the result of `IsRotationPossible()`

`bool IsRotationPossible(InteractionData data)`

`bool PreRotate(InteractionData data, bool isSecondary)` - Method is called before Appliance is rotated `return true / false` if you want to complete the base rotation code

`void PostRotate(InteractionData data)` - Method is called after Appliance is rotated

`bool ForceIsInteractionPossible()` - Force the base `IsPossible()` to the result of `IsInteractionPossible()`

`bool IsInteractionPossible(InteractionData data)`

`bool PreInteract(InteractionData data, bool isSecondary)` - Method is called before Appliance is interacted`return true / false` if you want to complete the base interaction code

`void PostInteract(InteractionData data)` - Method is called after Appliance is interacted