* Derives from [System.Windows.Window](https://docs.microsoft.com/en-us/dotnet/api/system.windows.window)
* [LayoutFloatingWindowControl (Class Diagram)](Window-Class-Diagram)
* [LayoutFloatingWindowControl (Class Definition)](https://github.com/Dirkster99/AvalonDock/blob/ca7b02b76a430bb4b911d94f88c9136090f7690e/source/Components/Xceed.Wpf.AvalonDock/Controls/LayoutFloatingWindowControl.cs)

| Model                               | Control                               |
| :---                                | :---                                  |
| [[LayoutFloatingWindow]]            | LayoutFloatingWindowControl           |

The `LayoutFloatingWindowControl` class is an abstraction layer for **floating**:

1. [Documents](LayoutDocumentFloatingWindowControl) (LayoutDocumentFloatingWindowControl) and
2. [Tool Windows](LayoutAnchorableFloatingWindowControl) (LayoutAnchorableFloatingWindowControl)

in AvalonDock. That is, both UI elements, documents and tool windows, share the `LayoutFloatingWindowControl` class as an abstract base and implement its properties and methods.

The related class [DragService](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Controls/DragService.cs) implements the drag & drop behavior when a control inheriting from `LayoutFloatingWindowControl` is dragged around by the user.