# GameDataObject - Dish

## What is an Dish?

A Dish is a type of Unlock which can be selected to provide Customers a new Item to order.

## Base Overrides

```cs
// Type is used to decide when a Customer should order this Dish.
public override DishType Type => DishType.Main;

// AchievementName is used to assign a Steam achievement to this Dish. ( Modded dishes have no use for this )
public override string AchievementName => "";

// ExtraOrderUnlocks is used to decide if a Customer should request extra Items whilst eating this Dish. ( ie. Sauce on Hotdogs )
public override HashSet<Dish.IngredientUnlock> ExtraOrderUnlocks => new HashSet<Dish.IngredientUnlock>
{
    new Dish.IngredientUnlock
    {
        MenuItem = (ItemGroup)GDOUtils.GetExistingGDO(ItemGroupReferences.PiePlated),
        Ingredient = (Item)GDOUtils.GetExistingGDO(ItemReferences.Apple)
    }
};

// StartingNameSet is used to decide the name a Restaurant when this Dish. is the first Dish.
public override List<string> StartingNameSet => new List<string>
{
    "My Dishtastic Restaurant!"
};

// MinimumIngredients is used to decide which Items ( And providers ) will spawn when selecting this Dish.
public override HashSet<Item> MinimumIngredients => new HashSet<Item>
{
    (Item)GDOUtils.GetExistingGDO(ItemReferences.Apple)
};

// RequiredProcesses is used to decide which Appliances to spawn when selecting this Dish.
public override HashSet<Process> RequiredProcesses => new HashSet<Process>
{
        (Process).GetExistingGDO(ProcessReferences.Cook)
};

// BlockProviders is used to block certain providers from existing when this Dish is selected. ( ie. Fresh Patties )
public override HashSet<Item> BlockProviders => new HashSet<Item>
{
    (Item)GDOUtils.GetExistingGDO(ItemReferences.Apple)
};

// IconPrefab is used as the Icon for this Dish's Franchise display.
public override GameObject IconPrefab => Main.bundle.LoadAsset<GameObject>("Apple");

// DisplayPrefab is used to show this Dish in the lobby.
public override GameObject DisplayPrefab =>Main.bundle.LoadAsset<GameObject>("Apple");

// ResultingMenuItems is used to decide what Items Customers can order when this Dish is selected.
public override List<Dish.MenuItem> ResultingMenuItems => new List<Dish.MenuItem>
{
    new Dish.MenuItem
    {
        Item = (Item)GDOUtils.GetExistingGDO(ItemReferences.Apple),
        Phase = MenuPhase.Main,
        Weight = 0.5f
        DynamicMenuType = DynamicMenuType.Static,
        DynamidMenuIngredient = (Item)GDOUtils.GetExistingGDO(ItemReferences.Apple)
    }
};

// *IngredientsUnlocks is used to decide which providers will appear in the shop.
public override HashSet<Dish.IngredientUnlock> IngredientsUnlocks => new HashSet<Dish.IngredientUnlock>
{
    new Dish.IngredientUnlock
    {
        MenuItem = (ItemGroup)GDOUtils.GetExistingGDO(ItemGroupReferences.PiePlated),
        Ingredient = (Item)GDOUtils.GetExistingGDO(ItemReferences.Apple)
    }
};
```

## Unlock Overrides

```cs
// ExpReward is used to decide how much XP the Player should get after the run.
public override Unlock.RewardLevel ExpReward => Unlock.RewardLevel.Small;

// IsUnlockable is used to decide if this Unlock can appear as an option.
public override bool IsUnlockable => true;

// *UnlockGroup is used to decide when this Unlock can appear as an option.
public override UnlockGroup UnlockGroup => UnlockGroup.Dish;

// CardType is used to decide information about this Unlock such as the Colour, and Icon.
public override CardType CardType => CardType.Default;

// MinimumFranchiseTier is used to decide what tier your Franchise must be for this Unlock to appear as an option.
public override int MinimumFranchiseTier => 0;

// IsSpecificFranchiseTier is used to decide if you need to be on a specific franchise tier for this Unlock to appear as an option.
public override bool IsSpecificFranchiseTier => false;

// CustomerMultiplier is used to decide how many more or less Customers will attend your Restaurant.
public override DishCustomerChange CustomerMultiplier => DishCustomerChange.LargeIncrease;

// *SelectionBias is used to decide if this Unlock should appear over another as an option.
public override float SelectianBias => 0.5f;

// HardcodedRequirements is used to decide what other Unlocks need to be active before this Unlock can appear as an option.
public override List<Unlock> HardcodedRequirements => new List<Unlock>
{
    (Unlock)GDOUtils.GetExistingGDO(DishReferences.BurgerBase)
};

// HardcodedBlockers is used to decide what other Unlocks need to be active before this Unlock can NOT appear as an option.
public override List<Unlock> HardcodedBlockers => new List<Unlock>
{
    (Unlock)GDOUtils.GetExistingGDO(DishReferences.BurgerBase)
};
```

## LocalisedGameDataObject Overrides

```cs
// InfoList is used to add localisation to the Appliance.
public override List<(Locale, UnlockInfo)> InfoList => new List<(Locale, UnlockInfo)>
{
    (Locale.English, new UnlockInfo
    {
        Name = "My Dish",
        Description = "Super Cool Dish",
        FlavourText = "Careful! It's hot!"
    })
};
```

## KitchenLib Overrides

```cs
// UniqueNameID is used to generate the ID of the GDO. THIS MUST BE UNIQUE!
public override string UniqueNameID => "My Cool GDO";

// RequiredDishItem is used to decide what this Dish uses as a permanent Item ( ie. Plates )
public override Item RequiredDishItem =>(Item)GDOUtils.GetExistingGDO(ItemReferences.Plate)

// RequiredNoDishItem is used to decide if this Dish requires an Item or not.
public override bool RequiredNoDishItem => false;

// IsAvailableAsLobbyOption is used to decide if this Dish will appear in the lobby.
public override bool IsAvailableAsLobbyOption => true;

// DestroyAfterModUninstall is used to decide if this Dish should generate an entity which will be saved.
public override bool DestroyAfterModUninstall => true;

// Recipe is used to display the Recipe text when selecting this Dish.
public override Dictionary<Locale, string> Recipe => new Dictionary<Locale, string>
{
    {
        Locale.English,
        "Chop, Cook, Plate, Serve!"
    }
};

// IconOverride is used to override the pre-defined Icon in CardType.
public override string IconOverride => "<sprite name=\"halloween\">";

// ColourOverride is used to override the pre-defined Colour in CardType.
public override Color ColourOverride => Color.Red;
```