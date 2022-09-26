# Custom Items

## What is an Item?

Items are the holdable objects you find in the game world (*typically only found during the restaurant opening times*), these items can't be placed on the floor, only on Appliances

## How do I make a Custom Item?

To make a Custom Item, you need to create a class sub-classing `CustomItem` and register that class with `AddItem<>()`

## Example

```cs
namespace {
    public class MyItem : CustomItem {
        public override string Name { get { return "My Item"; } } //This is setting the name of the Item
        public override bool IsIndisposable { get { return false; } } //This is setting determines weather you can throw this Item away.
    }
}
```

And in your base mod class you need to register this Item

```cs
public class Mod : BaseMod{
    public override void OnApplicationStart(){
        AddItem<MyItem>();
    }
}
```

## Overrides

`CustomItem` has a number of overrides which can be used to alter various aspects of the Custom Item being registered.

```cs
string Name //
GameObject Prefab // The prefab used when placing / spawning this Item.
List<Item.ItemProcess> Processes // *The ItemProcesses assigned to this Item.
List<Item.ItemProcess> DerivedProcesses // *The same thing as Processes?
List<IItemProperty> Properties // *The properties assigned to this Item.
float ExtraTimeGranted // *Customer will wait longer when this Item is ordered.
ItemValue ItemValue // *Sets value for Reward
int Reward // *How much money is made when a Customer receives this order.
Item DirtiesTo // *Determines what this Item is replaced with when Customers finish with it.
List<Item> MayRequestExtraItems // *Extra Items that can be requested after an Order is served. ie. Sauces.
int MaxOrderSharers // *The amount of Customers this Item will satisfy.
Item SplitSubItem // *What Item this Item will split into.
int SplitCount // *How many times this Item can be split.
float SplitSpeed // *The speed that you can split an Item
List<Item> SplitDepletedItems // *What this Item can turn into when splitting is depleted.
bool AllowSplitMerging // *Item that has been split can be returned to original holder.
bool PreventExplicitSplit // *Item must be split by the player, and not a Portioner.
bool SplitByComponents // ??
Item SplitByComponentsHolder // ??
bool SplitByCopying // ??
Item RefuseSplitWith // ??
Item DisposesTo //*Determines what this Item is replaced with when thrown out.
bool IsIndisposable // *When TRUE this Item can't be thrown out.
ItemCategory ItemCategory // *What category this Item is in.
ItemStorage ItemStorageFlags // ??
Appliance DedicatedAppliance // *The Appliance that is used to get this Item.
ToolAttachPoint HoldPose // *Animation / Pose used when holding this Item.
bool IsMergableSide // *When TRUE this Item can merge with another Item as a Side. ie. Fries, Mushroom Sauce.


* Unconfirmed information about variable.
```

We have also added a couple custom overrides to assist in other mechanics.

```cs
void OnRegister(Item item) // This is called when the actual Item is created as a GDO and registered.
```