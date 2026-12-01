---
status: accepted
---

# Load the UnrealSharp adapter as a separate assembly

The `ObFramework.Adapter.UnrealSharp` source NuGet package provides the adapter's C# files and exposes `ObFramework.Generator.dll` to the game compilation as a Roslyn analyzer. The `ob init` Unreal integration prepares the plugin and invokes UnrealSharp's project generator when the game has no managed project. It creates a separate adapter project outside the managed game script directory and adds it as a project reference. The managed build compiles and publishes the adapter with its own load-order manifest. UnrealSharp reads the adapter manifest to register the adapter's managed `UClass` types before loading the game assembly.
