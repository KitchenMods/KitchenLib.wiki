# KitchenLib Wiki (WIP)

A library for modding Unity game PlateUp.

---

## Prerequisites

KitchenLib is designed to work with [MelonLoader](https://github.com/LavaGang/MelonLoader), [BepInEx](https://github.com/BepInEx/BepInEx/) or [Steam Workshop](link)

KitchenLib is split up into 3 different versions, dependant on which modloader you intend to use.

We have gone ahed and made it as easy as possible to make mods for all 3 loaders at once.

## Base Mod Example

*The following is an example on how to use KitchenLib with your mod. This example will be used throughout this documentation.*

`base()` reqires 6 arguments. `string modID`, `string modName`, `string modAuthor`, `string modVersion`, `string compatibleVersions`, `Assembly assembly`.

**You are required to use [Semantic Versioning](https://semver.org/) for PlateUp! Version Compatibility.**

You will also need to `override` the following methods `OnFrameUpdate()`, and `OnInitialise()`

```cs
using System.Reflection;
using KitchenLib;

namespace ExampleMod
{
    public class Main : BaseMod
    {
        public Main() : base("examplemod", "Example Mod", "Author's Name", "1.0.0", ">=1.1.1", Assembly.GetExecutingAssembly()) { }

        protected override void OnFrameUpdate() { }

        protected override void OnInitialise() { }

        // ---- Workshop Only ----
        protected override void OnPostActivate(Mod mod) {}
        
        protected override void OnPostInject() { }
        
        protected override void OnPreInject () { }
        // ---- Workshop Only ----
    }
}
```

## BepInEx

If you're using BepInEx you will need to add the following attributes to your Main class.
```cs
    [BepInProcess("PlateUp.exe")]
    [BepInPlugin("examplemod", "Example Mod", "1.0.0")]
    public class Main : BaseMod { }
```

## MelonLoader

If you're using MelonLoader you will need to add the following attributes to your assembly.
```cs
[assembly: MelonInfo(typeof(ExampleMod.Main), "Example Mod", "1.0.0", "Author's Name")]
[assembly: MelonGame("It's Happening", "PlateUp")]
```