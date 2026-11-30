# ObFramework.Adapter.UnrealSharp / Core

[API index](README.md)

## Core/AGameLauncher.cs

`ObFramework.Adapter.UnrealSharp/Core/AGameLauncher.cs` (source checkout)

### ObFramework.Adapter.UnrealSharp.Core.AGameLauncher

Declared at `ObFramework.Adapter.UnrealSharp/Core/AGameLauncher.cs:8` (source checkout).

```csharp
[UClass(ClassFlags.Abstract)] public partial class AGameLauncher : AActor
    protected virtual PluginApplication CreateApplication();
    public override void BeginPlay();
```

## Core/UObFrameworkSubsystem.cs

`ObFramework.Adapter.UnrealSharp/Core/UObFrameworkSubsystem.cs` (source checkout)

### ObFramework.Adapter.UnrealSharp.Core.UObFrameworkSubsystem

Declared at `ObFramework.Adapter.UnrealSharp/Core/UObFrameworkSubsystem.cs:13` (source checkout).

```csharp
[UClass] public partial class UObFrameworkSubsystem : UCSGameInstanceSubsystem, IFrameLoopDriver
    public PluginApplication? Application { get; private set; }
    public override void Initialize(FSubsystemCollectionBaseRef collection);
    public Task StartAsync(PluginApplication application);
    public Task StopAsync();
    public void Bind(ClockPlugin clock);
    public void Unbind();
    public override void Tick(float deltaSeconds);
    public override void Deinitialize();
```
