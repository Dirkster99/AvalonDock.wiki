- [ILayoutOrientableGroup (Interface Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/ILayoutOrientableElement.cs) : [[ILayoutGroup]]
- [ILayoutOrientableGroup (Interface Design)](ILayoutItem-(Interfaces))

| Model                           | Control                                     |
| :---                            | :---                                        |
| ILayoutOrientableGroup          | [LayoutGridControl](LayoutGridControls)     |

The **public** interface ILayoutOrientableGroup can be used to manipulate the children of (see [[ILayoutGroup]] for more details):
- the layout element that implements this interface
- the Parent and root element that implements this interface
- and offers an event notification for changed children plus insert, remove, replace support in [[ILayoutElement]] children collection.

The ILayoutOrientableGroup interface also offers a property to determine the [Orientation](https://docs.microsoft.com/de-de/dotnet/api/system.windows.controls.orientation) of the content shown within the interface of the object that implements this interface.

# Properties

## Orientation
```c#
Orientation Orientation { get; set; }
```
