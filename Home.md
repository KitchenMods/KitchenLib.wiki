# KitchenLib Wiki (WIP)

A library for modding Unity game PlateUp.

---

## Prerequisites

KitchenLib is designed to work with [MelonLoader](https://github.com/LavaGang/MelonLoader) or [BepInEx](https://github.com/BepInEx/BepInEx/)

KitchenLib is split up into 2 different version dependant on which modloader you intend to use.

## Base mod example (MelonLoader)

_The following is an example on how to use KitchenLib with your mod. This example will be used throughout this documentation._

`base()` Requires 2 arguments: `string modID`, and `string compatibleVersions`.
**You are required to use [Semantic Versioning](https://semver.org/) for PlateUp Version Compatibility.**
```csharp
namespace ExampleMod
{
    public class Main : BaseMod
    {
        public Main() : base("examplemod", ">=1.0.0 <=1.0.5") { }
    }
}

```

You'll also need to add the following prerequisites from [MelonLoader](https://github.com/LavaGang/MelonLoader) into your `AssemblyInfo.cs`

`MelonInfo()` Requires 4 arguments: `Type` Mod class, `string` Mod Name, `string` Version, `string` Author.

**You are required to use [Semantic Versioning](https://semver.org/) for Mod Version.**
```csharp
using MelonLoader;
using KitchenLib;

[assembly: MelonInfo(typeof(ExampleMod.Mod), "Example Mod", "1.0.0", "StarFluxGames")]
[assembly: MelonGame("It's Happening", "PlateUp")]
```


## Base mod example (BepInEx)

_The following is an example on how to use KitchenLib with your mod. This example will be used throughout this documentation._

`base()` Requires 2 arguments: `string compatibleVersions`, and `Assembly assem`.

**You are required to use [Semantic Versioning](https://semver.org/) for PlateUp Version Compatibility.**

For your main `Main` class, you are required to assign a `BepInPlugin()` attribute with 3 arguments: `string modID`, `string modName`, and `string modVersion`
```csharp
using BepInEx;
using KitchenLib;

namespace ExampleMod
{
    [BepInProcess("PlateUp.exe")]
    [BepInPlugin("examplemod", "Example Mod", "1.0.0")]
    public class Main : BaseMod
    {
        public Main() : base(">=1.0.0 <=1.0.5", Assembly.GetCallingAssembly() { }
    }
}

```


## Base mod example (Workshop)

_The following is an example on how to use KitchenLib with your mod. This example will be used throughout this documentation._

`base()` Requires 4 arguments: `string modName`, `string modVersion`, `string compatibleVersions`, and `Assembly assem`.

**You are required to use [Semantic Versioning](https://semver.org/) for PlateUp Version Compatibility.**

For your main `Main` class, you are required to assign a `BepInPlugin()` attribute with 3 arguments: `string modID`, `string modName`, and `string modVersion`
```csharp
using KitchenLib;

namespace ExampleMod
{
    public class Main : BaseMod
    {
        public Main() : base("Example Mod", "1.0.0", ">=1.0.0 <=1.0.5", Assembly.GetCallingAssembly() { }
    }
}

```