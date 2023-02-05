# GameDataObject - Shop

## What is an Shop?

...

## What overrides can I use?

### Shop Overrides

```cs
List<Appliance> Stock                                           // These are the Appliances available.
List<Decor> Decors                                              // These are the Decors availabe.
ShopType Type                                                   // This is the Type of Shop.
int ItemsForSaleCount                                           // This is how many Appliances are for sale.
int WallpapersForSaleCount                                      // This is how many Decors are for sale.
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