# GameDataObject - Appliance

## What is an Appliance?

...

## What overrides can I use?

### Appliance Overrides

```cs
GameObject Prefab                                               // This is the GameObject used as the Appliance's visuals.
GameObject HeldAppliancePrefab                                  // This is the GameObject used as the visual when the Appliance is being held.
List<Appliance.ApplianceProcess> Processes                      // These are the Processes which this Appliance can enable.
List<IApplianceProperty> Properties                             // These are the Properties attached to this Appliance.
IEffectRange EffectRange                                        // This is the range of any attached Effects.
IEffectCondition EffectCondition                                // This is the condition of any attached Effects.
IEffectType EffectType                                          // This is the type of any attached Effects.
EffectRepresentation EffectRepresentation                       // This is the representation of any attached Effects.
bool IsNonInteractive                                           // When TRUE : this Appliance can't be interacted with.
OccupancyLayer Layer                                            // This is the Layer that the Appliance will be placed on in the world.
bool ForceHighInteractionPriority                               // 
EntryAnimation EntryAnimation                                   // This is the animation played when the Appliance is placed.
ExitAnimation ExitAnimation                                     // This is the animation played when the Appliance is destroyed or picked up.
bool SkipRotationAnimation                                      // When TRUE : this Appliance won't have a rotation animation.
bool IsPurchasable                                              // When TRUE : this Appliance will be purchasable.
bool IsPurchasableAsUpgrade                                     //
DecorationType ThemeRequired                                    // This decides if the Appliance will spawn on a decoration day, or regular day.
ShoppingTags ShoppingTags                                       //
RarityTier RarityTier                                           // This decides the colour of the blueprint to sell this Appliance.
PriceTier PriceTier                                             // This decides the price of this Appliance.
ShopRequirementFilter ShopRequirementFilter                     //
List<Appliance> RequiresForShop                                 // These Sub Appliances are required for this Appliance to spawn in the Shop.
List<Process> RequiresProcessForShop                            // These Processes are required for this Appliance to spawn in the Shop.
bool StapleWhenMissing                                          // When TRUE : this Appliance will have a higher chance to spawn in the Shop if not already owned.
bool SelOnlyAsDuplicate                                         //
bool PreventSale                                                // When TRUE : this Appliance will not be able to be removed.
List<Appliance> Upgrades                                        // These Sub Appliances are what this Appliance can upgrade to in a Blueprint Cabinet.
bool IsNonCrated                                                //
Item CrateItem                                                  //
```

### LocalisedGameDataObject Overrides

```cs
LocalisationObject<ApplianceInfo> Info                          // Localisation information for this Appliance.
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