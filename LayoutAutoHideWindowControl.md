- [LayoutAutoHideWindowControl (Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/AvalonDock/Controls/LayoutAutoHideWindowControl.cs) :  
  [HwndHost](https://docs.microsoft.com/en-us/dotnet/api/system.windows.interop.hwndhost), [[ILayoutControl]]

Implements a control that contains a [[LayoutAnchorableControl]].
The `LayoutAutoHideWindowControl` pops out of a side panel
when the user clicks on a [[LayoutAnchorControl]] of a particular anchored item.

See also, [AutoHideWindowManager](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/AvalonDock/Controls/AutoHideWindowManager.cs) to understand the timewise processing for LayoutAnchoreables that pop out of AutoHide mode.

![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/LayoutAutoHideWindowControl.png)
