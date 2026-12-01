# Initialization

`ob init` prepares `setup.json` first. It generates engine-independent business tests for Unity, UnrealSharp and Godot. Unity initialization installs packages and integrations, creates the launcher and UI root assets, and deploys Editor tools. UnrealSharp initialization installs the adapter package and prepares the managed launch project. It installs Luban last. Initialization is incremental and can be retried after fixing an error. Earlier configuration or package writes can remain when a later step fails.

## Options

```text
ob init [--root <DIR>] [--engine <ENGINE>]
        [--resources <BACKEND>] [--package-version <VERSION>] [--source <FEED>]
        [--unreal-engine <DIR>] [--unreal-csproj <FILE>]
        [--skip-packages] [--skip-download] [--gas] [--non-interactive]
```

| Option | Behavior |
|---|---|
| `--root` | Defaults to the current directory; converted to an absolute path. |
| `--engine` | `auto` by default; accepts `unity`, `godot`, `unreal`, or `unrealsharp`. |
| `--package-version` | Selects the adapter package version. A new installation defaults to the CLI informational version without build metadata. UnrealSharp initialization updates both managed projects to the selected version, including legacy adapter references. |
| `--source` | Additional NuGet feed. Relative filesystem paths are resolved against the working directory. |
| `--skip-packages` | Skips framework NuGet installation and UnrealSharp installation and compilation. The business test scaffold is still generated. With Unity Addressables selected, UPM configuration and integration source deployment still run. |
| `--skip-download` | Skips Luban installation; other steps still run. A network failure during the Luban download also lets initialization continue and records the skip. |
| `--gas` | Creates the Luban GAS starter workbooks and schema. Existing workbooks are preserved. |
| `--resources` | Unity resource backend, either `addressables` or `custom`. |
| `--unreal-engine` | Unreal Engine installation directory used to locate UnrealBuildTool and AutomationTool. |
| `--unreal-csproj` | Selects the game `.csproj` when several eligible projects exist in the UnrealSharp script directory. |
| `--non-interactive` | Requires `--root`. Omitting `--engine` selects `auto` for that root. Uses defaults for other omitted options. |

On a terminal, init asks for the project root, engine, applicable Unity resource and package settings, Luban installation (default yes), GAS starter (default no), and optional Luban schema and output paths. Explicit options resolve their respective choices. Redirected stdin uses defaults. To initialize an automated project with the starter:

```powershell
ob init --root "D:/Games/MyGame" --gas --non-interactive
ob table validate
ob table generate
```

The starter lives beside the configured Luban schema under `GAS/`. A new project uses the starter schema as its primary schema. An existing primary schema continues to run alongside it. See [GAS workbooks and generated files](Table.md#gas-excel-starter).

Auto detection looks first for Unity `Assets/` plus `ProjectSettings/`, then `project.godot`, then a `*.uproject`. An unrecognized directory uses the engine-neutral setup/Luban path. Selecting an engine explicitly validates its project marker.

## UnrealSharp prerequisites and installed files

Install Unreal Engine 5.8, Git, the .NET 10 SDK and the platform's Unreal C++ build tools. Close Unreal Editor before initializing. Init preserves an existing UnrealSharp checkout at `Plugins/UnrealSharp`. If the plugin is missing, init clones the default branch of the official UnrealSharp repository. If the required binaries are missing, it invokes UnrealBuildTool to build the plugin and generate the managed bindings.

```powershell
ob init --engine unreal --root "D:/Games/MyGame"
```

Initialization selects the managed game project in the plugin's script directory. If none exists, UnrealSharp's `GenerateProject` AutomationTool command creates a project named `Managed<UnrealProjectName>`. Init creates an adapter project under `ObFramework/` and references it from the game project. The matching `ObFramework.Adapter.UnrealSharp` source package supplies the adapter C# files, the Roslyn analyzer and the separate load order. UnrealSharp's managed build compiles the adapter using the project's plugin bindings and publishes it to `Binaries/Managed/net10.0`. Re-running init preserves the existing launcher source. For a local package feed, supply `--source <FEED>` and `--package-version <VERSION>`.

In Unreal Editor, place the generated `AObFrameworkLauncher` actor in the startup map. Use [the UnrealSharp guide](../../ObFramework.Adapter.UnrealSharp/README.md) to compose game plugins and author the UMG assets.

## UnrealSharp and Godot business tests

Both initializers create `Tests/Game.Core/Game.Core.csproj` and `Tests/Game.Core.Tests/Game.Core.Tests.csproj`. From the game root, use the .NET 8 SDK to run the test command printed by `ob init`.

`Game.Core` compiles the same business source files with the engine-neutral runtime and common ObFramework source generator. The generated `GameApplicationTests.cs` starts the application, checks its Architecture, and shuts it down. Keep engine types and frame drivers outside the shared business source directory.

- UnrealSharp writes `ObFrameworkCore/` beside the managed game `.csproj`. The generated launcher creates that `GameApplication` and supplies the engine clock. Re-running init upgrades the original stock launcher to the shared layout. If you already customized the launcher, use the shared `ObFrameworkGame.GameApplication` in its factory when integrating the generated business source.
- Godot writes `ObFrameworkCore/` at the project root. For an existing Godot .NET project, init excludes the generated test sources and build products from the game compilation and supplies the common runtime and analyzer when needed. If you create the Godot C# project later, run init again to connect it. Its launcher can create the shared `ObFrameworkGame.GameApplication` and supply the engine plugins.

`Tests/ObFramework.Managed.props` records the runtime version and any additional feed selected during initialization. The first test run restores the project dependencies. Re-running init preserves business source, test source and project edits.

## Unity prerequisites and installed files

For an initialized project, ordinary initialization requires the matching CLI version. Use [ob update](Update.md) to upgrade the project and CLI together.

Use a Unity 2022.3+ project with `ProjectSettings/ProjectVersion.txt`, .NET SDK 8+, and a closed Editor. Initialization checks the Unity lock file and refuses a currently open project. It does not create gameplay scenes or resource catalogs.

The Unity path:

1. Adds NuGetForUnity `4.5.0` through OpenUPM if neither recognized NuGetForUnity package ID is already selected; preserves an existing selection, unrelated UPM dependencies, and other registry scopes.
2. Resolves the complete .NET Standard 2.1 NuGet dependency closure through `dotnet restore`. Existing non-framework package versions are pinned; incompatible dependency selections fail rather than being silently replaced.
3. Uses a project-local NuGetForUnity.Cli `4.5.0` tool targeting `net8.0` to restore packages. `.obf/` holds ignored resolver/cache/tool files and its own `.gitignore`.
4. Installs an optional integration and creates `Assets/ObFramework/README.md` only if that file is absent.
5. Deploys Editor source and the two Roslyn generators with analyzer `.meta` labels. The CLI package embeds these payloads; separate generator package installation is unnecessary.

NuGet configuration prefers an existing `Packages/nuget-packages/NuGet.config`, otherwise uses `Assets/NuGet.config`. Existing `PackagesConfigDirectoryPath` and `repositoryPath` settings in the Assets layout are respected. Existing package sources and credentials are retained; `--source` updates the `ObFramework` source entry.

## Start from an existing Unity scene

Attach `Assets/Scripts/Unity/GameLauncher.cs` to a GameObject in the startup scene. In Play mode it creates the persistent runtime and loads `Assets/ObFramework/Resources/ObFramework/UIRoot.prefab`. The game owns the generated launcher, prefab, and prefab GUID, so later `ob init` runs preserve those files. The template requires runtime and adapter packages at least as recent as the CLI. See the [Unity startup guide](../../ObFramework.Adapter.Unity/Core/README.md) for plugin registration and game entry.

If your project already has its own or an older `GameApplication` and lacks a launcher, init provides `Assets/Scripts/Unity/GameLauncher.cs.txt`. Adapt the constructor call and plugin configuration to your application, then save it as `GameLauncher.cs` and attach it to the startup scene.

## Test business code with the .NET SDK

Unity initialization creates the business assembly under `Assets/Scripts/Core/` and the .NET
projects under `Tests/`. The core project compiles those same Unity C# files with the
engine-independent ObFramework source generator. Keep engine bindings outside this assembly.

From the Unity project root, run the test command printed by `ob init`.

The generated `Tests/ObFramework.Unity.props` uses the same ObFramework version and
NuGet configuration as Unity. Re-run `ob init`
to refresh these settings after a package upgrade. Existing source files, project files,
and tests are preserved. The first test run restores the project dependencies.
Projects with additional business dependencies should add the corresponding .NET references
to the core project.

## Optional Addressables integration

New Unity projects default to [Addressables](../../ObFramework.Adapter.Unity/Integrations/Addressables.md). Existing projects default to their saved resource backend. Use `--resources custom` for a game-provided adapter.

The Addressables integration deploys source and an asmdef to `Assets/ObFramework/Integrations/Addressables/`, compiled by the game against its own UPM package. An existing registry version in the supported `1.21.x` range is preserved; an absent selection receives `1.21.21`. An incompatible, Git, or local-path selection fails validation.

The integration exposes `ObFramework.Adapter.Unity.Resource.AddressablesAssetAdapter`; projects with explicit assembly references may need `ObFramework.Integrations.Addressables`. Custom adapters implement `IAssetAdapter<TNativeHandle>` and optionally `IRawFileAdapter<TNativeHandle>` instead.

The selected backend is recorded at `modules.installation.resources`. Switching it requires preserving/removing the prior integration and explicitly updating that recorded value before initialization. Existing customized integration files are protected by deployment ownership checks.

## Luban and configuration ownership

Setup adds absent `unity` (Unity only), `luban`, and `diagnostics` sections. Existing values and unknown JSON properties are retained. A pre-existing `root` pointing to another directory is an error; use [configuration commands](Config.md) to update an intentionally relocated project.

Luban installation downloads the pinned official `v5.1.0/Luban.7z` and optional `v5.1.0/Luban.Agent.7z` assets directly from `https://github.com/focus-creative-games/luban/releases/download/` to configured directories. It does not query the GitHub REST API, so API quota exhaustion does not block access to otherwise available release files. A `.obf-luban-version` marker identifies managed installations. A pre-existing unmarked target directory is rejected. Downloads extract into a temporary sibling directory; replacement uses a backup/rollback step. If an asset download fails, init prints a warning, records the skip and completes the other steps. Retry `ob init` when network access is available. `--skip-download` records an intentional skip for doctor diagnostics.

## Verify and recover

Successful init prints static diagnostics and explicitly leaves Unity compilation/runtime unverified. Follow with [doctor](../Unity/Doctor.md), then exercise your bootstrap scene. A required Editor payload conflict fails before that deployment writes its planned files, but prior pipeline steps may already have changed the project. Preserve/move the conflicting file, repair the reported package/feed/configuration issue, and rerun init.

Sources: `ObFramework.Cli/Commands/Init/InitCommand.cs`, `ObFramework.Cli/Commands/Init/InitCliModule.cs`, `ObFramework.Cli/Unity/UnityPackageInstaller.cs`, `ObFramework.Cli/Unity/UnityIntegrationInstaller.cs`, `ObFramework.Cli/Commands/Init/LubanReleaseInstaller.cs`.
