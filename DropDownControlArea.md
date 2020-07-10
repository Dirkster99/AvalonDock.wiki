- [DropDownControlArea (Class Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/AvalonDock/Controls/DropDownControlArea.cs) : [UserControl](https://docs.microsoft.com/en-us/dotnet/api/system.windows.controls.usercontrol)

Implements the title display for various items: [[LayoutAnchorablePaneControl]],
[[LayoutDocumentTabItem]], [[LayoutAnchorableTabItem]],
[[LayoutDocumentFloatingWindowControl]], and [[LayoutAnchorableFloatingWindowControl]].

The content is usually displayed via ContentPresenter binding in the theme definition.

![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/DropDownControlArea.png)

# Properties

| Property                                | Description                               |
| :---                                    | :---                                      |
| `ContextMenu` DropDownContextMenu       | Gets/sets the drop down menu to show up when user click on an anchorable menu pin. |
| `object` DropDownContextMenuDataContext | Gets/sets the DataContext to set for the DropDownContext menu property.            |


# See also
- [[ContextMenuEx]]
