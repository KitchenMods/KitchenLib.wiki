# GameDataObject - Decor

## What is an Decor?

...

## What overrides can I use?

### Decor Overrides

```cs
Material Material                                               // This is the Material used for this Decor.
Appliance ApplicatorAppliance                                   // This is the Appliance used to apply this Decor.
LayoutMaterialType Type                                         // This is the Type of Decor. 
bool IsAvailable                                                // When TRUE : this Decor will appear as an option in the shop.
```

### GameDataObject Overrides

```cs
int ID                                                          // This is the unique identifier for this GameDataObject. This should not be changed.
```

### KitchenLib Overrides

```cs
string UniqueNameID                                             // This is used to generate a hashed ID.
int BaseGameDataObjectID                                        // This is used to use another GameDataObject's values as a base for this GameDataObject.
```