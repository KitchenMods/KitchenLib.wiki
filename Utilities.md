# KitchenLib Utilities

KitchenLib comes with a number of QOL utilities, as well as some helper classes.

## EntityUtils

`EntityManager GetEntityManager()` - This simply provides the player with an instance of `EntityManager`

## GameObjectUtils

`GameObject GetChildObject(GameObject prefab, string path)` - This makes it easier to get a specific child of a GameObject

`GameObjectUtils.GetChildObject(MyObject, "Object/Foo/Bar")`

## MaterialsUtils

`void ApplyMaterial(GameObject prefab, string path, Material[] materials)` - This is used to apply materials to a GameObject, mostly in custom prefabs.

`MaterialsUtils.ApplyMaterial(MyPrefab, "Object/Foo/Bar", new Materials[]{ material1, material2, ...})`

`Material GetExistingMaterial(string materialName)` - This is used to get a material already in the game.

`MaterialsUtils.GetExistingMaterial("Plastic - Dark Grey")`

## ReflectionUtils

`MethodInfo GetMethod<T>(string methodName, BindingFlags flags)` - This is used to get a `MethodInfo` with built-in caching

`FieldInfo GetField<T>(string fieldName, BindingFlags flags)` - This is used to get a `FieldInfo` with built-in caching

## SpawnUtils

`Entity SpawnApplianceBlueprintAtPlayer(int id, float priceModifier, int forcePrice)` - This is used to spawn an Appliance by ID (At the host)

`Entity SpawnApplianceBlueprintAtPlayer<CustomAppliance>(float priceModifier, int forcePrice)` This is used to spawn an Appliance by class (At the host)

`Entity SpawnApplianceBlueprint(int id, float priceModifier, int forcePrice)` - This is used to spawn an Appliance by ID

`Entity SpawnApplianceBlueprint<CustomAppliance>(float priceModifier, int forcePrice)` This is used to spawn an Appliance by class