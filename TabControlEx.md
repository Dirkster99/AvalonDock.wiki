- [TabControlEx (Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/AvalonDock/Controls/TabControlEx.cs) : [System.Windows.Controls.TabControl](https://docs.microsoft.com/en-us/dotnet/api/system.windows.controls.tabcontrol)
- [LayoutDocumentPaneControl (Class Diagram)](LayoutGridControl-Class-Diagram)

A not so well known fact about the WPF [TabControl](https://docs.microsoft.com/en-us/dotnet/api/system.windows.controls.tabcontrol) is that it is [virtualizing its children](https://www.codeproject.com/articles/460989/wpf-tabcontrol-turning-off-tab-virtualization) by default. Virtualization means here that views are loaded and unloaded every time the user switches from one tab to the other (to optimize memory usage but requiring quick load/unload implementations).

This implementation can be a problem for controls that are composed of many sub-controls or have to do a lot of data processing to initialize a view. The extended TabControlEx implementation works around this issue by implementing a constructor option that enables/disables virtualization for tabbed document containers.


### Properties
| Property | Description |
| :-- | :-- |
| IsVirtualiting | Gets whether the control and its inheriting classes are virtualizing their items or not. |
 

## See Also
- [[LayoutDocumentPaneControl]], [[LayoutAnchorablePaneControl]]