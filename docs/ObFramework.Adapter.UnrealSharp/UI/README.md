# UnrealSharp UMG UI

`UnrealUIAdapter` pairs a native `UUserWidget`/`IUIWindow` with a business `AUIView`. Register the Widget Blueprint path. The window can use a generated View constructor or an explicit registration factory. Registration does not scan assemblies, read `setup.json` or cook/load assets in advance.

## Create the native root

Create the UMG widget class at `/Game/UI/WBP_ObUIRoot.WBP_ObUIRoot_C`. Its widget tree must contain CanvasPanels named exactly `Scene`, `Common` and `Popup`. `UIRoot` resolves them by name and fails if any are absent. `EUILevel.Overlay` maps to the native `Popup` panel.

The adapter requires a live local `APlayerController`. Its `InitAsync` asynchronously loads this root class, creates the widget, keeps a `TStrongObjectPtr` and adds it to the owning local player's viewport. Init must finish before opening a window. The application retains this `UIRoot` and its open or cached Widget/View pairs when the same local player changes maps. Avoid retaining references to Actors owned by the previous world in those windows.

## Plugin composition

This is a `CreatePlugins()` excerpt. `owningPlayerController` is the live local Unreal controller. `ShopView` and `UShopWindow` are the application's business and native types:

```csharp
using System.Threading.Tasks;
using ObFramework.Adapter.UnrealSharp.UI;
using ObFramework.Integrated.UI;

var adapter = new UnrealUIAdapter(owningPlayerController);
adapter.Register<ShopView, UShopWindow>(
    "/Game/UI/ShopView.ShopView_C");

var ui = new UIPlugin(
    adapter,
    initialize: (native, ct) => ((UnrealUIAdapter)native).InitAsync(ct),
    shutdown: native =>
    {
        ((UnrealUIAdapter)native).Deinit();
        return Task.CompletedTask;
    });
// Return ui with the rest of the application's plugins.
```

Unlike Unity/Godot UI, this adapter loads UMG classes directly through Unreal's class loader rather than a `ResourcePlugin`. Compose any other plugin dependencies explicitly.

Example pair declarations, using `GameArchitecture` from the [Core guide](../Core/README.md):

```csharp
using ObFramework.Adapter.UnrealSharp.UI;
using ObFramework.Core;
using ObFramework.Integrated.UI;
using UnrealSharp.Attributes;
using UnrealSharp.UMG;

public sealed class ShopView : AUIView { }

public interface IShopDisplay { }

[UClass, ObFramework.Integrated.ViewBinding.BindView(typeof(ShopView), typeof(IShopDisplay))]
public partial class UShopWindow : UUserWidget, IUIWindow, IShopDisplay
{
    public IArchitecture GetArchitecture() => GameArchitecture.Interface;
    public EUILevel Level => EUILevel.Common;
}
```

Derive the widget Blueprint from `UShopWindow`. Assign the typed control fields from the Widget Blueprint tree before opening the window.

## Pair construction and ownership

Creation checks cancellation before/after async class loading, returns to the Unreal context, checks the owning controller, creates a collapsed widget and adds it to the layer before constructing the View. The factory receives `adapter.Architecture` if assigned; otherwise it receives the native window's Architecture. The returned View is checked against registration and attached through `ICanSetArchitecture`.

`UIManager` drives business initialization/open/close. `Open` places the widget on the correct canvas and makes it visible; `Close` collapses it. Avoid forwarding those lifecycle methods again from the native widget.

The adapter is the binding owner: `Release` removes the widget from its parent, disposes its strong reference and disposes the paired View exactly once. `Deinit` attempts to release every pair, then removes/releases the root and aggregates failures. Failed construction cleans up every already-acquired resource. The supplied shutdown callback is therefore necessary even though `UIManager` already releases its entries.

After startup, use `architecture.GetPlugin<UIPlugin>().OpenAsync<ShopView>()` and close the returned View through the same plugin. A destroyed widget cannot be reopened. Cancellation checks do not promise immediate cancellation of Unreal's underlying class-load operation.

Sources: [adapter](https://github.com/OBSERVATER/ObFramework/blob/5471678c694280782ef353e887accd18a03296e8/ObFramework.Adapter.UnrealSharp/UI/UnrealUIAdapter.cs), [root](https://github.com/OBSERVATER/ObFramework/blob/5471678c694280782ef353e887accd18a03296e8/ObFramework.Adapter.UnrealSharp/UI/UIRoot.cs), [window base](https://github.com/OBSERVATER/ObFramework/blob/5471678c694280782ef353e887accd18a03296e8/ObFramework.Adapter.UnrealSharp/UI/AUIWindow.cs).

## Generated controls

Import `ObFramework.Integrated.ViewBinding` for `[BindView]` and `ObFramework.Integrated.UI.Controls` for `[UIBindData]` and `[UIBindCommand]`. The adapter NuGet package supplies both the business and engine analyzers to the game compilation. With local project references, reference both generator projects as analyzers using `OutputItemType="Analyzer"` and `ReferenceOutputAssembly="false"`.

Declare the window and business View as partial classes. Set the native control fields before opening the window. Opening refreshes the controls and subscribes to input. Closing suspends the bindings, reopening reads the current View state, and release detaches the View. A display field accepts an optional composite `Format`. Use `Mode = UIBindMode.TwoWay` on editable controls to write changes back. Bind buttons to a nested UI command with `[UIBindCommand(nameof(ShopView.BuyCommand))]`.

Supported controls include UTextBlock, UEditableTextBox, UButton, UCheckBox and USlider.

URichTextBlock supports formatted display. UEditableText, UMultiLineEditableText and UMultiLineEditableTextBox support two-way editing and dispatches its command on text commit. A visible window enables its business View and registers its implemented frame tick interfaces. Closing or releasing the window disables the View and unregisters those ticks. A field binding on a native controller without a class-level `[BindView]` reports OBFU106 at compile time.
