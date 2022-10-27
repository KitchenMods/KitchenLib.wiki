# Index
[Appliances](https://github.com/KitchenMods/KitchenLib/wiki/CustomGameDataObjects#appliances)

[CrateSets](https://github.com/KitchenMods/KitchenLib/wiki/CustomGameDataObjects#cratesets)

[Decors](https://github.com/KitchenMods/KitchenLib/wiki/CustomGameDataObjects#decors)

[Dishes](https://github.com/KitchenMods/KitchenLib/wiki/CustomGameDataObjects#dishes)

<br><br>

# Appliances

## What is an Appliance?

Appliances are anything you can see in the game world, including trees, walls, doors, counters, hobs, etc.

## Overrides

`CustomAppliance` has a number of overrides which can be used to alter various aspects of the Custom Appliance being registered.

```cs
/*
 * Values without default values
 */

GameObject Prefab // The prefab used when placing / spawning this Appliance
GameObject HeldAppliancePrefab // Sets the Prefab of the GameObject spawned when Holding the Appliance
IEffectRange EffectRange // Determines how far this Appliance affects other objects.
IEffectCondition EffectCondition // Determines when this Effect is applied.
IEffectType EffectType // Determines what effects this Appliance has on other objects.
EffectRepresentation EffectRepresentation // Determines which Icon is shown for Effects
OccupancyLayer Layer // Determines how the Appliance is placed in the game world, ie. Default, Floor, Wall, Ceiling.
EntryAnimation EntryAnimation // This is the animation played when the Appliance is spawned
ExitAnimation ExitAnimation // This is the animation played when the Appliance is destroyed
DecorationType ThemeRequired // Determines which cosmetic day your Appliance will spawn in.
ShopRequirementFilter ShopRequirementFilter // Used to mark Appliances with special conditions to spawn in the shop.
Item CrateItem // This determines what Item is displayed when the Appliance is in the workshop.

/*
 * Values with default values
 */
 
List<Appliance.ApplianceProcesses> Processes // The ApplianceProcesses assigned to this Appliance - default: new List<Appliance.ApplianceProcesses>()
List<IApplianceProperty> Properties // The Properties assigned to this Appliance - default: new List<IApplianceProperty>()
bool IsNonInteractive // When TRUE this Appliance can't be interacted with. - default: false
bool ForceHighInteractionPriority // When TRUE this Appliance will be interacted with over another Appliance if they're in the same tile space (ie. Default & Wall spaces) - default: false
int PurchaseCost // This is the cost of the Appliance - default: 0
bool SkipRotationAnimation // When TRUE the rotation animation won't play. - default: false
bool IsPurchaseable // When FALSE this Appliance won't appear in shops. - default: false
bool IsPurchaseableAsUpgrade // When TRUE this Appliance won't appear in shops. - default: false
ShoppingTags ShoppingTags // Categories used for shop generating. - default: ShoppingTags.None
RarityTier RarityTier // This does not affect game-play, only changes the color of the blueprint border. - default: RarityTier.Common
PriceTier PriceTier // Determines what the price of this Appliance is (If PurchaseCost is not already set). - default: PriceTier.Medium
List<Appliance> RequiresForShop // What Appliances are required to spawn in shop. - default: new List<Appliance>()
List<Process> RequiresProcessForShop // What Processes are required to spawn in shop. - default: new List<Process>()
bool StapleWhenMissing // When TRUE this Appliance is guaranteed to spawn in the shop if not already owned. - default: false
bool SellOnlyAsDuplicate // When TRUE this Appliance can only be trashed if it isn't required by another Appliance or has a copy - default: false
bool PreventSale // When TRUE you are unable to trash this Appliance. - default: false
List<Appliance> Upgrades // What can this Appliance upgrade into in a Blueprint Cabinet? - default: new List<Appliance>()
bool IsAnUpgrade // Is never used. - default: false
bool IsNonCrated // When FALSE, this Appliance will not be in a crate in the workshop. - default: false
string Name // This is the Name of the Appliance - default: "Appliance"
string Description // This is the Description of the Appliance - default: "A little something for your restaurant"
List<Appliance.Section> Sections // Determines the headers displayed when standing over the Appliance blueprint - default: new List<Appliance.Section>()
List<string> Tags // Each tag provided is listed on the Appliance blueprint. - default: new List<string>()


* Unconfirmed information about variable.
```

We have also added a couple custom overrides to assist in other mechanics.

```cs
void OnRegister(GameDataObject gameDataObject) // This is called when the actual Appliance is created as a GDO and registered.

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


<br><br>
# CrateSets

## What is a CrateSet?

We have no information on CrateSet as none exist and aren't used in-game.

## Overrides

`CustomCrateSet` has a number of overrides which can be used to alter various aspects of the Custom CrateSet being registered.

```cs
/*
 * Values with default values
 */
 
List<Appliance> Options // - default: new List<Appliance>()


* Unconfirmed information about variable.
```

We have also added a couple custom overrides to assist in other mechanics.

```cs
void OnRegister(GameDataObject gameDataObject) // This is called when the actual CrateSet is created as a GDO and registered.
```


<br><br>
# Decors

## What is an Decor?

Decors are the different types of wallpapers and floorings used throughout the map.

## Overrides

`CustomDecor` has a number of overrides which can be used to alter various aspects of the Custom Decor being registered.

```cs
/*
 * Values without default values
 */

Material Material // The Material used to display the Decor 
Appliance ApplicatorAppliance //The Appliance is used to apply this Decor
LayoutMaterialType Type // The type of Decor this is (ie. Flooring / Wallpaper)

/*
 * Values with default values
 */
 
bool IsAvailable // When TRUE this Decor is available in the Shop - default : false


* Unconfirmed information about variable.
```

We have also added a couple custom overrides to assist in other mechanics.

```cs
void OnRegister(GameDataObject gameDataObject) // This is called when the actual Decor is created as a GDO and registered.
```


<br><br>
# Dishes

## What is an Dish?

Dishes are the different types of wallpapers and floorings used throughout the map.

## Overrides

`CustomDish` has a number of overrides which can be used to alter various aspects of the Custom Decor being registered.

```cs
/*
 * Values without default values
 */

DishType Type // What type of Dish this is? (ie. Base, Main, Side, etc.)
GameObject IconPrefab
GameObject DisplayPrefab

/*
 * Values with default values
 */
 
string AchievementName // The name of the achievement assigned in Steam - default: ""
List<Dish.MenuItem> UnlocksMenuItems // What menu items are unlocked - default: new List<Dish.MenuItem>()
HashSet<Dish.IngredientUnlock> UnlocksIngredients // What ingredients are unlocked - default: new HashSet<Dish.IngredientUnlock>()
HashSet<Dish.IngredientUnlock> ExtraOrderUnlocks // What extra orders are unlocked - default: new HashSet<Dish.IngredientUnlock>()
List<string> StartingNameSet // The names the restaurant can start as when this is the first dish. - default: new List<string>()
HashSet<Item> MinimumIngredients // *What items are required for this Dish - default: new HashSet<Item>()
HashSet<Process> RequiredProcesses // What Processes are required for this Dish - default: new HashSet<Process>()
HashSet<Item> BlockProviders // What Item Providers to block from functioning. - default: new HashSet<Item>()
HashSet<Dish> PrerequisiteDishes // *What Dishes are required for this Dish - default: new HashSet<Dish>()


* Unconfirmed information about variable.
```

We have also added a couple custom overrides to assist in other mechanics.

```cs
void OnRegister(GameDataObject gameDataObject) // This is called when the actual Decor is created as a GDO and registered.
```