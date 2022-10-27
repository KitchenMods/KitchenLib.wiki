# Custom Items

## What is an Item?

Items are the holdable objects you find in the game world (*typically only found during the restaurant opening times*), these items can't be placed on the floor, only on Appliances

## Overrides

`CustomItem` has a number of overrides which can be used to alter various aspects of the Custom Item being registered.

```cs
/*
 * Values without default values
 */

GameObject Prefab // The prefab used when placing / spawning this Item.
Item DirtiesTo // Determines what this Item is replaced with when Customers finish with it.
Item SplitSubItem // What Item this Item will split into.
Item SplitByComponentsHolder // When SplitByComponents is TRUE, this Item is left behind after spliting is depleted.
Item RefuseSplitWith // Old value used to prevent splitting a Wok into another Wok (No longer used)
Item DisposesTo //*Determines what this Item is replaced with when thrown out.
ItemCategory ItemCategory // Used to make sure Items are in the correct location (ie. Maps, Dishes, etc.)
ItemStorage ItemStorageFlags // Used to determine where an Item can be stored. (Mostly StackableFood to put Items in Prep Stations)
Appliance DedicatedAppliance // *The Appliance that is used to get this Item.

 /*
 * Values with default values
 */
 
List<Item.ItemProcess> DerivedProcesses // The ItemProcesses assigned to this Item - default: new List<Item.ItemProcess>()
List<IItemProperty> Properties // The properties assigned to this Item. - default: new List<IItemProperty>()
float ExtraTimeGranted // Customer will wait longer when this Item is ordered. - default: 0f
ItemValue ItemValue // Sets value for Reward - default: ItemValue.Small
int Reward // How much money is made when a Customer receives this order. - default: 1
List<Item> MayRequestExtraItems // Extra Items that can be requested after an Order is served. ie. Sauces. - default: new List<Item>()
int MaxOrderSharers // The amount of Customers this Item will satisfy. - default: 0
int SplitCount // How many times this Item can be split. - default: 0
float SplitSpeed // The speed that you can split an Item - default: 1f
List<Item> SplitDepletedItems // What this Item can turn into when splitting is depleted. - default: new List<Item>()
bool AllowSplitMerging // When TRUE Item can be split while holding another item (ie. Pizza + Plate = Pizza On Plate) - default: false
bool PreventExplicitSplit // Item must be split by the player, and not a Portioner. - default: false
bool SplitByComponents // When TRUE the Item will split by removing all of its components (ie. Stirfry) - default: false
bool SplitByCopying // When TRUE works similar to SplitByComponents although doesn't remove components from Item - default: false
bool IsIndisposable // When TRUE this Item can't be thrown out. - default: false
ToolAttachPoint HoldPose // Animation / Pose used when holding this Item. - default: ToolAttachPoint.Generic
bool IsMergableSide // When TRUE this Item can be merged into anuthing that allows a side - default: false


* Unconfirmed information about variable.
```

We have also added a couple custom overrides to assist in other mechanics.

```cs
void OnRegister(GameDataObject gameDataObject) // This is called when the actual Item is created as a GDO and registered.
```

---

## Credits
### Ajvr
Information about `ItemStorageFlags`, `ItemCategory`, `AllowSplitMerging`, `SplitByComponents`, `SplitByComponentsHolder`, `SplitByCopying`, `RefusesSplitWith`, and `IsMergableSide`

### Rolo
Information about `SplitSubItem`, `SplitByComponents `, and `SplitByComponentsHolder`