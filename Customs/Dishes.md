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