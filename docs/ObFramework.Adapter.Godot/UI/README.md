# Godot UI scenes

`GodotUIAdapter` pairs one native `Control` window with one engine-independent `AUIView`. Register each pair explicitly with a `PackedScene` key. The adapter never scans assemblies, preloads scenes or reads `setup.json` at runtime.

## Compose a UI plugin

This is an application `CreatePlugins()` excerpt. `applicationTree` is the running `SceneTree`; `ShopView` and `ShopWindow` are application types:

```csharp
using System.Threading.Tasks;
using ObFramework.Adapter.Godot.Resource;
using ObFramework.Adapter.Godot.UI;
using ObFramework.Integrated.Resource;
using ObFramework.Integrated.UI;

var resources = ResourcePlugin.Create(new GodotAssetAdapter());
var ui = new UIPlugin(
    assets => new GodotUIAdapter(assets, new UIViewRegistry()),
    initialize: (adapter, ct) =>
    {
        ct.ThrowIfCancellationRequested();
        var godotUi = (GodotUIAdapter)adapter;
        godotUi.Root = UIRoot.Ensure(applicationTree);
        godotUi.Register<ShopView, ShopWindow>(
            "res://UI/ShopView.tscn");
        return Task.CompletedTask;
    });
// Return resources, ui and the application's other plugins from CreatePlugins().
```

The factory overload records the dependency on `ResourcePlugin`. `UIRoot.Ensure` creates `SceneLayer/Root`, `CommonLayer/Root` and `PopupLayer/Root` when absent; `EUILevel.Overlay` maps to Popup. An existing root must contain those paths. When the runtime host owns a newly created root, it frees it after application/plugin shutdown.

## Declare the pair

Example declarations, using the `GameArchitecture` defined in the [Core guide](../Core/README.md):

```csharp
using ObFramework.Adapter.Godot.UI;
using ObFramework.Core;
using ObFramework.Integrated.UI;

public sealed class ShopView : AUIView
{
    public string Title { get; private set; } = "Shop";

    protected override void OnOpen(IUIData? data)
    {
        Title = "Shop";
        NotifyPropertyChanged(nameof(Title));
    }
}

public interface IShopDisplay { }

[ObFramework.Integrated.ViewBinding.BindView(typeof(ShopView), typeof(IShopDisplay))]
public partial class ShopWindow : AUIWindow, IShopDisplay
{
    [Godot.Export, ObFramework.Integrated.UI.Controls.UIBindData(nameof(ShopView.Title))]
    private Godot.Label _title = null!;

    public override IArchitecture GetArchitecture() => GameArchitecture.Interface;
    public override EUILevel Level => EUILevel.Common;
}
```

Save a scene with `ShopWindow` on its root `Control` at the registered path. Assign the label field in the Inspector. The scene-tree binding constructs the View and the UI manager drives its open and close lifecycle.

## Open, close and release

After startup, use the running `UIPlugin` through Architecture:

```csharp
var ui = architecture.GetPlugin<UIPlugin>();
var view = await ui.OpenAsync<ShopView>();
ui.Close(view);
```

`UIManager` calls business initialization/open/close. The adapter only reparents, brings forward, shows/hides or queues the native Control for deletion. `Release` returns the `PackedScene` resource handle and disposes the business View exactly once, even when native-node cleanup fails. The scene-tree binding releases its View when the node is removed.

Failed construction cleans up the View, native node and resource handle. Calling `Open` on a released/freed native window throws `ObjectDisposedException`; closing a native node already queued for deletion is ignored. Always assign `Root` before opening, keep resource keys valid, and release UI before stopping its resource plugin.

Sources: [adapter](https://github.com/OBSERVATER/ObFramework/blob/5471678c694280782ef353e887accd18a03296e8/ObFramework.Adapter.Godot/UI/GodotUIAdapter.cs), [window](https://github.com/OBSERVATER/ObFramework/blob/5471678c694280782ef353e887accd18a03296e8/ObFramework.Adapter.Godot/UI/AUIWindow.cs), [root](https://github.com/OBSERVATER/ObFramework/blob/5471678c694280782ef353e887accd18a03296e8/ObFramework.Adapter.Godot/UI/UIRoot.cs).

## Generated controls

Import `ObFramework.Integrated.ViewBinding` for `[BindView]` and `ObFramework.Integrated.UI.Controls` for `[UIBindData]` and `[UIBindCommand]`. The adapter NuGet package supplies both the business and engine analyzers to the game compilation. With local project references, reference both generator projects as analyzers using `OutputItemType="Analyzer"` and `ReferenceOutputAssembly="false"`.

Declare the window and business View as partial classes. Set the native control fields before opening the window. Opening refreshes the controls and subscribes to input. Closing suspends the bindings, reopening reads the current View state, and release detaches the View. A display field accepts an optional composite `Format`. Use `Mode = UIBindMode.TwoWay` on editable controls to write changes back. Bind buttons to a nested UI command with `[UIBindCommand(nameof(ShopView.BuyCommand))]`.

Supported controls include Label, LineEdit, Button, CheckBox, CheckButton and Slider.

RichTextLabel supports formatted display. TextEdit supports two-way multiline editing and dispatches its command when focus leaves the control. A field binding on a native controller without a class-level `[BindView]` reports OBFU106 at compile time.
