* <a href="https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Controls/LayoutGridControl.cs">LayoutGridControl (Abstract Class Definition)</a> : [Grid](https://docs.microsoft.com/de-de/dotnet/api/system.windows.controls.grid), [[ILayoutControl]]
* [LayoutGridControl Class Diagram](LayoutGridControl-Class-Diagram)

The abstract `LayoutGridControl<T>` class (and its inheriting classes) are used to layout **non-floating** windows and documents in AvalonDock. This contains a definition of size proportion per item and includes user interactions with Grid Splitter elements to resize UI items in an interactive way.

| Model                               | Control                    |
| :---                                | :---                       |
| [[ILayoutOrientableGroup]]          | LayoutGridControls         |

## Handled Events
- [LayoutUpdated (Inherited from UIElement)](https://docs.microsoft.com/en-Us/dotnet/api/system.windows.uielement.layoutupdated)

## Properties
- [[ILayoutElement]] Model { get; }

- <details>
  <summary><a href="https://docs.microsoft.com/en-us/dotnet/api/system.windows.controls.orientation">Orientation</a> Orientation { get; }</summary>
  <p>Defines the different orientations that a control or layout can have.</p>
</details>

## Inheriting Classes
- [[LayoutDocumentPaneGroupControl]]
- [[LayoutAnchorablePaneGroupControl]]
- [[LayoutPanelControl]]

## See Also
* [LayoutElement (Class Diagram)](LayoutElement-Class-Diagram)
* <a href="https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutPanel.cs">LayoutPanel (Class Definition)</a>