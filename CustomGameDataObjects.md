# Custom GameDataObjects (GDOs)

A number of things in PlateUp are registered as a `GameDataObject` such as Appliances, Items, Processes, etc.

We have created some `abstract` classes to assist in making these custom GDOs:

`CustomAppliance`, `CustomItem`, `CustomProcess`.

Alongside these classes, we have also provided some helper methods to register the GDOs.xd

`AddAppliance<CustomAppliance>()`, `AddItem<CustomItem>()`, `AddProcess<CustomProcess>()`.

On top of Processes, we also have ApplianceProcesses and ItemProcesses. (*These are NOT GDOs but we are handling their registration in a similar method*)

`AddItemProcess<CustomItemProcess>()`, `AddApplianceProcess<CustomApplianceProcess>()`

**Note: All of the helper methods above will return their corresponding classes.**

---

## Custom Appliances

### What is an Appliance?

Appliances are anything you can see in the game world, including trees, walls, doors, counters, hobs, etc.

### How do I make a Custom Appliance?

To make a Custom Appliance, you need to register a new GDO as explained above with `AddAppliance<>()`

An example on Custom Appliances can be found [here](https://github.com/KitchenMods/KitchenLib/wiki/CustomAppliances)

---

## Custom Items

### What is an Item?

Items are the holdable objects you find in the game world (*typically only found during the restaurant opening times*), these items can't be placed on the floor, only on Appliances

### How do I make a Custom Item?

To make a Custom Item, you need to register a new GDO as explained above with `AddItem<>()`

An example on Custom Items can be found [here](https://github.com/KitchenMods/KitchenLib/wiki/CustomItems)

---

## Custom Processes

### What is a Process?

Processes are how Items change their type, allowing for operations such as Cooking, Chopping, etc.

*Most* Processes are accompanied by ItemProcesses and ApplianceProcesses (*Applied to their correct GDOs*)

The main goal of a Process is to assign an Icon and GDO ID

### How do I make a Custom Process?

To make a Custom Process, you need to register a new GDO as explained above with `AddProcess<>()`

An example on Custom Processes can be found ***here***

---

### What is an Appliance Process?

An ApplianceProcess is a type of process assigned to Appliances, which is used to determine what Process is to use, alongside some other information.

### What is an Item Process?

An ItemProcess is a type of process assigned to Items, which is used to determine what Process, will affect the item, and what effect if will have on the item.

### How do I make a Custom ApplianceProcess or ItemProcess?

These Process variants aren't GDOs like regular Processes, although we're registering them in a very similar way with `AddItemProcess<>()` and `AddApplianceProcess<>()`

An example on Custom Appliance/Item Processes can be found ***here***