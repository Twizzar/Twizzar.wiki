# Color and Styling

General colors and fonts of VS can be used relatively comfortably through several options.

Here are a few links:

- https://docs.microsoft.com/en-us/visualstudio/extensibility/ux-guidelines/colors-and-styling-for-visual-studio?view=vs-2019
- https://github.com/MicrosoftDocs/visualstudio-docs/blob/master/docs/extensibility/ux-guidelines/colors-and-styling-for-visual-studio.md
- https://vscolor.sboulema.nl/
- https://stackoverflow.com/questions/51181319/how-can-i-match-visual-studios-theme-when-creating-a-vsix-tool-window#comment89391709_51181319

# Which color do I need?

Finding the right color can be quite difficult. [PowerToys](https://docs.microsoft.com/en-us/windows/powertoys/) from Microsoft comes with a Color Picker, so you can pick the color with Win + Shift + C.

Now there are different resources:

- https://stefan-lober.blogspot.com/2018/02/vsbrushes-color-values.html 
- https://docs.microsoft.com/en-us/visualstudio/extensibility/ux-guidelines/shared-colors-for-visual-studio?view=vs-2019 
- https://niahtextfilter.com/environmentcolorsfinder/ Although the tool didn't work very well for me.
- https://vscolor.sboulema.nl/ Although I don't fully trust the list, I think some colors are not correct.

# Setting in XAML

Microsoft suggests the following:

```xml
<Style TargetType="{x:Type Button}">
    <Setter Property="TextBlock.FontFamily"
            Value="{DynamicResource VsFont.EnvironmentFontFamily}" />
    <Setter Property="TextBlock.FontSize"
            Value="{DynamicResource VsFont.EnvironmentFontSize}" />
    <Setter Property="Background"
            Value="{DynamicResource VsBrush.EnvironmentBackgroundGradient}" />
</Style>
```

However, this doesn't provide me with an autocomplete (IntelliSense) option. Therefore, I have bound the colors as follows:

```xml
<ResourceDictionary
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:vsUI="clr-namespace:Microsoft.VisualStudio.PlatformUI;assembly=Microsoft.VisualStudio.Shell.15.0">
    <!--  Colors  -->

    <SolidColorBrush x:Key="Background" Color="{DynamicResource {x:Static vsUI:EnvironmentColors.ToolWindowBackgroundColorKey}}" />
    <SolidColorBrush x:Key="Foreground" Color="{DynamicResource {x:Static vsUI:EnvironmentColors.ComboBoxTextColorKey}}" />
```
