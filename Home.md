## KitchenLib Wiki

A library for modding Unity game PlateUp.

---

## Prerequisites

KitchenLib is designed to work with [MelonLoader](https://github.com/LavaGang/MelonLoader) on .NET 4.7

## Base mod example

_The following is an example on how to use KitchenLib with your mod. This example will be used throughout this documentation._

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