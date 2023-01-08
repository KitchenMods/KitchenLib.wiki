# KitchenLib Utilities

KitchenLib comes with a number of QOL utilities, as well as some helper classes.

## AudioUtils

```cs
bool AddProcessAudioClip(int process, AudioClip clip) // This is used to assign a custom AudioClip to a Process
AudioClip GetProcessAudioClip(int process) // This is used to get the assigned custom AudioClip from a Process
bool DoesProcessAudioClipExist(int process) // This is used to determine if a Process has a Custom AudioClip
```

## EntityUtils

```cs
EntityManager GetEntityManager() // This is used to provide an instance of the EntityManager
```

## GameObjectUtils

```cs
GameObject GetChildObject(GameObject prefab, string path) // Used to get a child of a GameObject
```

## GDOUtils

```cs
GameDataObject GetExistingGDO(int id) // Used to get a GDO already in the base game.
CustomGameDataObject GetCustomGameDataObject(int id) // Used to get a Custom GDO.
CustomGameDataObject GetCustomGameDataObject<T>() // Used to get a Custom GDO.
```

## KitchenPropertiesUtils
```cs
// All of these methods are used to create instances of Properties.
Process GetProcess()
Item.ItemProcess GetItemProcess(Process process, Item processResult, float duration, bool isBad, bool requiresWrapper)
CItemProvider GetUnlimitedCItemProvider(int id)
CItemProvider GetLimitedCItemProvider(int id, int available, int maximum)
CItemProvider GetCItemProvider(int id, int available, int maximum, bool directInsertOnly, bool emptyAtNight, bool preventReturns, bool destroyOnEmpty, bool autoGrabFromHolder, bool autoPlaceOnHolder, bool allowRefreshes)
CGivesDecoration GetCGivesDecoration(int affordable, int charming, int exclusive, int formal, int kitchen)
CConveyPushItems GetCConveyPushItems(float delay, bool push, bool grab, bool reversed, bool grabSpecificType, int specificType, ItemList specificComponents, bool ignoreProcessingItems, float progress, CConveyPushItems.ConveyState state)
CConveyCooldown GetCConveyCooldown(float total, float remaining)
CApplianceBin GetCApplianceBin(int capacity, int currentAmmount, int emptyBinItem, float selfEmptyTime, float nextEmptyTime)
CCleanAppliance GetCCleanAppliance(int waterAppliance, bool canReplace)
CMobileAppliance GetCMobileAppliance(float speed, bool aimForDirt, Vector3 target)
CAutomatedInteractor GetCAutomatedInteractor(InteractionType type, bool isHeld, bool doNotReceive, bool transferOnly, TransferFlags requiredFlags)
CItemTransferRestrictions GetCItemTransferRestrictions(bool allowWhenActive, bool allowWhenInactive)
CApplianceHostStand GetCApplianceHostStand(bool automatic)
COrderEncourager GetCOrderEncourager(float probability)
CSlowPlayer GetCSlowPlayer(float radius, float factor)
CTakesDuration GetCTakesDuration(float total, float remaining, bool active, bool manual, bool manualNeedsEmptyHands, DurationToolType relevantTool, InteractionMode mode, bool requiresRelease, bool preserveProgress, bool isInverse, bool isLocked, float currentChange)
CDisplayDuration GetCDisplayDuration(bool isBad, int process, bool showWhenEmpty)
CStackableMess GetCStackableMess(int baseMess, int nextMess)
CBlueprintStore GetCBlueprintStore(bool inUse, int applianceID, int price, int blueprintID, bool hasBeenUpgraded, bool hasBeenCopied, bool hasBeenMadeFree)
CCabinetModifier GetCCabinetModifier(bool upgrades, bool duplicates, bool makesFree, bool disableDeskAfterImprovement, bool defaultUpgrades, bool defaultDuplicates, bool defaultMakesFree, bool defaultDisablesDeskAfterImprovements)
CDeskTarget GetCDeskTarget(bool requireUpgrade, bool requireCopyable, bool requireMakeFree, float retargetTime, float NextTarget, Entity target)
CModifyBlueprintStoreAfterDuration GetCModifyBlueprintStoreAfterDuration(bool performUpgrade, bool performCopy, bool makeFree)
CApplianceDeskIterate GetCApplianceDeskIterate(float averageTime, bool isLocked, bool requestUpdate, float nextUpdateTime)
CGrantsShopDiscount GetCGrantsShopDiscount(float amount)
CGrantsExtraBlueprint GetCGrantsExtraBlueprint(int id, bool isFree, bool canBeDuplicated)
CRemovesShopBlueprint GetCRemovesShopBlueprint(int count)
CDurationRequirement GetCDurationRequirement(bool needsScheduledCustomers, bool needsBeforeClosing)
CApplianceOrderMachine GetCApplianceOrderMachine(bool isReorderMachine)
CItemStorage GetCItemStorage(int activeIndex, int capacity, bool isStack, bool preventManualCycling)
CApplyProcessAfterDuration GetCApplyProcessAfterDuration(bool breakOnFailure)
CSetEnabledAfterDuration GetCSetEnabledAfterDuration(bool activate)
CBreakIfBadDuration GetCBreakIfBadDuration(bool catchFire, bool triggeredByNoProcess, bool triggeredByBadProcess)
CRestrictProgressVisibility GetCRestrictProgressVisibility(bool hideWhenActive, bool hideWhenInactive, bool obfuscateWhenActive, bool obfuscateWhenInactive)
CDynamicMenuProvider GetCDynamicMenuProvider(DynamicMenuType type)
CVariableProvider GetCVariableProvider(int current, int provide1, int provide2, int provide3)
CDestroyApplianceAtDay GetCDestroyApplianceAtDay(bool hideBin)
CRequiresGenericInputIndicator GetCRequiresGenericInputIndicator(InputIndicatorMessage message)
CItemHolderFilter GetCItemHolderFilter(ItemCategory category, bool allowAny, bool noDirectInsert)
CDynamicItemProvider GetCDynamicItemProvider(ItemStorage storageFlags)
CFlowerProvider GetCFlowerProvider(int gardenProfile)
CApplianceChair GetCApplianceChair(bool isInUse, Entity occupant)
CApplianceTable GetCApplianceTable(bool isIndividualTable, bool isWaitingTable, bool preventSittingUp, bool preventSittingDown, bool preventSittingLeft, bool preventSittingRight, Orientation activeChairs)
CShoeSelector GetCShoeSelector(PlayerShoe shoe, int available, int max)
CChangeProviderAfterDuration GetCChangeProviderAfterDuration(int replaceitem)
CChangeProviderWhenEmpty GetCChangeProviderWhenEmpty(int replaceitem)
CDurationRequiresProvider GetCDurationRequiresProvider(int requiredItem, int minimumItems)
CCausesSpills GetCCausesSpills(int id, float rate, bool overwriteOtherMesses)
```

## MaterialsUtils
```cs
void ApplyMaterial(GameObject prefab, string path, Material[] materials) // Used to apply a Material to a GameObject
void ApplyMaterial<T>(GameObject prefab, string path, Material[] materials) // Used to apply a Material to a GameObject T = MeshRenderer 
Material GetExistingMaterial(string materialName) // Used to get an existing Material from the base game
Material GetCustomMaterial(string materialName) // Used to get a custom Material which has been loaded
```

## PreferenceUtils
```cs
T Register<T>(string modID, string key, string name) // Used to register preference setting
T Get<T>(string modID, string key) // Used to get preference setting
void Load(string file = "UserData/KitchenLib/preferences.dat") // used to load preferences from file ( Mods should not be calling this method unless they are doing something special )
void Save(string file = "UserData/KitchenLib/preferences.dat") // used to save preferences to file
```

## ReflectionUtils
```cs
MethodInfo GetMethod<T>(string methodName, BindingFlags flags = BindingFlags.NonPublic | BindingFlags.Instance) // Used to get MethodInfo (With Caching)
FieldInfo GetField<T>(string fieldName, BindingFlags flags = BindingFlags.NonPublic | BindingFlags.Instance) // Used to get FieldInfo (With Caching)
MethodInfo GetMethod<T>(string methodName) // Used to get MethodInfo (With Caching)
FieldInfo GetField<T>(string fieldName) // Used to get FieldInfo (With Caching)
```

## ResourceUtils
```cs
Texture2D LoadTextureRaw(byte[] file)
Texture2D LoadTextureFromFile(string FilePath)
Texture2D LoadTextureFromResources(string resourcePath)
Sprite LoadSpriteRaw(byte[] image, float PixelsPerUnit = 100.0f)
Sprite LoadSpriteFromTexture(Texture2D SpriteTexture, float PixelsPerUnit = 100.0f)
Sprite LoadSpriteFromFile(string FilePath, float PixelsPerUnit = 100.0f)
Sprite LoadSpriteFromResources(string resourcePath, float PixelsPerUnit = 100.0f)
byte[] GetResource(Assembly asm, string ResourceName)
string GetModsFolder()
Texture2D LoadTextureFromBase64(string base64) // Used to convert Base64 to a Texture2D
// ---- Workshop Only ----
string GetWorkshopFolder()
// ---- Workshop Only ----
```

## SpawnUtils
```cs
Entity SpawnApplianceBlueprintAtPlayer(int id, float priceModifier = 0f, int forcePrice = -1) // Used to spawn blueprint at player
Entity SpawnApplianceBlueprintAtPlayer<T>(float priceModifier = 0f, int forcePrice = -1) // Used to spawn blueprint at player
Entity SpawnApplianceBlueprint(int id, float priceModifier = 0f, int forcePrice = -1) // Used to spawn blueprint at random location
Entity SpawnApplianceBlueprint<T>(float priceModifier = 0f, int forcePrice = -1) // Used to spawn blueprint at random location
```

# VariousUtils
```cs
GetID(string name) // Used to generate a random integer at runtime
```

# LocalisationUtils
```cs
ApplianceInfo CreateApplianceInfo(string name, string description, List<Appliance.Section> sections, List<string> tags)
CosmeticInfo CreateCosmeticInfo(string name, string description)
EffectInfo CreateEffectInfo(string name, string description, string icon)
ProcessInfo CreateProcessInfo(string name, string icon)
ResearchLocalisation CreateResearchLocalisation(string name, string description, string flavourText)
UnlockInfo CreateUnlockInfo(string name, string description, string flavourText)
BasicInfo CreateBasicInfo(string name, string description)
ContractInfo CreateContractInfo(string name, string description)
DecorationBonusInfo CreateDecorationBonusInfo(Dictionary<DecorationType, string> icons, Dictionary<DecorationBonus, string> text)
DictionaryInfo CreateDictionaryInfo(Dictionary<string, string> text)
EnumInfo<T> CreateEnumInfo<T>(Dictionary<T, string> name) where T : Enum
EnumBasicInfo<T> CreateEnumBasicInfo<T>(Dictionary<T, GenericLocalisationStruct> text) where T : Enum
PopupText CreatePopupText(Dictionary<PopupType, PopupDetails> text)
RecipeInfo CreateRecipeInfo(Dictionary<Dish, string> text)
TutorialText CreateTutorialText(Dictionary<TutorialMessage, TutorialDetails> text)
```