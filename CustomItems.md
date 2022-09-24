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
GameObject Prefab //
List<Item.ItemProcess> Processes //
List<Item.ItemProcess> DerivedProcesses //
List<IItemProperty> Properties //
float ExtraTimeGranted //
ItemValue ItemValue //
Item DirtiesTo //
List<Item> MayRequestExtraItems //
int MaxOrderSharers //
Item SplitSubItem //
int SplitCount //
float SplitSpeed //
List<Item> SplitDepletedItems //
bool AllowSplitMerging //
bool PreventExplicitSplit //
bool SplitByComponents //
Item SplitByComponentsHolder //
bool SplitByCopying //
Item RefuseSplitWith //
Item DisposesTo //
bool IsIndisposable //
ItemCategory ItemCategory //
ItemStorage ItemStorageFlags //
Appliance DedicatedAppliance //
ToolAttachPoint HoldPose //
bool IsMergableSide //
```

We have also added a couple custom overrides to assist in other mechanics.

```cs
void OnRegister(Item item) // This is called when the actual Appliance is created as a GDO and registered.
```