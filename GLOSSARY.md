# ObFramework glossary

## Business data

**Blackboard**: A shared space in which business code writes current data and readers obtain the parts they need. Reading expresses the data already written; it does not require a writer to refresh data in response.
_Avoid_: request-driven refresh cache.

**Query**: An operation that reads, filters or combines current business data without refreshing or mutating its sources. Its result may be a value, object or collection; it does not promise an automatically created snapshot.

## Releases

**ObFramework release**
The runtime, CLI, Unity adapter, Godot adapter and UnrealSharp adapter built from the same source revision and published together under a single version.

**Release request**
A maintainer's declaration of the exact version to publish from a specific source revision.

## UI

**UI root**
The shared hierarchy for application-owned windows. It belongs to the running game application and persists across scene or map changes.

## Unity startup

**Game launcher**
The component a Unity project places in its startup scene to start an ObFramework application. The launcher template provides the framework startup and leaves game-specific startup to the project.

**Game application**
The engine-independent application that owns the game's Architecture and application lifecycle, including exit requests and business shutdown.

**Game manager**
The persistent Unity root GameObject for a game application's native runtime components and shared UI hierarchy.

**UI root prefab**
The project asset that defines the shared UI hierarchy instantiated at application startup.
