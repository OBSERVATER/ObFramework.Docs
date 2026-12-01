# ObFramework.Adapter.Godot / ViewBinding

[API index](README.md)

## ViewBinding/GeneratedUIBindingRuntime.cs

`ObFramework.Adapter.Godot/ViewBinding/GeneratedUIBindingRuntime.cs` (source checkout)

### ObFramework.Adapter.Godot.ViewBinding.GeneratedUIBindingRuntime

Declared at `ObFramework.Adapter.Godot/ViewBinding/GeneratedUIBindingRuntime.cs:9` (source checkout).

```csharp
public static class GeneratedUIBindingRuntime
    public static bool IsValid(GodotObject? control);
    public static Action BindCommand(Button control, Action callback);
    public static Action BindCommand(LineEdit control, Action<string> callback);
    public static Action BindCommand(TextEdit control, Action<string> callback);
    public static Action BindChange(TextEdit control, Action<string> callback);
    public static void SetInteractable(TextEdit control, bool value);
    public static Action BindChange(LineEdit control, Action<string> callback);
    public static Action BindCommand(BaseButton control, Action<bool> callback);
    public static Action BindChange(BaseButton control, Action<bool> callback);
    public static Action BindCommand(Slider control, Action<float> callback);
    public static Action BindChange(Slider control, Action<float> callback);
    public static void SetValue(Label control, string value);
    public static void SetValue(RichTextLabel control, string value);
    public static void SetValue(LineEdit control, string value);
    public static void SetValue(TextEdit control, string value);
    public static void SetValue(BaseButton control, bool value);
    public static void SetValue(Slider control, float value);
    public static bool GetValue(BaseButton control);
    public static float GetValue(Slider control);
    public static void SetInteractable(BaseButton control, bool value);
    public static void SetInteractable(LineEdit control, bool value);
    public static void SetInteractable(Slider control, bool value);
    public static void Send(Node context, AUIView view, ACommand command);
    public static void SendAsync(Node context, AUIView view, AAsyncCommand command);
    public static void Report(Exception error);
```
