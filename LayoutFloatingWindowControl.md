* [LayoutFloatingWindowControl (Class Definition)](https://github.com/Dirkster99/AvalonDock/blob/ca7b02b76a430bb4b911d94f88c9136090f7690e/source/Components/Xceed.Wpf.AvalonDock/Controls/LayoutFloatingWindowControl.cs) : [System.Windows.Window](https://docs.microsoft.com/en-us/dotnet/api/system.windows.window)
* [LayoutFloatingWindowControl (Class Diagram)](Window-Class-Diagram)


| Model                               | Control                               |
| :---                                | :---                                  |
| [[LayoutFloatingWindow]]            | LayoutFloatingWindowControl           |

The `LayoutFloatingWindowControl` class is an abstraction layer for **floating**:

1. [Documents](LayoutDocumentFloatingWindowControl) (LayoutDocumentFloatingWindowControl) and
2. [Tool Windows](LayoutAnchorableFloatingWindowControl) (LayoutAnchorableFloatingWindowControl)

in AvalonDock. That is, both UI elements, documents and tool windows, share the `LayoutFloatingWindowControl` class as an abstract base and implement its properties and methods.

The related class [DragService](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/AvalonDock/Controls/DragService.cs) implements the drag & drop behavior when a control inheriting from `LayoutFloatingWindowControl` is dragged around by the user.

# Properties

| Name                                | Description                                                                     |
| :---                                | :---                                                                            |
| ContentMinHeight                    | The MinHeight of the content of the window, will be 0 until the window has been rendered, or if the MinHeight is unset for the content. |
| ContentMinWidth                     | The MinWidth of the content of the window, will be 0 until the window has been rendered, or if the MinWidth is unset for the content. |
| TotalMargin                         | The total margin (including window chrome and title bar). The margin is queried from the visual tree the first time it is rendered, zero until the first call of FilterMessage(WM_ACTIVATE).  |
| SetWindowSizeWhenOpened             | If true the MinHeight and MinWidth of the content will be used together with the margins to determine the initial size of the floating window. |
