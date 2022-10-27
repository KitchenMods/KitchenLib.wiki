# Decors

## What is an Decor?

Decors are the different types of wallpapers and floorings used throughout the map.

## Overrides

`CustomDecor` has a number of overrides which can be used to alter various aspects of the Custom Decor being registered.

```cs
/*
 * Values without default values
 */

Material Material // The Material used to display the Decor 
Appliance ApplicatorAppliance //The Appliance is used to apply this Decor
LayoutMaterialType Type // The type of Decor this is (ie. Flooring / Wallpaper)

/*
 * Values with default values
 */
 
bool IsAvailable // When TRUE this Decor is available in the Shop - default : false


* Unconfirmed information about variable.
```

We have also added a couple custom overrides to assist in other mechanics.

```cs
void OnRegister(GameDataObject gameDataObject) // This is called when the actual Decor is created as a GDO and registered.
```