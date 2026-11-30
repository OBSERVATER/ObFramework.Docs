---
status: accepted
---

# Load the UnrealSharp adapter as a separate assembly

The `ObFramework.Adapter.UnrealSharp` NuGet package provides a prebuilt adapter for the supported UnrealSharp build and exposes `ObFramework.Generator.dll` to the game compilation as a Roslyn analyzer. The `ob init` Unreal integration invokes UnrealSharp's project generator when the game has no managed project, adds the package reference, and builds the game project to stage the runtime assembly and its separate load-order manifest. UnrealSharp reads the adapter manifest to register the adapter's managed `UClass` types before loading the game assembly.
