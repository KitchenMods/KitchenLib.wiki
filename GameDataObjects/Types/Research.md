# GameDataObject - Research

## What is an Research?

...

## What overrides can I use?

### Research Overrides

```cs
int RequiredResearch                                            //
List<IUpgrade> Rewards                                          //
List<Research> EnablesResearchOf                                //
List<Research> RequiresForResearch                              //
```

### LocalisedGameDataObject Overrides

```cs
LocalisationObject<ResearchLocalisation> Info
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