# ObFramework.Adapter.UnrealSharp

UnrealSharp application hosting, frame dispatch, UObject resources and paired UMG UI for ObFramework. The current project targets **.NET 10** and C# 12. It depends on UnrealSharp assemblies and source generators from a locally configured Unreal project.

| Task | Guide |
|---|---|
| Launch and stop an application through a GameInstance subsystem | [Core](Core/README.md) |
| Register and open UMG widget/View pairs | [UI](UI/README.md) |
| Load UObject assets or raw files | [Resource](Resource/README.md) |
| Inspect declared APIs | [Generated API reference](api/README.md) |

## Install in an Unreal project

Use a UE 5.8 project with Git, the .NET 10 SDK and the platform's Unreal C++ build tools. Run `ob init --engine unreal --root <PROJECT>` to prepare the UnrealSharp plugin, compile the adapter and create an editable launcher. See [the CLI guide](../ObFramework.Cli/Commands/Init.md#unrealsharp-prerequisites-and-installed-files) for source and version options.

The package supplies the adapter source and the common `ObFramework.Generator` Roslyn analyzer. The game build compiles the adapter as a separate assembly against the game's UnrealSharp plugin. UnrealSharp loads the adapter using `ObFramework.LoadOrder.json` from the managed output before loading the game assembly. The project's UnrealSharp plugin supplies Unreal reflection and glue generation.

Initialization also creates the shared business application and an engine-independent .NET test scaffold. See [the business test workflow](../ObFramework.Cli/Commands/Init.md#unrealsharp-and-godot-business-tests).

## Build against UnrealSharp

From `Framework/`, point `UnrealSharpPluginDir` at a built plugin for the target engine project:

```powershell
dotnet build ../ObFramework.Adapter.UnrealSharp/ObFramework.Adapter.UnrealSharp.csproj `
  -p:UnrealSharpPluginDir="D:/Games/MyGame/Plugins/UnrealSharp"
```

Pack the runtime, adapter and CLI with one version to try the integration from a local feed. From `Framework/`:

```powershell
$version = "0.1.0-preview.1"
$feed = "D:/LocalFeed"
dotnet pack ObFramework.csproj -c Release -p:Version=$version -o $feed
dotnet pack ../ObFramework.Adapter.UnrealSharp/ObFramework.Adapter.UnrealSharp.csproj -c Release `
  -p:Version=$version -p:PackUnrealSharpSources=true -o $feed
dotnet pack ../ObFramework.Cli/ObFramework.Cli.csproj -c Release -p:Version=$version -o $feed
```

The adapter package includes an exact dependency on the same `ObFramework` version. The source package can be packed without an Unreal Engine installation. The game build supplies the required UnrealSharp bindings.

## Runtime model

`AGameLauncher.BeginPlay()` starts one application through `UObFrameworkSubsystem`, a tickable GameInstance subsystem. Business Views remain engine-independent. `UnrealUIAdapter` uses explicit factories and owns View disposal; this project currently has no generated UnrealSharp ViewBinding/control-subscription layer equivalent to Unity's.

## Verification limits

Build against the selected UnrealSharp plugin, run the real game, transition maps, open/close/reopen UI, stop with pending loads and validate cooked content paths on each target platform. Confirm Unreal object lifetime and UMG loading in the actual application.
