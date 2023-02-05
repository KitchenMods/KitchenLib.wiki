# GameDataObject - PlayerCosmetic

## What is an PlayerCosmetic?

...

## What overrides can I use?

### PlayerCosmetic Overrides

```cs
CosmeticType CosmeticType                                       // This is the Type of Cosmetic.
List<RestaurantSetting> CustomerSettings                        // These RestaurantSettings are where Customers will wear this Cosmetic.
bool DisableInGame                                              // When TRUE : This Cosmetic will not appear in game.
bool IsDefault                                                  // When TRUE : This will be the fallback Cosmetic.
bool BlockHats                                                  // When TRUE : this Cosmetic will disable other hats.
GameObject Visual                                               // This GameObject is the Visual for this Cosmetic
```

### LocalisedGameDataObject Overrides

```cs
LocalisationObject<CosmeticInfo> Info                          // Localisation information for this PlayerCosmetic.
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