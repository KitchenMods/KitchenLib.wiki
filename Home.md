# KitchenLib Wiki (WIP)

A library for modding Unity game PlateUp.

---

## Prerequisites

KitchenLib is designed to work with [MelonLoader](https://github.com/LavaGang/MelonLoader) on .NET 4.7

## Base mod example

_The following is an example on how to use KitchenLib with your mod. This example will be used throughout this documentation._

`base()` Requires 2 arguments: `string` ModID, `string` PlateUp Version Compatibility.
You are required to use [Semantic Versioning](https://semver.org/) for PlateUp Version Compatibility.
```csharp
using KitchenLib;

namespace ExampleMod
{
    public class Mod : BaseMod
    {
        public Mod() : base("examplemod", ">=1.0.0 <=1.0.5") { }
    }
}

```

You'll also need to add the following prerequisites from [MelonLoader](https://github.com/LavaGang/MelonLoader) into your `AssemblyInfo.cs`

`MelonInfo()` Requires 4 arguments: `Type` Mod class, `string` Mod Name, `string` Version, `string` Author.

We highly suggest using [Semantic Versioning](https://semver.org/) for your version.
```csharp
using MelonLoader;

[assembly: MelonInfo(typeof(ExampleMod.Mod), "Example Mod", "1.0.0", "StarFluxGames")]
[assembly: MelonGame("It's Happening", "PlateUp")]
```