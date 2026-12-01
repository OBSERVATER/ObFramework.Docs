# Framework / Integrated/ViewBinding

[API index](../README.md)

## Integrated/ViewBinding/BindViewAttribute.cs

`Framework/Integrated/ViewBinding/BindViewAttribute.cs` (source checkout)

### ObFramework.Integrated.ViewBinding.BindViewAttribute

Declared at `Framework/Integrated/ViewBinding/BindViewAttribute.cs:5` (source checkout).

```csharp
[AttributeUsage(AttributeTargets.Class, Inherited = false)] public sealed class BindViewAttribute : Attribute
    public BindViewAttribute(Type viewType, Type contractType);
```

## Integrated/ViewBinding/GeneratedViewBinding.cs

`Framework/Integrated/ViewBinding/GeneratedViewBinding.cs` (source checkout)

### ObFramework.Integrated.ViewBinding.IGeneratedViewBinding<out TView>

Declared at `Framework/Integrated/ViewBinding/GeneratedViewBinding.cs:7` (source checkout).

```csharp
[EditorBrowsable(EditorBrowsableState.Never)] public interface IGeneratedViewBinding<out TView> where TView : class, IController
    Type ControllerType { get; }
    TView CreateView(IArchitecture architecture);
```

## Integrated/ViewBinding/UIBindingAttributes.cs

`Framework/Integrated/ViewBinding/UIBindingAttributes.cs` (source checkout)

### ObFramework.Integrated.UI.Controls.UIBindMode

Declared at `Framework/Integrated/ViewBinding/UIBindingAttributes.cs:6` (source checkout).

```csharp
public enum UIBindMode
    OneWay,
    TwoWay,
```

### ObFramework.Integrated.UI.Controls.UIBindDataAttribute

Declared at `Framework/Integrated/ViewBinding/UIBindingAttributes.cs:13` (source checkout).

```csharp
[AttributeUsage(AttributeTargets.Field, Inherited = false)] public sealed class UIBindDataAttribute : Attribute
    public UIBindDataAttribute(string viewProperty);
    public string ViewProperty { get; }
    public UIBindMode Mode { get; set; }
    public string? Format { get; set; }
```

### ObFramework.Integrated.UI.Controls.UIBindCommandAttribute

Declared at `Framework/Integrated/ViewBinding/UIBindingAttributes.cs:25` (source checkout).

```csharp
[AttributeUsage(AttributeTargets.Field, Inherited = false)] public sealed class UIBindCommandAttribute : Attribute
    public UIBindCommandAttribute(string commandTypeName);
    public string CommandTypeName { get; }
```

### ObFramework.Integrated.UI.Controls.IGeneratedUIBinding

Declared at `Framework/Integrated/ViewBinding/UIBindingAttributes.cs:35` (source checkout).

```csharp
public interface IGeneratedUIBinding
    void Attach(AUIView view);
    void RefreshBindings();
    void SuspendBindings();
    void Detach();
```
