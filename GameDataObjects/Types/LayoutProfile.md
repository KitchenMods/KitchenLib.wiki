# GameDataObject - LayoutProfile

## What is an LayoutProfile?

...

## What overrides can I use?

### LayoutProfile Overrides

```cs
LayoutGraph Graph
int MaximumTables
List<GameDataObject> RequiredAppliances
GameDataObject Table
GameDataObject Counter
Appliance ExternalBin
Appliance WallPiece
Appliance InternalWallPiece
Appliance StreetPiece
LocalisationObject<BasicInfo> Info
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