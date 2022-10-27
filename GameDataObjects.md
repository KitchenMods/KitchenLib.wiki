# What are GameDataObjects (GDOs)?

GameDataObjects are the scriptable objects used in PlateUp! to create *pretty much* everything you see in the game.

There are a number of different types of GDOs, a few being : Appliances, Items, and Dishes.

All these GDOs are stored in `GameData` and can be accessed via `GameData.Main.Get<[Appliance / Item / Dish]>()`


# Custom GameDataObjects (GDOs)

We have created some base classes to assist in making all of these custom GDOs such as.

## GameDataObjects

`CustomAppliance`, `CustomItem`, `CustomDish`

Each of these classes can be registered with `AddGameDataObject<>()`

___

## Processes

On top of Processes, we also have ApplianceProcesses and ItemProcesses. (*These are NOT GDOs but we are handling their registration in a similar method*)

`CustomApplianceProcess`, `CustomItemProcess`

These classes can be registered with `AddSubProcess<>()`

___

**Note: All of the helper methods above will return their corresponding classes.**

___