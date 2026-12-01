# Publish a matched NuGet package set from a release commit

ObFramework publishes five packages at the version set by the release commit. The set includes `ObFramework`, `ObFramework.Adapter.Unity`, `ObFramework.Adapter.Godot`, `ObFramework.Adapter.UnrealSharp` and `ObFramework.Cli`. Unity and UnrealSharp initialization default to packages matching the installed CLI version. A `Release-As` Git trailer declares that shared version and requests publication. GitHub Actions tests and packs the commit at the tip of the push to `master` and creates the `v<version>` tag for that commit. Explicit versions fit the repository's existing commit history and keep the tested source revision tied to the release.

## Request a release

```sh
git commit --allow-empty -m "chore: release" -m "Release-As: 0.1.0-preview.3"
git push origin master
```

Put exactly one `Release-As` trailer at the end of the commit message. Use a three-part version, optionally with a lowercase prerelease suffix such as `-preview.3`. A suffix produces a GitHub prerelease. When squash merging, put the trailer in the final squash commit message. If one push includes several commits, its tip is the commit eligible for publication.

GitHub Actions runs the managed tests for pushes to `master` and pull requests targeting it. For a release, the hosted runner obtains the Unity 2022.3.58 compile references and packs the runtime, CLI, Unity adapter and Godot adapter. A separate Windows runner packs the UnrealSharp adapter from the same commit. GitHub Actions verifies all five packages before attaching them to a draft Release. The Release becomes public after all five uploads succeed. Rerun a failed workflow to retry the draft. A complete published release for the same commit is left intact. An existing version tag on a different commit blocks publication.

## Prepare the UnrealSharp release runner

Register a Windows x64 self-hosted runner for this repository with the `unrealsharp` label. On that runner, check out the UnrealSharp commit specified as `UNREALSHARP_REVISION` in `ci.yml` and build the plugin with a UE 5.8 C++ project. Set the `UNREALSHARP_PLUGIN_DIR` repository variable to the plugin directory on the runner. The directory must contain the Git checkout and the built `Binaries/Managed` references. Build those references again whenever the workflow updates the pinned revision.

## Maintain API compatibility

Stable versions in a `0.x` minor line preserve public API compatibility. From `1.0.0` onward, the major version defines the stable compatibility line. The first stable package in each line establishes a baseline. Subsequent stable versions compare the runtime and Unity adapter assemblies to the latest lower stable package in the same line before publication. Prereleases and changes between lines require an explicit target when updating a Unity project. Describe deliberate breaking changes and migration steps in the release notes.

## Configure NuGet.org publication

1. Sign in to [NuGet.org Trusted Publishing](https://www.nuget.org/account/trustedpublishing) and add a policy owned by the account or organization that will own the packages. Use repository owner `OBSERVATER`, repository `ObFramework`, workflow file `ci.yml`, and leave Environment blank. Allow publication of new packages and new versions for the `ObFramework*` package pattern.
2. In the GitHub repository, go to **Settings → Secrets and variables → Actions → Secrets**. Create a repository secret named `NUGET_USER` with your NuGet.org profile username. The workflow obtains a short-lived API key using [Trusted Publishing](https://learn.microsoft.com/en-us/nuget/nuget-org/trusted-publishing).

The NuGet job uses the same packages as the GitHub Release. It publishes the runtime and all three adapters first and waits for that version of each package to be available in the feed before pushing the CLI. If the NuGet job fails, rerun the failed job. Successful uploads are skipped on retry.

## Install from NuGet.org

After publication, install the CLI and run it from the Unity project root.

```powershell
dotnet tool install --global ObFramework.Cli
ob init
```

For a prerelease, add `--version 0.1.0-preview.3` with the desired version to the install command. The CLI restores the matching framework and Unity adapter automatically.

## Install from GitHub Releases

Download the runtime, CLI and the adapter for your engine from the same Release into one directory. The local directory serves as a NuGet source during installation and initialization, and NuGet restores third-party dependencies normally. For Unity, use the following commands.

```powershell
$feed = 'C:\Downloads\ObFramework'
dotnet tool install --global ObFramework.Cli --version 0.1.0-preview.3 --add-source $feed
# From the Unity project root:
ob init --source $feed
```

Use `dotnet tool update` in place of `dotnet tool install` if the CLI is already installed globally.
