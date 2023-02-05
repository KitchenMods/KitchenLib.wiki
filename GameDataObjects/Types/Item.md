# GameDataObject - Item

## What is an Item?

...

## What overrides can I use?

### Item Overrides

```cs
GameObject Prefab
List<Item.ItemProcess> Processes
List<IItemProperty> Properties
float ExtraTimeGranted
ItemValue ItemValue
Item DirtiesTo
List<Item> MayRequestExtraItems
int MaxOrderSharers
Item SplitSubItem
int SplitCount
float SplitSpeed
List<Item> SplitDepletedItems
bool AllowSplitMerging
bool PreventExplicitSplit
bool SplitByComponents
Item SplitByComponentsHolder
bool SplitByCopying
Item RefuseSplitWith
Item DisposesTo
bool IsIndisposable
ItemCategory ItemCategory
ItemStorage ItemStorageFlags
Appliance DedicatedProvider
ToolAttachPoint HoldPose
bool IsMergableSide
Item ExtendedDirtItem
```

### GameDataObject Overrides

```cs
int ID
```

### KitchenLib Overrides

```cs
string UniqueNameID
int BaseGameDataObjectID
string ColourBlindTag
```