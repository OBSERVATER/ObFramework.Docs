# ObFramework.Adapter.UnrealSharp / UI

[API index](README.md)

## UI/AUIWindow.cs

[Source](https://github.com/OBSERVATER/ObFramework/blob/5471678c694280782ef353e887accd18a03296e8/ObFramework.Adapter.UnrealSharp/UI/AUIWindow.cs)

### ObFramework.Adapter.UnrealSharp.UI.AUIWindow

Declared at [line 14](https://github.com/OBSERVATER/ObFramework/blob/5471678c694280782ef353e887accd18a03296e8/ObFramework.Adapter.UnrealSharp/UI/AUIWindow.cs#L14).

```csharp
public abstract partial class AUIWindow : UUserWidget, IUIWindow
    public abstract IArchitecture GetArchitecture();
    public abstract EUILevel Level { get; }
```

## UI/GeneratedUIBindingRuntime.cs

`ObFramework.Adapter.UnrealSharp/UI/GeneratedUIBindingRuntime.cs` (source checkout)

### ObFramework.Adapter.UnrealSharp.UI.GeneratedUIBindingRuntime

Declared at `ObFramework.Adapter.UnrealSharp/UI/GeneratedUIBindingRuntime.cs:13` (source checkout).

```csharp
public static class GeneratedUIBindingRuntime
    public static bool IsValid(UObject? control);
    public static Action BindCommand(UButton control, Action callback);
    public static Action BindCommand(UEditableTextBox control, Action<string> callback);
    public static Action BindChange(UEditableTextBox control, Action<string> callback);
    public static Action BindCommand(UEditableText control, Action<string> callback);
    public static Action BindChange(UEditableText control, Action<string> callback);
    public static Action BindCommand(UMultiLineEditableText control, Action<string> callback);
    public static Action BindChange(UMultiLineEditableText control, Action<string> callback);
    public static Action BindCommand(UMultiLineEditableTextBox control, Action<string> callback);
    public static Action BindChange(UMultiLineEditableTextBox control, Action<string> callback);
    public static Action BindCommand(UCheckBox control, Action<bool> callback);
    public static Action BindChange(UCheckBox control, Action<bool> callback);
    public static Action BindCommand(USlider control, Action<float> callback);
    public static Action BindChange(USlider control, Action<float> callback);
    public static void SetValue(UTextBlock control, string value);
    public static void SetValue(URichTextBlock control, string value);
    public static void SetValue(UEditableTextBox control, string value);
    public static void SetValue(UEditableText control, string value);
    public static void SetValue(UMultiLineEditableText control, string value);
    public static void SetValue(UMultiLineEditableTextBox control, string value);
    public static void SetValue(UCheckBox control, bool value);
    public static void SetValue(USlider control, float value);
    public static bool GetValue(UCheckBox control);
    public static float GetValue(USlider control);
    public static void SetInteractable(UWidget control, bool value);
    public static void Send(UUserWidget context, AUIView view, ACommand command);
    public static void SendAsync(UUserWidget context, AUIView view, AAsyncCommand command);
    public static void Report(Exception error);
```

## UI/UIRoot.cs

[Source](https://github.com/OBSERVATER/ObFramework/blob/5471678c694280782ef353e887accd18a03296e8/ObFramework.Adapter.UnrealSharp/UI/UIRoot.cs)

### ObFramework.Adapter.UnrealSharp.UI.UIRoot

Declared at [line 4](https://github.com/OBSERVATER/ObFramework/blob/5471678c694280782ef353e887accd18a03296e8/ObFramework.Adapter.UnrealSharp/UI/UIRoot.cs#L4).

```csharp
public sealed class UIRoot
    public UUserWidget Widget { get; }
    public UCanvasPanel SceneRoot { get; }
    public UCanvasPanel CommonRoot { get; }
    public UCanvasPanel PopupRoot { get; }
    public UIRoot(UUserWidget widget);
```

## UI/UObFrameworkLocalPlayerSubsystem.cs

`ObFramework.Adapter.UnrealSharp/UI/UObFrameworkLocalPlayerSubsystem.cs` (source checkout)

### ObFramework.Adapter.UnrealSharp.UI.UObFrameworkLocalPlayerSubsystem

Declared at `ObFramework.Adapter.UnrealSharp/UI/UObFrameworkLocalPlayerSubsystem.cs:7` (source checkout).

```csharp
[UClass] public partial class UObFrameworkLocalPlayerSubsystem : UCSLocalPlayerSubsystem
    public override bool PlayerControllerChanged(APlayerController newPlayerController);
```

## UI/UObFrameworkUIBindingRelay.cs

`ObFramework.Adapter.UnrealSharp/UI/UObFrameworkUIBindingRelay.cs` (source checkout)

### ObFramework.UMG.UObFrameworkUIBindingRelay

Declared at `ObFramework.Adapter.UnrealSharp/UI/UObFrameworkUIBindingRelay.cs:10` (source checkout).

```csharp
[UClass] public partial class UObFrameworkUIBindingRelay : UObject
    [UFunction] public void RelayClick();
    [UFunction] public void RelayTextChanged(FText text);
    [UFunction] public void RelayTextCommitted(FText text, ETextCommit commitMethod);
    [UFunction] public void RelayCheckedChanged(bool value);
    [UFunction] public void RelayValueChanged(float value);
```

## UI/UnrealUIAdapter.cs

`ObFramework.Adapter.UnrealSharp/UI/UnrealUIAdapter.cs` (source checkout)

### ObFramework.Adapter.UnrealSharp.UI.UnrealUIAdapter

Declared at `ObFramework.Adapter.UnrealSharp/UI/UnrealUIAdapter.cs:44` (source checkout).

```csharp
public class UnrealUIAdapter : IUIAdapter
    public UIRoot? Root { get; private set; }
    public IArchitecture? Architecture { get; set; }
    public UIViewRegistry Registry { get; };
    public UnrealUIAdapter(APlayerController owningController, IArchitecture? architecture = null);
    public void Register<TView, TWindow>(string resourceKey) where TView : AUIView where TWindow : class, IUIWindow;
    public void Register<TView, TWindow>(string resourceKey, Func<IArchitecture, TView> factory) where TView : AUIView where TWindow : class, IUIWindow;
    public void Register(Type viewType, Type windowType, string resourceKey, Func<IArchitecture, AUIView> factory);
    public async Task InitAsync(CancellationToken ct = default);
    public void Deinit();
    public async Task<UIViewInstance?> CreateAsync(Type viewType, CancellationToken ct = default);
    public void Open(UIViewInstance instance, IUIData? data = null);
    public void Close(UIViewInstance instance);
    public void Release(UIViewInstance instance);
    public bool TryGetView(IUIWindow window, out AUIView view);
```
