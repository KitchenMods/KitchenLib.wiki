# What are GameDataObjects (GDOs)?

GameDataObjects are the scriptable objects used in PlateUp! to create *pretty much* everything you see in the game.

There are a number of different types of GDOs, a few being : Appliances, Items, and Dishes ( *Full list below* ).

All these GDOs are stored in `GameData` and can be accessed via `GameData.Main.Get< [Appliance / Item / Dish] >()`

<br><br>

# Custom GameDataObjects (GDOs)

We have created some base classes to assist in making all of these custom GDOs such as.

## GameDataObjects

`CustomAppliance`, `CustomItem`, `CustomDish`, etc.

Each of these classes can be registered with `AddGameDataObject<>()`

---

## Processes

On top of Processes, we also have ApplianceProcesses and ItemProcesses. (*These are NOT GDOs but we are handling their registration in a similar method*)

`CustomApplianceProcess`, `CustomItemProcess`

These classes can be registered with `AddSubProcess<>()`

---

**Note: All of the helper methods above will return their corresponding classes.**

---

<br><br>

## Creating Custom GameDataObjects (GDOs)

To create a custom GDO you will need to create a new class for each GDO, basing off KitchenLib's built-in helper classes.

All Custom GDOs have the following fields.

```cs
int ID // The ID used to reference the GDO (Leave this as default to generate an ID on runtime\)
string UniqueNameID // This is used to generate an ID at runtime if ID is default.
int BaseGameDataObjectID // This is used to use another GDO as a base for a custom - default: -1
```

```cs
public class ExampleAppliance : CustomAppliance
{
    public override string UniqueNameID { get { return "myexampleappliance"; } } // Setting the UniqueNameID ( Used to generate GDO ID )
    public override string Name { get { return "My Example Appliance"; } } // Setting the name of the Appliance
    public override PriceTier { get { return PriceTier.Cheap; } } // Setting the Price of the Appliance

    public override void OnRegister(GameDataObject gameDataObject)
    {
        Mod.Log("Registered: " + gameDataObject.UniqueNameID);
    }
}
```

<br><br>

## Registering Custom GameDataObjects (GDOs)

To register Custom GDOs there are 2 different ways to do it depending on what version of KitchenLib you're using.

### Register with MelonLoader

```cs
public class Mod : BaseMod
{
    public override void OnInitializeMelon()
    {
        AddGameDataObject<GameDataObject>();
    }
}
```

### Register with BepInEx

```cs
public class Mod : BaseMod
{
    void OnStart()
    {
        AddGameDataObject<GameDataObject>();
    }
}
```

<br><br>

# List of GameDataObject Types

These are all the types of GameDataObject as of update `1.1.0`

```
Appliance
CrateSet
Decor
Dish
Effect
EffectRepresentation
GameDifficultySettings
GardenProfile
Item
ItemGroup
LayoutProfile
LevelUpgradeSet
PlayerCosmetic
Process
RandomUpgradeSet
Research
Shop
ThemeUnlock
Unlock
UnlockCard
WorkshopRecipe
CustomUnlockPack
CustomCompositeUnlockPack
CustomModularUnlockPack
```