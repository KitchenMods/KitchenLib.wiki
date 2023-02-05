# GameDataObjects

## What are GameDataObjects?

GameDataObjects are scriptable objects used in PlateUp! to create a large number of everything you see on the screen, from Appliances, Items, and even the floor you walk on.

As with everything there will be some exceptions to this rule such as Doors, and UI (There is likely more that we still haven't discovered)
<hr>

## How are GameDataObjects handled?

As we've previously established, GameDataObjects are scriptable objects, these objects are made in the Unity Editor, but we unfortunately don't have access to this, KitchenLib have built a work-around which we will explain later.

GameDataObjects all have individual IDs, and all derive from the `GameDataObject` class. These are all in a `List<GameDataObject>` and stored inside `GameData`.
This is done inside `GameDataConstructor.BuildGameData()`.
<hr>

## How can I create my own GameDataObjects?

KitchenLib has provided developers a way to create their own GameDataObjects without the need of the Unity Editor.

When creating a Custom GameDataObject you will need to create a class deriving from the Custom class.

ie. `MyNewAppliance : CustomAppliance`, each Custom GameDataObject class provides a number of fields which can be overrided allowing developers to make edits to their GameDataObject.

Once you've created this GameDataObject you'll need to register it, we suggest registering it inside of `OnPostActivate(Mod mod)` which can be overriden inside your Main class.

Each custom class has the same name as the GameDataObject it's creating, with the prefix `Custom`. ie. `Appliance` will be `CustomAppliance`

```cs
public class MyAppliance : CustomAppliance
{
    public override int BaseGameDataObject => ApplianceReferences.Hob; // This is defining an existing GameDataObject to base ours off (In this case, the Hob)
    public override string Name => "My Appliance"; // This is setting the Name for our Appliance
    public override string Description => "Super Cool Appliance!"; // This is setting the Description for our Appliance
}

public class Main : BaseMod
{
    protected override void OnPostActivate(Mod mod) // This method is called as soon as your mod is loaded.
    {
        AddGameDataObject<MyAppliance>(); // This method is what registers our GameDataObject.
    }
}
```

## CustomGameDataObject Classes

Below are some linked pages related to each type of GameDataObject, the values which can be overriden, and various details about them.

<table>
<tbody>
<tr>
<td style="text-align:center"><a class="is-internal-link is-valid-page" href="Appliance"><br>Appliance</a></td>
<td style="text-align:center"><a class="is-internal-link is-valid-page" href="CrateSet"><br>CrateSet</a></td>
<td style="text-align:center"><a class="is-internal-link is-valid-page" href="Decor"><br>Decor</a></td>
<td style="text-align:center"><a class="is-internal-link is-valid-page" href="Dish"><br>Dish</a></td>

</tr>
<tr>

<td style="text-align:center"><a class="is-internal-link is-valid-page" href="Effect"><br>Effect</a></td>
<td style="text-align:center"><a class="is-internal-link is-valid-page" href="EffectRepresentation"><br>EffectRepresentation</a></td>
<td style="text-align:center"><a class="is-internal-link is-valid-page" href="GameDifficultySettings"><br>GameDifficultySettings</a></td>
<td style="text-align:center"><a class="is-internal-link is-valid-page" href="GardenProfile"><br>GardenProfile</a></td>

</tr>
<tr>

<td style="text-align:center"><a class="is-internal-link is-valid-page" href="Item"><br>Item</a></td>
<td style="text-align:center"><a class="is-internal-link is-valid-page" href="ItemGroup"><br>ItemGroup</a></td>
<td style="text-align:center"><a class="is-internal-link is-valid-page" href="LayoutProfile"><br>LayoutProfile</a></td>
<td style="text-align:center"><a class="is-internal-link is-valid-page" href="LevelUpgradeSet"><br>LevelUpgradeSet</a></td>

</tr>
<tr>

<td style="text-align:center"><a class="is-internal-link is-valid-page" href="PlayerCosmetic"><br>PlayerCosmetic</a></td>
<td style="text-align:center"><a class="is-internal-link is-valid-page" href="Process"><br>Process</a></td>
<td style="text-align:center"><a class="is-internal-link is-valid-page" href="RandomUpgradeSet"><br>RandomUpgradeSet</a></td>
<td style="text-align:center"><a class="is-internal-link is-valid-page" href="Research"><br>Research</a></td>

</tr>
<tr>

<td style="text-align:center"><a class="is-internal-link is-valid-page" href="Shop"><br>Shop</a></td>
<td style="text-align:center"><a class="is-internal-link is-valid-page" href="ThemeUnlock"><br>ThemeUnlock</a></td>
<td style="text-align:center"><a class="is-internal-link is-valid-page" href="UnlockCard"><br>UnlockCard</a></td>
<td style="text-align:center"><a class="is-internal-link is-valid-page" href="WorkshopRecipe"><br>WorkshopRecipe</a></td>

</tr>
<tr>

<td style="text-align:center"><a class="is-internal-link is-valid-page" href=""><br>CompositeUnlockPack</a></td>
<td style="text-align:center"><a class="is-internal-link is-valid-page" href=""><br>ModularUnlockPack</a></td>
</tr>
</tbody>
</table>